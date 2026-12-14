# RFC 090: CMS to LMS Sync

## Purpose

This RFC describes the sync that copies records from **Axiell Collections (AxC)**, the new collections management system, into **FOLIO**, the new library management system. Archive items catalogued in Axiell Collections need records in FOLIO so that they can be requested and circulated, and so that digitisation can find them. The sync is idempotent, so a run can be replayed safely; it records every write it makes; and one bad record never stops a run.

**Last modified:** 2026-12-14T17:00:00+00:00

The RFC was first written in June 2026 as a proposal. It has since been built, and this version describes the design as implemented in December 2026. [How the design changed](#how-the-design-changed) lists where it departs from the original proposal. The operational detail, such as configuration, run reports and local runs, is in the [sync README](https://github.com/wellcomecollection/catalogue-pipeline/blob/main/catalogue_graph/src/adapters/steps/axiell_folio_sync/README.md), and a C4 container view is on the [architecture page](../../architecture/services/catalogue_pipeline/axiell_folio_sync.md).

## Table of contents

- [Background](#background)
- [Status](#status)
- [Architecture](#architecture)
- [Which records are synced](#which-records-are-synced)
- [Mapping](#mapping)
- [Identity and replay](#identity-and-replay)
- [Deletions](#deletions)
- [Failures and reporting](#failures-and-reporting)
- [Records for digitisation](#records-for-digitisation)
- [Cost](#cost)
- [Design decisions](#design-decisions)
- [How the design changed](#how-the-design-changed)
- [Known limitations](#known-limitations)

## Background

Until the migration, **CALM** was the collections management system and the source of truth for archive metadata, and **Sierra** was the library management system for patrons, circulation, holds and requesting. A CALM to Sierra harvester copied archive records into Sierra so that they could be requested ([calm-to-sierra-harvester-flow.md](calm-to-sierra-harvester-flow.md)).

The migration replaces both systems: CALM with Axiell Collections and Sierra with FOLIO. The CALM records in Sierra are not migrated to FOLIO, so archive items exist in FOLIO only if this sync creates them. Library staff rely on FOLIO for item availability and location, which makes the sync a core part of the new catalogue: it has to be reliable, auditable and recoverable by hand.

## Status

| Axiell source | FOLIO target | State |
| --- | --- | --- |
| Collections UAT | FOLIO test tenant | Writing since late November 2026 |
| Collections live | FOLIO production | Not switched on: the live trigger is off, and a run that targets production is always a dry run |

Switching production on is tracked in [platform#6848](https://github.com/wellcomecollection/platform/issues/6848). UAT is a copy of live and shares its record GUIDs, so the sync holds every UAT run to the test tenant whatever the run asks for. A FOLIO dev server that the platform team runs in the catalogue VPC can also be targeted, by hand, for development.

## Architecture

```mermaid
flowchart LR
    axc["Axiell Collections"]
    subgraph platform["Platform AWS account"]
        adapter["Axiell adapter"]
        tables[("Adapter tables")]
        bus(["Event bus"])
        sfn["State machine"]
        lambda["Sync Lambda"]
        reports[("Run reports")]
        alerts(["Alerts"])
    end
    folio["FOLIO"]
    slack(["Slack"])
    adapter -->|harvest| axc
    adapter --> tables
    adapter -->|completed| bus
    bus --> sfn --> lambda
    lambda -->|read| tables
    lambda -->|write| folio
    lambda --> reports
    lambda --> alerts
    sfn --> alerts
    alerts --> slack
```

The **Axiell adapter** harvests Axiell Collections over OAI-PMH in 15-minute windows (the `collect` set, `oai_marcxml` format). It writes each window's records as raw MARCXML to an Apache Iceberg table in S3 Tables, tagged with a `changeset_id`. Its reconcile step tracks which GUID each Axiell `collectId` holds, and when a `collectId` is reused for a new record it writes the superseded GUID as a deletion fact. At the end of a run the adapter publishes `axiell.adapter.completed` (or `axiell_uat.adapter.completed`) on the pipeline's EventBridge bus, carrying the run's `changeset_ids` and `job_id`.

An **EventBridge rule** per source starts a **Step Functions state machine** with one task, which invokes the **sync Lambda**. The state machine passes the run its FOLIO target and dry-run setting, retries Lambda errors up to three times with backoff, does not retry a timeout, and alarms on a failed execution.

The **sync Lambda** runs the shared `unified_pipeline_lambda` image from the catalogue pipeline (Python, 2,048 MB, 15-minute timeout). Each run:

1. logs in to FOLIO with the credentials for its target, held as an SSM SecureString;
2. loads the tenant's reference data (locations, material types, loan types, identifier types, statistical codes, instance statuses and types) into an in-memory cache;
3. reads the changed rows and deletion facts for its changesets from the adapter tables;
4. selects, maps and writes each changed record to FOLIO Inventory through the OKAPI REST API;
5. actions the deletions;
6. writes a JSON run report to S3, publishes CloudWatch metrics, and posts a summary of failed records to Slack.

The sync is independent of the catalogue pipeline's Axiell transformer, which reads the same tables to build works for the public catalogue. Either can fail and be retried without affecting the other.

The Lambda runs outside a VPC and reaches the EBSCO-hosted FOLIO tenants over HTTPS. Its IAM role can read the two Axiell adapters' table buckets and write only to the run report bucket.

## Which records are synced

```mermaid
flowchart TD
    start["Changed record"] --> level{"Item level?"}
    level -->|no| skip["Skipped"]
    level -->|yes| harvest{"Harvest ticked?"}
    harvest -->|no| unflag["Suppressed"]
    harvest -->|yes| maps{"Maps?"}
    maps -->|yes| withheld{"Withheld?"}
    withheld -->|no| write["Written, visible"]
    withheld -->|yes| hidden["Written, hidden"]
    maps -->|no| failwithheld{"Withheld?"}
    failwithheld -->|yes| hidewithheld["Hidden"]
    failwithheld -->|no| missing{"Field missing?"}
    missing -->|yes| hide["Hidden, up to 50 a run"]
    missing -->|no| leave["Left as it was"]
```

A record is synced when it is item-level (MARC `351 $c` is `ITEM`) and has Harvest ticked in Collections (MARC `980 $a` present). Harvest is how Collections Information choose which items reach FOLIO. Records at other levels, such as collections, series and files, are skipped, as the CALM to Sierra harvester only created items for item-level records.

Unticking Harvest suppresses the record's FOLIO records rather than deleting them, so ticking it again restores them. A record that is not published to the web (`981 $a` is `no`) or is ticked for deletion (`985 $a`) is withheld: it is still synced, with `discoverySuppress` set on all three FOLIO records, so staff can work with it and the public catalogue does not show it.

A record that fails to map is not written, and FOLIO keeps its last good version, which may no longer be true. The sync therefore hides the existing FOLIO records from discovery in two cases. A withheld record that fails to map is hidden whatever the error. A published record missing a title, material type or normal location is hidden too, but at most 50 such records are hidden in one run, so a faulty harvest that drops a field cannot hide the whole collection. A published record that fails for any other reason, such as a value missing from a mapping table, is left as it was, because that kind of fault may lie in the table or the tenant rather than the record.

## Mapping

Each selected record becomes three FOLIO records: an **instance**, a **holdings** record and an **item**. The instance carries the title and identifiers, the holdings record the permanent location and call number, and the item the barcode, material type, loan type, status and access statistical code.

The mapping is typed Python. The three payloads are Pydantic models with `extra="forbid"`, so a missing field, a wrong type or an unknown key fails the record before any call to FOLIO rather than as a 422 part-way through a write. Reference data arrives from Axiell as names and codes and is resolved to FOLIO UUIDs through the cache the run loads at the start; a name the tenant does not hold fails the record. Every payload is stamped with the mapping version (3.7.0 in December 2026), so a FOLIO record can be traced back to the rules that produced it.

The field-by-field mapping, its version history and the decisions behind each field are kept beside the code, in [Axiell to FOLIO field mappings](https://github.com/wellcomecollection/catalogue-pipeline/blob/main/catalogue_graph/docs/axiell-folio-field-mappings.md) and [Axiell to FOLIO mapping options](https://github.com/wellcomecollection/catalogue-pipeline/blob/main/catalogue_graph/docs/axiell-folio-mapping-options.md).

The sync creates Inventory-native instances (`source` is `FOLIO`, with no linked SRS MARC record). Instances backed by SRS cannot have their bibliographic fields updated through the mod-inventory API, so creating them natively keeps the update path simple and avoids a mixed estate. The catalogue pipeline's FOLIO adapter receives these instances over OAI-PMH as MARC generated from Inventory.

## Identity and replay

Every FOLIO id is derived from the record's Axiell GUID (MARC `001`, a UUID). The instance takes the GUID as its id, and the holdings and item take UUIDv5 values derived from the GUID with the fixed names `holdings` and `item`. The GUID is used rather than the `collectId` because Axiell reuses `collectId`s.

Because the ids are computed, the sync finds its own records without storing anything. For each record it looks up the instance, holdings and item by id, then creates or updates each in that order. Replaying a changeset therefore updates the same three records rather than creating new ones, and a deletion fact, which carries only a GUID, resolves to the same records. If a later write in a record fails, the sync deletes what that record's run created earlier, on a best-effort basis.

The sync sends no HRID, so FOLIO assigns one from the tenant's sequence. The instance carries the `Synched by Axiell` instance status, which tells staff that the record is mastered in Collections.

On update, the sync replaces the fields it owns and keeps what was added in FOLIO. Identifiers and item notes of the types the sync writes, the access statistical code and its own location note are replaced; entries of other types are kept. Once circulation has moved an item to a status the sync does not set, such as Checked out, the update leaves the status alone, so the sync cannot undo a loan or request.

## Deletions

A record deleted in Collections reaches the sync in one of two ways:

- **a tombstone**, when the OAI-PMH feed reports the record deleted and its `collectId` is not reused. The adapter keeps the last content, from which the sync reads the GUID.
- **a deletion fact**, when the `collectId` is reused for a new record and the reconcile step writes the superseded GUID.

Before acting on a GUID, the sync checks that no live record holds it. It then deletes the item, the holdings and the instance, in that order, because FOLIO enforces referential integrity; if a child delete fails, the parent is left in place. A record that is already gone counts as deleted, so a repeated fact is harmless. Hard deletion was agreed with Collections Information in [platform#6833](https://github.com/wellcomecollection/platform/issues/6833). A per-run switch can suppress instead of delete.

## Failures and reporting

A failed record does not fail the run. Each failure is recorded with a reason that names the cause without the record's own values, such as `Missing normal location (MARC 984$b)`, along with the Axiell record id and object number. When a run that wrote to FOLIO has failures, it posts a summary to Collections Information's Slack channel, grouped by reason, with links to the full list as an HTML page and a CSV.

A run that fails as a whole, for example because the FOLIO login or the adapter read fails, fails its Step Functions execution, which alarms in the platform team's channel.

Each run writes one JSON report to S3, kept for 365 days. It holds the counts, every record written with the FOLIO id and action for each of its three records, every deletion with its reason, every error, and the FOLIO account used. The FOLIO activity log, one line per write, is produced from these reports. Dry runs build and report every write without making it, so a run can be checked before production writes are switched on.

## Records for digitisation

[RFC 091](../091-digitisation-ingest-identifiers/README.md) makes the FOLIO instance HRID the preservation identifier for material digitised after the migration. The FOLIO records this sync creates are therefore the records Goobi looks up when digital production create a process, and [platform#6697](https://github.com/wellcomecollection/platform/issues/6697) decided that visual material and AV will also be catalogued in Axiell Collections and synced. The requirements were scoped in October 2026 ([platform#6669](https://github.com/wellcomecollection/platform/issues/6669)).

| Requirement | State in December 2026 |
| --- | --- |
| A FOLIO-assigned HRID in the same shape as migrated instances, safe to use in file names | Done: the sync sends no HRID |
| A marker that the record is mastered in Collections | Done: the `Synched by Axiell` instance status |
| The GUID as an `(AxC)` System control number, so that the harvested MARC carries an 035 marking the record as Axiell-mastered | Planned in [platform#6771](https://github.com/wellcomecollection/platform/issues/6771) |
| The Axiell RefNo as an identifier of its own type, and the Sierra b-number where one exists | Planned in [platform#6771](https://github.com/wellcomecollection/platform/issues/6771) |
| An instance type per category (still image, moving image, sound, text) rather than `text` for all | Planned in [platform#6771](https://github.com/wellcomecollection/platform/issues/6771) |
| Visual and AV records in the Axiell feed | Not yet: the OAI-PMH `collect` set is restricted to the `archivecatalogue` dataset |

The object number is written today as the instance's `Local identifier`.

The b-number has to be stored under a tenant-defined type rather than a built-in one. The catalogue pipeline's FOLIO transformer reads a record's predecessor from MARC 907, so an instance whose generated MARC carried a b-number would take over the Sierra bib's catalogue id.

## Cost

The sync runs after each adapter run, up to 96 times a day per source. Lambda is the main cost, driven by how long each run takes rather than how often it runs: at 2,048 MB, a minute per run comes to about $6 a month per source. Step Functions, EventBridge, S3 and CloudWatch Logs add well under a dollar each at this volume.

## Design decisions

The reasoning behind each choice, with the alternatives considered, is in [design-rationale.md](design-rationale.md).

- **Typed Pydantic mapping** rather than a YAML-driven mapper, so that payload errors surface before any write.
- **Step Functions in front of the Lambda** for a declared retry policy, execution history and an alarm on failure.
- **Reference data loaded at the start of every run**, since it takes a few seconds and needs no extra infrastructure.
- **One JSON report per run in S3** rather than per-record writes to a database.
- **Ids derived from the GUID** rather than HRIDs or a mapping table, so that nothing has to be stored to find a record again.
- **Inventory-native instances** rather than SRS-backed ones, so that the update path stays valid.
- **Per-record failure isolation**, so that one bad record does not stop a run.

## How the design changed

The June 2026 proposal differed from what was built in these ways.

- **Record identity.** The proposal gave each record a computed HRID (`AxC-instance-{guid}` and so on) and found records by HRID. It was then revised, for digitisation, to let FOLIO assign the instance HRID and to find instances through a GUID to instance mapping table. The build instead uses the GUID and values derived from it as the FOLIO ids (mapping 3.0.0, [catalogue-pipeline#3827](https://github.com/wellcomecollection/catalogue-pipeline/pull/3827)), which needs no table and no HRID of our own.
- **Deletions.** The proposal treated tombstones as advisory and left the choice between suppressing and deleting open. Both tombstones and deletion facts now hard delete ([platform#6833](https://github.com/wellcomecollection/platform/issues/6833)).
- **Selection.** Item-level gating, suppression on unticking Harvest, withheld records and hiding records that fail to map were added during the build.
- **Ordering.** The proposal relied on a stale-write guard, comparing each record's Axiell timestamp with a watermark stored on the FOLIO record, and on a concurrency limit of one execution. Neither was built, and the risk is accepted; see [Overlapping runs](#overlapping-runs).
- **Run reports.** The proposal wrote NDJSON success and failure manifests and a summary per run, kept for 90 days. The build writes one JSON report per run, kept for 365 days, with HTML and CSV failure lists beside it.
- **Packaging.** The proposal gave the sync its own container image. It runs the catalogue pipeline's shared Lambda image instead.
- **Stub marker.** The proposal marked stubs with an administrative note and a new statistical code. The build uses the `Synched by Axiell` instance status.
- **Environments.** The UAT to test tenant sync was added so that the sync could be validated before production.

## Known limitations

### Overlapping runs

Nothing stops two runs from the same source writing the same record at once, so an older change could overwrite a newer one. We accept this risk. Of the 1,000 executions from 1 October to 9 December 2026, half finished within 13 seconds and 95 per cent within 49 seconds, well inside the 15-minute gap between adapter runs. All 8 overlaps came on 6 and 7 October, when runs against the dev server were timing out and being retried. A run that times out is no longer retried, which removed the cause. If an overlap did corrupt a record, the next edit to it in Collections would correct it. A concurrency limit would remove the risk if the sync ever needs to handle much larger changesets.

### Item notes on the OAI-PMH feed

The sync writes the current and normal Axiell locations as item notes. The prototype found that item notes do not appear in the MARC that FOLIO generates from Inventory for the OAI-PMH feed, so the catalogue pipeline cannot see them. Nothing in the catalogue pipeline uses them, so we accept this. Staff see the notes in FOLIO.

### Decisions tracked elsewhere

Collections Information own the remaining decisions about records for digitisation, recorded on [platform#6944](https://github.com/wellcomecollection/platform/issues/6944), and the sync changes that follow from them are in [platform#6771](https://github.com/wellcomecollection/platform/issues/6771). They are:

- whether a discovery-suppressed item can be requested and circulated in FOLIO, which matters because a hidden item keeps its status and can still show as Available to staff;
- the material type, instance type and `655$a` values for each museum and film category;
- whether a Moving Image Item and its Item part become one FOLIO item;
- whether stubs may draw from the shared `in` HRID sequence, whose settings EBSCO manage, which must be settled before anything is stamped into file names or storage paths;
- the name of the tenant-defined identifier type for the Axiell RefNo.

Two earlier questions have been answered there: records not published to the web are synced hidden from discovery ([platform#6941](https://github.com/wellcomecollection/platform/issues/6941)), and migrated visual and AV records carry the Sierra b-number in 035 `(Bibliographic Number)`.
