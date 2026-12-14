# RFC 090: Design rationale

This document records why the [RFC 090 sync](README.md) makes the choices it does. The RFC states each decision; this document holds the alternatives that were weighed.

## Table of contents

- [Mapping: typed Pydantic models](#mapping-typed-pydantic-models)
- [Orchestration: Step Functions in front of a Lambda](#orchestration-step-functions-in-front-of-a-lambda)
- [Reference data: loaded every run](#reference-data-loaded-every-run)
- [Run reports: one JSON file per run in S3](#run-reports-one-json-file-per-run-in-s3)
- [Identity: ids derived from the GUID](#identity-ids-derived-from-the-guid)
- [Ordering and concurrency](#ordering-and-concurrency)
- [Error handling: per-record isolation](#error-handling-per-record-isolation)
- [Instance storage: Inventory-native, not SRS](#instance-storage-inventory-native-not-srs)

## Mapping: typed Pydantic models

| Approach | For | Against |
| --- | --- | --- |
| YAML mapper (`mapping.yaml` and an interpreter) | Rules separate from code, readable without Python | Errors surface at run time, often as a FOLIO 422; no type safety, so a mistyped key passes silently; a second engine to build and test; awkward for normalisation tables and defaults |
| Typed Pydantic models (chosen) | Validation before any call to FOLIO; the payload shape is a typed contract (`extra="forbid"`); rules, defaults and contracts in one reviewable place | A mapping change needs a Python edit and a deploy |

The prototype started with a YAML mapper. We moved to Pydantic models because of when errors surface. A missing or mistyped field, or an unknown key, now fails while the payload is built, before any write, where the YAML mapper let the same fault reach FOLIO and fail there as a 422 part-way through a record. The YAML mapper's appeal was that non-programmers could change mappings as configuration, but every mapping change still went through review, tests and a deploy, so the difference was small in practice.

## Orchestration: Step Functions in front of a Lambda

| Approach | For | Against |
| --- | --- | --- |
| EventBridge straight to the Lambda | Fewest services | No declared retry policy, no execution history, failures easy to miss |
| Step Functions and a Lambda (chosen) | Declared retries and backoff, an execution history per run, an alarm on a failed execution | One more service |
| EventBridge to SQS to Lambda workers | Absorbs bursts | Ordering across messages is harder to reason about, no single success or failure signal per run, and dead-letter handling to run |

We chose Step Functions because a sync that fails part-way can be diagnosed from its execution history, retries are declared in the state machine rather than coded, and a failed execution gives one clear signal to alarm on. The adapter starts the execution and does not wait for it, so the sync cannot hold up harvesting.

## Reference data: loaded every run

FOLIO takes UUIDs where Axiell supplies names, so each run loads the tenant's reference data (locations, material types, loan types, identifier types, statistical codes, instance statuses and types) and resolves names in memory. Loading takes a few seconds against the per-record writes and needs no infrastructure. The Lambda has 2,048 MB because the load peaks near 870 MB against production.

If the reference data grows much larger, the options, cheapest first, are:

| Option | Best when | Cost |
| --- | --- | --- |
| Keep the cache across warm Lambda starts and fetch on a miss | The set still fits in memory | None |
| An S3 snapshot rebuilt on a schedule, read once per run | The sync should not depend on FOLIO's reference endpoints | Pennies a month and one scheduled Lambda |
| A DynamoDB lookup table, read only for the codes a run needs | The set outgrows Lambda memory | On-demand reads |
| ElastiCache | Very large, hot lookups at high concurrency | Always-on cost, and a VPC |

Whichever is used, a name not found in the cache should be fetched from FOLIO before the record fails, so that a newly added location or type works on first use.

## Run reports: one JSON file per run in S3

| Approach | For | Against |
| --- | --- | --- |
| DynamoDB, one item per record | Easy to query | Cost and write volume grow with every record; awkward to answer questions about a whole run |
| One JSON report per run in S3 (chosen) | One write per run; the whole run in one place; cheap to keep for a year | Querying across runs means reading several files |
| Kinesis or Firehose to Parquet | High throughput | Built for thousands of records a second, far more than a 15-minute changeset |

We chose one report per run because the questions asked of the sync are mostly about a run ("what did this run write?", "why did this record fail?"), and a single file answers them. The report holds the FOLIO ids of every record written, which is enough to produce the FOLIO activity log without going back to FOLIO. Reports are kept for 365 days so that activity reports can reach back that far. The proposal's NDJSON manifests, split into success and failure files, were replaced by this single report when the sync moved onto the catalogue pipeline's shared reporting.

## Identity: ids derived from the GUID

| Approach | For | Against |
| --- | --- | --- |
| Computed HRIDs (`AxC-instance-{guid}`), found by HRID | Nothing to store | The instance HRID becomes the preservation identifier for digitised material (RFC 091), and a GUID-based HRID is the wrong shape for file names and does not match migrated instances |
| A FOLIO-assigned HRID, with a GUID to instance mapping table | HRIDs in the right shape | A table to keep consistent with FOLIO, a conditional write to stop two runs creating the same instance, and a search to repair a missing row |
| FOLIO ids derived from the GUID, FOLIO-assigned HRIDs (chosen) | HRIDs in the right shape and nothing to store; deletion facts, which carry only a GUID, resolve the same way | The names used to derive the holdings and item ids can never change |

FOLIO accepts a client-supplied UUID as a record's id, and the Axiell GUID is already a UUID, so the instance can take the GUID itself and the holdings and item can take UUIDv5 values derived from it. This was tested on the dev tenant and production in October 2026 and implemented in mapping 3.0.0.

## Ordering and concurrency

The proposal guarded against out-of-order writes in two ways: a stale-write guard, writing a record only if its Axiell timestamp was newer than a watermark stored on the FOLIO record, and a limit of one Step Functions execution at a time. Neither was built. FOLIO has no obvious field to hold the watermark, and Step Functions has no built-in limit on concurrent executions of a standard state machine, so either would have needed more machinery than the risk justified at first.

The risk is that two runs overlap and an older change to a record overwrites a newer one. Runs usually finish well inside the 15-minute window, and the next edit to an affected record corrects it, so the risk is accepted; the run history behind that is under [Overlapping runs](README.md#overlapping-runs).

## Error handling: per-record isolation

One bad record must not stop a run. A mapping error, a value FOLIO does not hold, or a FOLIO error on a write is recorded against the record, with the stage it failed at and a reason that names the cause, and the run moves on. A failure that affects the whole run, such as the FOLIO login, the adapter read or a timeout, fails the execution, which Step Functions retries (except for a timeout) and then alarms on.

Failures are visible in four places: the run report in S3, the summary posted to Collections Information's Slack channel with HTML and CSV lists of the failed records, CloudWatch metrics, and the Step Functions execution history. Records skipped on purpose, such as those without the harvest flag, are counted in the report, so "why is this record not in FOLIO?" can be answered after the fact.

## Instance storage: Inventory-native, not SRS

Some FOLIO instances are backed by MARC in Source Record Storage (SRS), for example anything migrated or loaded as MARC. Their bibliographic fields are controlled by the SRS record and cannot be updated through the mod-inventory instance API; MARC edits go through quickMARC. A PUT to mod-inventory may fail or be ignored for such an instance.

The sync creates Inventory-native instances (`source` is `FOLIO`, with no SRS record), which keeps the bibliographic fields editable through mod-inventory and the update path valid, and avoids a mixed estate where records behave differently on update.

The catalogue pipeline harvests FOLIO over OAI-PMH with the `marc21_withholdings` prefix. For an Inventory-native instance, mod-oai-pmh generates the MARC from Inventory. The prototype confirmed that these instances can be updated through mod-inventory and reach the catalogue pipeline's FOLIO adapter, with item notes the one gap (see [Item notes on the OAI-PMH feed](README.md#item-notes-on-the-oai-pmh-feed)).
