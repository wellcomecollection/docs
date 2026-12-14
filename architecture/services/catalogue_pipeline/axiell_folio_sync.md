# axiell_folio_sync

## Description

Copies item-level records from Axiell Collections into FOLIO Inventory, so that archive items catalogued in Collections can be requested and circulated in FOLIO, and found there by digitisation.

## Ownership and support

- **Owner and runbook:** `component:catalogue-graph` in Backplane (internal)

Failed records are reported to Collections Information, who correct them in Collections. Failed runs alarm in the platform team's channel.

## Architecture

Collections is the master copy of each archive record. FOLIO needs an inventory record for every archive item that can be requested, circulated or digitised, so the sync keeps a set of three FOLIO records (an instance, a holdings record and an item) for each item-level Collections record. It runs after every Axiell adapter run, which harvests Collections over OAI-PMH every 15 minutes, and writes only what changed in that window.

```mermaid
C4Container
    title Axiell to FOLIO sync

    Person(ci_staff, "Collections Information", "Catalogue archive records in Collections and fix records the sync reports as failed")

    System_Ext(axiell, "Axiell Collections", "Collections management system hosted by Axiell, live and UAT")

    System_Boundary(platform_account, "Platform AWS Account") {
        Container(adapter, "Axiell adapter", "Step Functions, Lambda", "Harvests changed records every 15 minutes and reconciles deleted ones")
        ContainerDb(adapter_tables, "Adapter tables", "S3 Tables, Iceberg", "Changed records, tombstones and superseded GUIDs, by changeset")
        Container(event_bus, "Pipeline event bus", "EventBridge", "Carries adapter completed events")
        Container(sync_sfn, "Sync state machine", "Step Functions", "Chooses the FOLIO target and dry run, retries, alarms on failure")
        Container(sync_lambda, "Sync Lambda", "Python, Lambda", "Selects, maps and writes records to FOLIO, then actions deletions")
        ContainerDb(ssm, "OKAPI credentials", "SSM SecureString", "One set per FOLIO environment")
        ContainerDb(reports, "Run reports", "S3", "One JSON report per run, plus failed record lists, kept 365 days")
        Container(chatbot, "Notifications", "SNS, AWS Chatbot", "Failed records summary and execution alarms")
    }

    System_Ext(folio, "FOLIO", "Library services platform hosted by EBSCO, production and test tenants, OKAPI API")
    System_Ext(slack, "Slack", "Collections Information and platform channels")

    Rel(ci_staff, axiell, "Catalogues records in")
    Rel(adapter, axiell, "Harvests changes from", "OAI-PMH, HTTPS")
    Rel(adapter, adapter_tables, "Writes changesets to")
    Rel(adapter, event_bus, "Publishes axiell.adapter.completed to")
    Rel(event_bus, sync_sfn, "Starts")
    Rel(sync_sfn, sync_lambda, "Invokes")
    Rel(sync_lambda, adapter_tables, "Reads changed rows and deletions from")
    Rel(sync_lambda, ssm, "Reads credentials from")
    Rel(sync_lambda, folio, "Creates, updates, suppresses and deletes records in", "OKAPI REST, HTTPS")
    Rel(sync_lambda, reports, "Writes run reports to")
    Rel(sync_lambda, chatbot, "Sends failed records summary to")
    Rel(sync_sfn, chatbot, "Alarms on failed executions to")
    Rel(chatbot, slack, "Posts to")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

The sync is outbound only. The FOLIO adapter, documented separately, harvests FOLIO back into the catalogue pipeline, and Goobi looks up synced records in FOLIO when digital production create a process ([RFC 091](../../../rfcs/091-digitisation-ingest-identifiers/README.md)).

### Environments

Each Axiell system syncs to its FOLIO counterpart. Collections UAT syncs to the FOLIO test tenant, and Collections live syncs to FOLIO production. Because UAT is a copy of live and shares its record GUIDs, the Lambda holds every UAT run to the test tenant whatever it is asked to do. A third target, a FOLIO dev server the team runs in the catalogue VPC, can be switched on for development.

In December 2026 the UAT to test sync writes on every adapter run. The live trigger is switched off, and production writes are not enabled: a run that targets production is always a dry run. Switching production on is tracked in [platform#6848](https://github.com/wellcomecollection/platform/issues/6848).

### Record selection

A Collections record is synced when it is item-level and has Harvest ticked. A record that is not published to the web, or is ticked for deletion, is still synced but hidden from FOLIO discovery, so staff can work with it and the public catalogue does not show it. Unticking Harvest suppresses the record's FOLIO records, and ticking it again restores them. A record that cannot be mapped is not written. If it is missing a mandatory field, its existing FOLIO records are hidden from discovery until it is corrected, up to 50 records per run, so that a faulty harvest cannot hide the whole collection.

### Identity and idempotency

Every FOLIO id is derived from the Collections record's GUID: the instance takes the GUID itself, and the holdings and item take UUIDv5 values derived from it. The sync looks each record up by id and then creates or updates it, so a changeset can be replayed without creating duplicates. FOLIO assigns the human-readable HRID. The instance carries the `Synched by Axiell` status as a marker that Collections masters it. An item whose status circulation has changed, for example to Checked out, keeps its FOLIO status on update, so a sync cannot undo a loan or request.

### Deletions

A record deleted in Collections reaches the sync as a tombstone from the OAI-PMH feed, or as a superseded GUID when Axiell reuses the record's collectId. The sync deletes the item, holdings and instance in that order, as agreed with Collections Information ([platform#6833](https://github.com/wellcomecollection/platform/issues/6833)). Before acting on a GUID it checks that no live record holds it.

### Failure handling

One record failing does not stop a run. Each failed record is listed in the run report with a reason that names the cause, and a summary grouped by reason is posted to Collections Information's Slack channel with links to the full list. A run that fails as a whole, for example because FOLIO login fails, fails its Step Functions execution and alarms in the platform channel. Lambda errors are retried up to three times. Timeouts are not retried, because each attempt starts the changeset again.

### Security

The Lambda runs outside a VPC and reaches the EBSCO-hosted FOLIO tenants over HTTPS. It joins the catalogue VPC only when the dev target is enabled. It logs in to FOLIO with a username and password per environment, held as SSM SecureStrings. Its IAM role reads the two Axiell adapters' table buckets and writes only to the run report bucket. Run reports record the FOLIO account used and the id of every record written, which is the source of the FOLIO activity log.

### Further reading

- [Sync README](https://github.com/wellcomecollection/catalogue-pipeline/blob/main/catalogue_graph/src/adapters/steps/axiell_folio_sync/README.md), which describes the current behaviour in detail
- [Axiell to FOLIO field mappings](https://github.com/wellcomecollection/catalogue-pipeline/blob/main/catalogue_graph/docs/axiell-folio-field-mappings.md)
- [RFC 090: CMS to LMS Sync](../../../rfcs/090-axiell-folio-sync/README.md), the original design. Where it differs from the README, the README describes what was built.

## Repositories

- [wellcomecollection/catalogue-pipeline](https://github.com/wellcomecollection/catalogue-pipeline/tree/main/catalogue_graph/src/adapters/steps/axiell_folio_sync), with Terraform in [`catalogue_graph/infra/adapters/modules/axiell_folio_sync`](https://github.com/wellcomecollection/catalogue-pipeline/tree/main/catalogue_graph/infra/adapters/modules/axiell_folio_sync)

## Accounts

- [platform](../../aws_accounts.md#platform)
