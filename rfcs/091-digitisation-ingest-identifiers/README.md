# RFC 091: Preservation identifiers across the LMS migration

## Purpose

Wellcome Collection is migrating its library management system from Sierra to Folio, and its archive management system from CALM to Axiell Collections. The Sierra b-number is embedded in storage locations, METS records, IIIF manifest URIs, and the join key that merges digitised content onto the public catalogue work. This RFC names that identifier role the **preservation identifier**, records the decision that preservation identifiers remain the canonical identifiers for digital objects (nothing is minted at ingest, and IIIF Manifest URIs do not move to the catalogue Work id), and sets out cross-migration and post-migration ingest paths covering both digitised and born-digital content. For items ingested after the migration the proposed preservation identifier is the Folio instance HRID, e.g. `in00012345`.

An earlier draft of this RFC proposed minting catalogue-style identifiers at ingest through a secured extension to the Identifiers API. The review discussion on this RFC's pull request reversed that proposal; this version records the agreed direction and the reasoning. See [Alternatives considered](#alternatives-considered) for the rejected designs.

**Last modified:** 2026-12-04T15:00:00+00:00

**Related RFCs:**

- [RFC 089: Identifiers API](../089-identifiers-api/README.md): the read-only canonical to source identifier translation service over the ID Registry. Goobi reads the predecessor from the Folio instance instead, so the API is no longer on the digitisation path; the registry remains the system of record for predecessor relationships in the catalogue pipeline. It stays read-only; the secured mint extension the earlier draft of this RFC proposed is withdrawn.
- [RFC 083: Stable identifiers following mass record migration](../083-stable_identifiers/README.md): the predecessor / many-to-one minting that keeps an old b-number resolving to the same canonical id.
- [RFC 081: Identifiers in iiif-builder: beyond the B number](../081-identifiers-in-iiif-builder/README.md): the DDS identity service. Its structural constraints shape the form of the new preservation identifier, but it is no longer a blocking gate on the ingest path.
- [RFC 085: Identifiers of and within IIIF resources after the migration](../085-IIIF-Identities-and-Migration/README.md): proposes that canonical IIIF URIs move to the Work id (open in [PR #143](https://github.com/wellcomecollection/docs/pull/143)). The decision recorded here inverts that position; amending RFC 085 is a named deliverable of this RFC (see [Next steps](#next-steps)).
- [RFC 088: Migrating identity, requesting and items APIs from Sierra to FOLIO](../088-folio-identity-requesting-migration/README.md): the wider identity and requesting half of the same Sierra to Folio migration.
- [RFC 090: CMS to LMS Sync](../090-axiell-folio-sync/README.md): the Axiell to Folio sync. Archive records reach Folio through it as Inventory-native stubs with a Folio-assigned HRID, and visual and AV material will follow. The stub design, including the identifiers Goobi's lookup needs, is recorded there (see [Axiell material through the sync](#axiell-material-through-the-sync)).
- [RFC 092: Keeping digitised archive material connected after Sierra](../092-digitised-archive-links/README.md): the archive-side companion. Digitised archive material merges into a CALM (later Axiell) target rather than a Sierra or Folio one, and keeps its METS link through a b number on the Axiell record with no Folio record involved. The merge-behaviour notes in this RFC describe library material.
- RFC 002: Archival storage, <https://docs.wellcomecollection.org/developers/rfcs/002-archival_storage>.

## Table of contents

- [Context](#context)
  - [The preservation identifier](#the-preservation-identifier)
  - [Current ingest flows](#current-ingest-flows)
  - [How components are keyed on the preservation identifier](#how-components-are-keyed-on-the-preservation-identifier)
  - [The problem after migration](#the-problem-after-migration)
  - [Two kinds of ingest](#two-kinds-of-ingest)
  - [Predecessor identifiers (RFC 083)](#predecessor-identifiers-rfc-083)
  - [Merge behaviour after migration](#merge-behaviour-after-migration)
- [The decision](#the-decision)
  - [Preservation identifiers stay canonical](#preservation-identifiers-stay-canonical)
  - [The redirect contract](#the-redirect-contract)
- [Proposal](#proposal)
  - [Finding the predecessor](#finding-the-predecessor)
  - [Two ingest paths](#two-ingest-paths)
  - [Post-migration merge candidate](#post-migration-merge-candidate)
  - [METS works keep their own id](#mets-works-keep-their-own-id)
  - [The form of the new preservation identifier](#the-form-of-the-new-preservation-identifier)
  - [The multi-volume suffix convention](#the-multi-volume-suffix-convention)
  - [DDS and DLCS changes](#dds-and-dlcs-changes)
  - [Where each identifier lives after migration](#where-each-identifier-lives-after-migration)
  - [Axiell material through the sync](#axiell-material-through-the-sync)
  - [Worked examples](#worked-examples)
- [Alternatives considered](#alternatives-considered)
- [Impact](#impact)
  - [Risks](#risks)
  - [Backwards compatibility](#backwards-compatibility)
  - [Dependencies for each path](#dependencies-for-each-path)
  - [Open questions](#open-questions)
- [Next steps](#next-steps)

---

## Context

### The preservation identifier

Goobi, Archivematica and the storage service share one identifier for each digital object. It names the ingest package, the METS file and every sub-asset file, it is the storage `externalIdentifier` under which versions accumulate, and it is the string those systems emit when a workflow finishes. It is also, today, the canonical IIIF Manifest URI. For digitised content that identifier is the Sierra b-number; for born-digital archival content it is the CALM ref (e.g. `SABTS/A/2/10`). The role is the same in both cases even though the form differs, and the review discussion on this RFC settled on a name for it: the **preservation identifier**.

This RFC is about what the preservation identifier is once Sierra and CALM are gone, and how it relates to the other identifiers a digital object accumulates, namely its source ids in the new systems (the Folio instance id, the Axiell ref) and the public catalogue Work id.

### Current ingest flows

Digital production staff drive digitisation by hand. They pull descriptive metadata from Sierra (the LMS) and use Goobi (intranda) to assemble the file package for an item. Goobi uses the Sierra b-number as the ingest package identifier. It generates the METS files (which record the locations of the sub-assets within the package) and hands the package plus METS to the storage service for preservation. The storage service creates preservation and presentation copies.

From there, two consumers pick the package up:

- The **METS adapter** in the catalogue pipeline reacts to the storage registration and feeds the METS-sourced work into the catalogue pipeline. The pipeline merges that METS work onto the Sierra-sourced work, so the presentation fields (the IIIF location) appear on a single public-facing catalogue work.
- **DLCS / iiif-builder** reads the same package to generate the IIIF presentation and image manifests that the viewer serves.

A package can have several versions. Goobi updates the package, the storage service increments the version, and the latest version is what IIIF and the public catalogue use. The b-number is shared across all of these steps.

```mermaid
sequenceDiagram
    autonumber
    actor DP as Digital production staff
    participant Sierra as Sierra (LMS)
    participant Goobi as Goobi (intranda)
    participant Storage as Storage service
    participant METS as METS adapter
    participant Pipeline as Catalogue pipeline
    participant DLCS as DLCS / iiif-builder
    participant Public as Public catalogue work

    DP->>Sierra: Look up item metadata
    Sierra-->>DP: Descriptive metadata (b-number)
    DP->>Goobi: Assemble file package (id = b-number)
    Goobi->>Goobi: Generate METS (sub-asset locations)
    Goobi->>Storage: Ingest package + METS (space=digitised, externalIdentifier=b-number)
    Storage->>Storage: Create preservation + presentation copies, assign version vN
    Storage-->>METS: registered_bag_notification {space, externalIdentifier=b-number, version}
    METS->>Storage: Fetch bag JSON (presentation copy location)
    METS->>Pipeline: MetsSourcePayload (id = b-number)
    Pipeline->>Pipeline: Merge METS work onto Sierra work (via merge candidate)
    Pipeline->>Public: Item with IIIF DigitalLocation
    Storage-->>DLCS: Package available (keyed by b-number)
    DLCS->>DLCS: Build IIIF presentation + image manifests
    DLCS->>Public: Viewer serves manifests at /presentation/{b-number}
```

Born-digital archival material follows the same shape through Archivematica rather than Goobi. The package is identified by the CALM ref, the storage space is `born-digital` (e.g. `born-digital/SABTS/A/2/10`), the METS transformer falls back to a `calm-ref-no` merge candidate, and the manifest is served at `/presentation/SABTS/A/2/10`. There is no Sierra record and no b-number anywhere in that flow, which is worth keeping in view: a non-b-number preservation identifier is not a new idea, it is how half the estate already works.

There is one historical overlap between the two routes. Archival items digitised through Goobi were given Sierra b-numbers, so an item catalogued in CALM as `SB/1/1/298` can be preserved at `digitised/b19995271` and served at `/presentation/b19995271`. Those items keep their b-numbers forever, exactly like any other digitised item.

### How components are keyed on the preservation identifier

The preservation identifier threads through four components, each keying on it in a different way. The table shows the digitised (b-number) case; the born-digital case substitutes the CALM ref and the `born-digital` space throughout.

| Component | How it keys on the preservation identifier | Reference |
| --- | --- | --- |
| **Storage service** | A bag is the pair `(space, externalIdentifier)` with an auto-incremented version; the S3 path is `space/externalIdentifier/vN/...` (e.g. `digitised/b31497652/v2`). For digitised content the `externalIdentifier` **is** the b-number. On a successful store it publishes `{space, externalIdentifier, version, type}` to the `*_registered_bag_notifications` SNS topic. | `BagId.scala`; [RFC 002](https://docs.wellcomecollection.org/developers/rfcs/002-archival_storage) |
| **METS adapter** | Consumes the storage notification, filters to `space ∈ {digitised, born-digital}`, fetches the bag JSON, stores `MetsSourceData` in a DynamoDB VHS keyed by `Version(externalIdentifier, version)`, and publishes a `MetsSourcePayload` whose `id` is the `externalIdentifier`, the b-number. | `MetsAdapterWorkerService.scala` |
| **METS transformer** | The METS work's own identity is `mets/<b-number>` (`IdentifierType.METS`, lowercased), created as a `Work.Invisible` with `invisibilityReason` `MetsWorksAreNotVisible`. It exists only to merge onto the Sierra work, never to be seen on its own. | `MetsData.scala` |
| **IIIF / iiif-builder** | The manifest URI is keyed on the b-number and is self-identifying (e.g. `https://iiif.wellcomecollection.org/presentation/b28047345`, live, HTTP 200, not redirected to a Work id). The DLCS asset id is `{b-number}_{seq}` (e.g. `b28047345_0032`). iiif-builder loads the package by b-number. Legacy `wellcomelibrary.org/iiif/b…/manifest` URLs 301-redirect to the b-number URLs, so they are treated as permanent and must keep resolving. | n/a |

### The problem after migration

The b-number is embedded in several parts of the system. It appears in:

- the storage location (`digitised/<b-number>/vN`),
- the METS record identity and the merge candidate it emits,
- the IIIF manifest URI and the DLCS asset ids.

After the migration, library records live in Folio with new identifiers. The relationship between the old Sierra b-number and the new Folio identifier has to be carried explicitly, otherwise the digitised content (which still speaks b-number) loses its link to the public-facing record (which now speaks Folio). And for wholly new items there is no b-number at all, so something has to play the preservation identifier role for them.

The archival side is less disrupted on its face, because refs are expected to survive the CALM to Axiell move, but that expectation is itself unconfirmed (see [Open questions](#open-questions)).

### Two kinds of ingest

Two kinds of ingest matter here, and they need different handling:

- **Cross-migration ingest.** The item's record already existed in Sierra and has an old b-number, whether or not it was ever digitised before. The Folio record carries a predecessor relationship back to that b-number.
- **Post-migration ingest.** The item is new. It has no Sierra ancestry and no predecessor.

The presence or absence of a predecessor identifier is the signal we use to tell these two apart.

### Predecessor identifiers (RFC 083)

[RFC 083](../083-stable_identifiers/README.md) addresses the general migration problem: migrated records get new source identifiers, so a naive minter would mint a brand new public catalogue id for every migrated record and break every bookmark, citation, and link.

The fix is to make the minter many-to-one. A Folio or Axiell record that carries a predecessor pointer to its old Sierra b-number or CALM id inherits the existing canonical id instead of minting a new one. Multiple source identifiers share a canonical id only through explicit predecessor relationships. RFC 083 is explicit that "systems such as METS will continue to refer to old Sierra/CALM identifiers indefinitely."

The id_minter has been rewritten as a Python Lambda for this. It uses two tables: `canonical_ids(CanonicalId PK, Status ENUM('free','assigned'))` and `identifiers((OntologyType, SourceSystem, SourceId) PK, CanonicalId FK)`. It mints by claiming free ids from a pool with `SELECT ... FOR UPDATE SKIP LOCKED` and uses idempotent race detection.

The predecessor mechanism is what makes cross-migration ingest tractable: the old b-number keeps resolving to the same canonical id, so anything still keyed on the b-number stays correctly attached.

### Merge behaviour after migration

The merge that puts digitised content onto the public work runs through a merge candidate that resolves to the target work's canonical id:

1. The METS transformer decides the merge candidate by looking at the record identifier. If it matches the Sierra system-number regex it emits a merge candidate `sierra-system-number/<b-number>`, otherwise it falls back to `calm-ref-no` for born-digital (`MetsMergeCandidate.scala`).
2. The Sierra work's own `SourceIdentifier` is also `sierra-system-number/<b-number>`.
3. The id_minter mints both of those to the **same** canonical id. A canonical id is 8 characters from `[2-9a-z]` minus `o,i,l,1` with a letter first.
4. The matcher graphs works by shared canonical id.
5. The merger folds the METS digital item's `DigitalLocation` (the IIIF location) onto the Sierra item. A standalone METS work is never selected as a merge target; for library material the Sierra work is always the target, while digitised archive material merges into a CALM (later Axiell) target instead (see RFC 092). The link is one-way, METS to Sierra; the Sierra work does not reference the METS work.

After the catalogue pipeline migrates to Folio there will be no Sierra-sourced works, and the records library digitisations attach to will be Folio-sourced; digitised archive material attaches to Axiell-sourced works and deliberately has no Folio record, a path covered by RFC 092. Two considerations apply here, and they point in different directions.

**Canonical id continuity.** The canonical id does not change. The predecessor work in the id_minter (RFC 083) means a Folio work carrying a predecessor pointer to its old b-number inherits the *same* canonical id that the b-number had. The METS work still emits `sierra-system-number/<b-number>`, the id_minter still resolves that b-number to that canonical id, and the matcher still graphs by shared canonical id. So the METS work and the Folio work land in the same graph component, and the canonical id that works are redirected to is unchanged. Bookmarks and IIIF URIs keyed on the old id keep resolving.

**Required merger rule changes.** Target selection is coupled to Sierra. The merger picks a target from a fixed precedence list, and every entry in it is a non-Folio predicate: `ebscoWork`, `teiWork`, `singlePhysicalItemCalmWork`, `sierraDigitisedAv`, `physicalSierra`, `sierraWork` (`TargetPrecedence.scala`). Those predicates are defined by identifier type, for example `sierraWork = identifierTypeId(IdentifierType.SierraSystemNumber)` (`WorkPredicates.scala`). The rule that folds the METS digital location onto the target is likewise gated on Sierra: `mergeMetsIntoSierraTarget.isDefinedForTarget = sierraWork` (`ItemsRule.scala`). A Folio work would not satisfy any of these, so as the rules stand today it would not be selected as a target and the METS location would not be folded onto it.

The identifier type already exists: `IdentifierType.FolioInstance` (`id = "folio-instance"`) is defined in `IdentifierType.scala`. What is missing is a Folio predicate in `WorkPredicates`, an entry in `TargetPrecedence`, and a Folio target on the METS fold rule (the fold itself, `appendLocationsFrom`, is generic and does not care about source type). This is merger-rule work, not an id_minter or canonical-id change.

A consequence of this mechanism matters for everything that follows. Which public work a digital object's METS work merges onto is computed at merge time from mutable metadata, and can change when merge rules or the metadata change. The registry of source and canonical ids does not hold that outcome, and nothing upstream of the pipeline can know it at ingest time.

## The decision

### Preservation identifiers stay canonical

An earlier draft of this RFC proposed minting a catalogue-style id at ingest and working towards `presentation/{workId}` as the canonical IIIF URI (the position of [RFC 085](../085-IIIF-Identities-and-Migration/README.md)). The review discussion on [PR #159](https://github.com/wellcomecollection/docs/pull/159) reversed that proposal, for three independent reasons, each sufficient on its own:

1. **The pipeline constraint.** The METS-sourced work can never be given the public work's canonical id, because the merge that links them is computed downstream at merge time and its outcome is mutable. Baking a merge-derived id into immutable artefacts (S3 keys, METS filenames, JP2 names) would make permanent object names depend on a mutable join.
2. **Works and digital objects are not 1:1.** A merged work can aggregate multiple storage objects, so manifest to work was never guaranteed one-to-one. Keeping the id schemes visibly distinct avoids false expectations when merge rules change.
3. **URI consistency.** Canvas ids, image URIs and annotation targets derive from METS filenames and can never be redirected, because IIIF clients string-match ids inside the JSON rather than dereferencing them. Moving the manifest URI to the Work id would rename only the outer URI while everything inside every document keeps the preservation identifier, creating permanent internal inconsistency for old and new content alike. Keeping the preservation identifier canonical is the only arrangement where a manifest and its contents agree.

The agreed position is therefore:

- The preservation identifier stays the canonical IIIF Manifest URI, for old and new content alike. `https://iiif.wellcomecollection.org/presentation/b28855541` stays canonical forever, full of image links like `b28855541_0001.jp2`; a new digitised item preserved under id `P` is served at `/presentation/P`, full of image links like `P_0001.jp2`.
- Nothing is minted at ingest. The catalogue pipeline continues to mint canonical ids downstream exactly as it does today; digital production assigns preservation identifiers but never touches the catalogue id space.
- The Work id never appears in a canonical digital-object URI. It appears only as a redirect source (see below).
- The Identifiers API ([RFC 089](../089-identifiers-api/README.md)) stays read-only.

The cost is deliberate and worth recording plainly. The work page (`/works/{workId}`) and the digital object it presents (`/presentation/{preservationId}`) permanently stop sharing a tail, trading URL elegance for internal consistency and a much smaller system. Nothing breaks, because the Work id form redirects and the catalogue API's digital locations carry the real manifest URI, so links are followed rather than constructed.

### The redirect contract

The DDS continues its redirect duty, and under this decision that duty becomes a committed contract covering all content: given a Work id, `/presentation/{workId}` redirects cheaply to `/presentation/{preservationId}`. This already works for both kinds of content. `/presentation/k6y5ykqz` 301s to `/presentation/b28855541` for digitised, and `/presentation/h3jc4wga` 301s to `/presentation/SABTS/A/2/10` for born-digital. What this decision changes is the status of that behaviour rather than the behaviour itself: an informal convenience becomes a contract the public URI scheme depends on, so it needs to hold for every digital object and survive reprocessing.

The binding that backs this redirect is merge-derived, so it cannot come from the ID Registry; which work a digital object merged into is catalogue knowledge. The DDS holds it in its own records (the identity service's stored `CatalogueId`, refreshed when a package is reprocessed), with the catalogue API as the authoritative source. The Identifiers API complements this with source-id to canonical-id translation but does not replace it.

## Proposal

Goobi pulls the record from Folio itself and applies the predecessor rule, replacing the Sierra and MarcEdit step digital production use today. Staff give Goobi bib-level identifiers (b-numbers, or Folio HRIDs); Goobi resolves each against Folio by HRID or identifier value, fetches the MARC, sets 001 and 907 to the preservation identifier and names the process from it. Nothing is minted at any point. The scoping is recorded in platform#6669 (2026-10-13); digital production confirmed on 2026-10-13 that request lists are bib-level and that an in-Goobi pull is the form they prefer.

Intranda build this, agreed at a meeting with them on 2026-11-12, as two packages of work: changing the identifiers Goobi uses for processes and packages, and pulling the metadata from Folio in place of a file import. Both are tracked in platform#6769. The predecessor rule is not something Goobi's standard catalogue plugins apply, so Intranda work was needed on any route.

Intranda's preferred route is Z39.50 or SRU, which is mostly configuration in Goobi. Folio has no Z39.50 module on Wellcome's tenants; EBSCO host a Z39.50 server alongside them, and set one up for the Folio test environment on 2026-11-24. Which identifiers that server can search on is not yet confirmed. If it cannot search on the Sierra system number identifier, Goobi uses the Folio REST API (inventory and source records through Okapi) instead, which is development work for Intranda. Axiell-synced stubs have no source record, so Z39.50 cannot serve them and they need the REST API whichever route serves migrated records (see [Finding the predecessor](#finding-the-predecessor)). Intranda develop and test against the Folio test environment, a copy of production, with a read-only account that exists only there.

A platform-built export tool, taking a CSV of identifiers and writing marc.xml for Goobi's existing mass import, was the primary mechanism from 2026-10-13 until the 2026-11-12 meeting. It is kept as the fallback if Intranda cannot deliver the Folio pull in time for Sierra's retirement (see [Alternatives considered](#alternatives-considered)).

Behaviour splits on the predecessor signal:

- **Cross-migration ingest** (predecessor present): reuse the old b-number as the preservation identifier.
- **Post-migration ingest** (no predecessor): assign a new preservation identifier according to the scheme in [The form of the new preservation identifier](#the-form-of-the-new-preservation-identifier).

```mermaid
sequenceDiagram
    autonumber
    actor DP as Digital production staff
    participant Goobi as Goobi
    participant Folio as Folio (LMS)
    participant Storage as Storage service
    participant Pipeline as Catalogue pipeline
    participant IIIF as iiif-builder / DLCS
    participant Public as Public catalogue work

    DP->>Goobi: Request records by b-number or HRID
    Goobi->>Folio: Lookup by HRID or identifier value
    Folio-->>Goobi: Instance with no Sierra system number (post-migration path)
    Goobi->>Goobi: Preservation identifier P = the instance HRID
    Goobi->>Folio: Fetch the instance's MARC
    Folio-->>Goobi: MARC (stored for migrated records, generated for stubs)
    Goobi->>Goobi: 001 and 907 = P, package id = P, METS record identifier = P
    Goobi->>Storage: Ingest (space=digitised, externalIdentifier=P)
    Storage-->>Pipeline: registered_bag_notification (externalIdentifier=P)
    Pipeline->>Pipeline: Transformer emits mets/P identity + folio-instance-hrid/P merge candidate
    Pipeline->>Pipeline: id_minter mints canonical ids downstream, exactly as today
    Pipeline->>Public: METS work merged onto Folio work, IIIF location folded on
    Storage-->>IIIF: Package available (keyed by P)
    IIIF->>Public: Serve IIIF manifests at /presentation/P
```

On the cross-migration path the lookup finds a Sierra system number identifier on the instance, `P` is that b-number, the METS record identifier is the b-number too, and the flow is indistinguishable from today's from Goobi onwards. Zero or several matching instances are reported to the user and no process is created; Goobi never chooses between candidates.

### Finding the predecessor

The predecessor signal is read from the Folio instance. The migration writes the old b-number onto each migrated instance as an identifier of the tenant-defined type "Sierra system number", and keeps it in 907 of the stored MARC (verified on the dev tenant on 2026-10-13: `in00006446226` carries `b24042237` under that type and in 907). For stubs the sync stores the b-number the Axiell record cites as a `(Bibliographic Number)` alternative number under the same type (RFC 090). Generated MARC for stubs omits tenant-defined identifier types, so for a stub the predecessor is on the inventory record and not in its MARC. A route that reads only MARC, as Z39.50 and SRU do, finds the predecessor in 907 for migrated records but not for stubs. Stubs are also out of reach of Z39.50 altogether: Net-Z3950-FOLIO cannot serve MARC for an instance without a source record (verified in version 4.4.1, issue ZF-14). Unless EBSCO's hosted server behaves differently, which is to be checked on the test environment, Goobi reads Axiell-synced stubs through the inventory API, and Z39.50 or SRU covers migrated records only.

The ID Registry remains the system of record for predecessor relationships in the catalogue pipeline (RFC 083), and the two can be cross-checked. A disagreement between the registry and the record is a data-quality problem worth failing loudly on, not something to resolve silently in favour of either side.

### Two ingest paths

For **cross-migration ingest** we:

- Reuse the old b-number as the storage `externalIdentifier`, and
- Keep emitting `sierra-system-number/<old-b-number>` as the METS merge candidate.

That means **this path needs no change to the METS transformer** (`MetsMergeCandidate.scala`): a reused b-number still matches the Sierra system-number regex and emits `sierra-system-number/<b-number>` exactly as today. Because the predecessor relationship (RFC 083) keeps the old b-number resolving to the existing canonical id, the merge join key still lands on the right work. The storage version history is preserved because the bag identifier is unchanged. The post-migration path does add a `folio-instance-hrid` branch to the transformer (see [Post-migration merge candidate](#post-migration-merge-candidate)), but that branch is gated on the record identifier, so a cross-migration item carrying a b-number never reaches it; routing cross-migration through it instead would change the merge logic that governs whether digitised content reaches the public work, for no benefit over reusing the b-number.

This holds even though the target becomes a Folio work after migration. The METS work keeps emitting `sierra-system-number/<b-number>`, the id_minter keeps resolving that b-number to the existing canonical id through the predecessor link, and the matcher keeps graphing by shared canonical id. The one piece that does need updating is the merger's target selection, which is currently coupled to Sierra predicates (`TargetPrecedence.scala`, `WorkPredicates.scala`, `ItemsRule.scala`); it needs a `FolioInstance` predicate added so a Folio work can be picked as a target and the METS location folded onto it. See [Merge behaviour after migration](#merge-behaviour-after-migration).

Reuse applies whether or not the item was digitised before the migration. A record with a b-number predecessor that is digitised for the first time after migration still uses the b-number as its preservation identifier: it costs nothing, keeps the transformer untouched, and gives iiif-builder an identifier form it already understands.

For **post-migration ingest** there is no predecessor. Goobi takes the instance HRID as the new preservation identifier `P` and uses it as both the package id and the METS record identifier. The next sections set out the mechanics.

### Post-migration merge candidate

For post-migration ingest the target is a Folio work and there is no b-number to match on, so the METS work must emit a merge candidate that names the Folio instance. The METS record identifier is the HRID, which gives it the same dual role the b-number plays today: it drives both the METS work's own identity (`mets/<hrid>`) and the merge candidate (`folio-instance-hrid/<hrid>`). No extra METS field is needed.

The candidate is on the HRID and not on `folio-instance`, because the pipeline identifies a Folio work by its instance UUID (`folio-instance/<uuid>`) and the METS transformer has no way to turn an HRID into a UUID. The Folio transformer already carries the HRID as an identifier of type `folio-instance-hrid` and emits it as a merge candidate for this purpose (catalogue-pipeline#3836), so the two works meet on the HRID.

The METS side needs a transformer change. `MetsMergeCandidate` today emits `sierra-system-number` for a b-number and otherwise falls back to `calm-ref-no`; it gains a `folio-instance-hrid` branch for record identifiers in the HRID form, with the `calm-ref-no` fallback retained for archival refs. The branching is by shape, which is one of the constraints on identifier forms in [The form of the new preservation identifier](#the-form-of-the-new-preservation-identifier). `MetsData` builds the `mets/<hrid>` own-identity as it builds `mets/<b-number>` today.

The merge runs through the merge candidate, not by the two works sharing a canonical id. The METS work has its own canonical id (see next section), the matcher connects it to the Folio work through the HRID both name, and the merger redirects the METS work onto the Folio work. The Folio-target merger changes in [Merge behaviour after migration](#merge-behaviour-after-migration) are what let the merger select the Folio work and fold the IIIF location on.

### METS works keep their own id

The METS-sourced work keeps its own canonical id, distinct from the public Work id, exactly as today, where `mets/<b-number>` already mints a canonical id distinct from the Sierra work's. We do not collapse anything onto the public Work id.

Nothing about that minting changes. The pipeline id_minter mints the METS work's canonical id downstream when the work first flows through, exactly as it does now. The preservation identifier `P` never enters the pipeline's identifier block at all: it reaches the pipeline only as the storage `externalIdentifier`, which the METS adapter uses as its versioning key, while the transformer works from the record identifier inside the METS XML. The earlier draft's pre-minting, its binding verification, and its fail-loud id_minter guard are all unnecessary once nothing upstream mints.

### The form of the new preservation identifier

For wholly new items something has to be assigned. These strings become public, permanent, cited URLs, S3 keys, METS filenames, JP2 filenames and DLCS references, and they can never be renamed or reused.

**The proposal is the Folio instance HRID**, e.g. `in00012345`, with the Axiell ref keeping its role for born-digital material only. Archive material digitised through Goobi after Sierra takes the same form as everything else on that path: the HRID of the Folio stub the RFC 090 sync creates, or the b-number the stub carries as predecessor where one exists. Nothing that goes through Goobi is keyed on an Axiell ref (digital production confirmed this on 2026-12-04), so the record has to have a stub before it is digitised (see [Axiell material through the sync](#axiell-material-through-the-sync)). The review discussion has supported this form and the rest of this RFC is written on that assumption. What remains is confirmation with digital production and the pipeline team, and agreeing the multi-volume suffix convention below.

The requirements come from the review discussion and the DDS-side review of it. The HRID meets all of them:

- **Unique forever and never reused.** Folio assigns the HRID when the instance is created, so it is already present in the record the ingest app reads and costs no extra service call.
- **Frozen at ingest.** A future migration must not touch it; the predecessor mechanism (RFC 083) is how a future system inherits it, exactly as Folio is inheriting b-numbers now. The apparent objection, that embedding an LMS id repeats the b-number problem, does not hold under this design: the b-number pain was identity coupling to a live system, whereas an identifier frozen at ingest is inherited rather than replaced. The id is a permanent name whose origin happens to be legible, not a live foreign key.
- **Path-element safe and case-stable, lowercase from birth.** It is stamped into S3 keys, METS filenames, IIIF URIs and DLCS string references on day one, upstream of any service. `in00012345` is lowercase alphanumeric with no separators. The one accepted risk in the DDS identity service today is CALM ref case-collision on a lowercased key, and a new scheme should not inherit it.
- **Distinguishable from the b-number regex and from CALM refs.** The METS transformer picks between `sierra-system-number`, `folio-instance-hrid` and `calm-ref-no` by inspecting the record identifier, with no service call available in the transform path, so this one is a hard requirement rather than a convenience. The `in` prefix and digit tail satisfy it.
- **Distinct from the catalogue Work id scheme** (8 chars of `[2-9a-z]` minus `o,i,l,1`). The HRID is the wrong length and alphabet, so it satisfies this too. How much weight this deserves is under discussion: it lets the DDS classify identifiers cheaply and preserves the debugging property that a storage id and a work id can never be confused, but the DDS could instead resolve by lookup and persist the answer. Choosing the HRID makes the question moot either way.
- **A defined multi-volume suffix convention.** Goobi stamps `<id>_0002`-style suffixes into METS and JP2 names for multi-volume items. `in00012345_0002` splits unambiguously into package id and volume suffix and does not collide with CALM refs written with underscores (`PPCRI_A_1`), but the convention still has to be written down, because Goobi stamps it into filenames on day one and nothing downstream can correct it afterwards. The proposed convention is in [The multi-volume suffix convention](#the-multi-volume-suffix-convention).

The HRID has a further structural benefit. The storage `externalIdentifier` and the METS record identifier become the same string again, restoring the property both have today with the b-number and collapsing open question 2.

Two alternatives were considered and are not preferred. **A dedicated scheme** (a short prefix plus a random lowercase string) is maximally decoupled and easy to make shape-distinct, but it is opaque to the digital production staff who handle packages between digitisation and preservation, and it reintroduces the divergence between `externalIdentifier` and record identifier. **A UUID** is trivially unique and safe, but hostile in filenames and URLs, opaque, and also divergent.

### The multi-volume suffix convention

Digirati proposed on platform#6936 that an HRID package follows the convention b-number packages use today, with the HRID in the b-number's place. Digital production and Intranda have still to agree it.

| | Today | With an HRID |
| --- | --- | --- |
| Package | `b30413552` | `in00012345` |
| Volume (manifestation) | `b30413552_0001` | `in00012345_0001` |
| Issue within a volume | `b19974760_233_0024` | `in00012345_0001_0003` |
| Image, single-volume package | `b28855541_0001.jp2` | `in00012345_0001.jp2` |
| Image within a volume | `b30413552_0001_0009.jp2` | `in00012345_0001_0009.jp2` |

- The underscore is the only separator. The package id is everything before the first underscore, the second part is the volume, and a third part, where there is one, is the issue.
- The package id contains no underscore and no slash, which `in` plus digits satisfies.
- Identifiers are lowercase as Goobi stamps them, and nothing downstream normalises case.
- Each suffix part is digits. iiif-builder treats a part as an opaque string and widths vary today, so four digits, zero-padded, is the convention for new HRID packages.
- METS keeps the anchor-and-volumes structure: `<hrid>.xml` links `<hrid>_0001.xml`, `<hrid>_0002.xml` and so on.

The convention applies to new packages only. Anything reprocessed under a reused b-number keeps its existing names. Digital production do not expect archive or visual material to have multiple manifestations, and AV would be handled differently (2026-12-04), so the volume and issue parts are expected on Folio-catalogued material.

### DDS and DLCS changes

iiif-builder today infers source system, generator and storage space from identifier shape: a b-number means Sierra, Goobi and the `digitised` space, anything else means CALM, Archivematica and `born-digital`. A new preservation identifier form breaks that inference, and it should not be replaced by a new shape-to-route rule. Today an HRID package comes from Goobi in the `digitised` space, but digital production expect born-digital ingest to accept b-numbers and Folio identifiers in time, so an HRID from Archivematica in `born-digital` is foreseeable. The identifier's shape is used only to split a package id from its volume and issue parts. Because Goobi never keys a package on an Axiell ref, a ref never needs that split, and iiif-builder never has to tell a ref with a volume suffix apart from a longer ref.

This is a much smaller problem than the full [RFC 081](../081-identifiers-in-iiif-builder/README.md) programme, and it is not a gate on this RFC's ingest paths. The DDS identity service already persists identities in its own table, and the facts the parser currently guesses all have authoritative sources at hand: the workflow message origin supplies the generator at ingest, a storage-service probe validates the space, and the Identifiers API resolves any known source identifier to its canonical id and labelled siblings. Shape-based inference shrinks to shape-based candidate generation, paid once per identifier. The DDS finds the public work for a package by asking the catalogue API for works that carry the preservation identifier. For a Folio-catalogued item the Folio work carries the HRID as a `folio-instance-hrid` identifier. For Axiell-catalogued material the public work is the Axiell work, and it carries the HRID because the merger adds each merged source's own identifier (`mets/<hrid>`) to the target, and the `folio-instance-hrid` identifier of a merged Folio work. That is read from the merger rules and is checked by open question 6. A lookup through the ID Registry would not do the same job: `folio-instance-hrid/<hrid>` is minted as a merge candidate with a canonical id of its own, distinct from the Folio work's, so it does not lead to the public work. What remains genuinely local to the DDS is sub-package structure (volume suffixes, canvas naming), which no registry will ever answer, and which the suffix convention above is designed to keep trivial.

The corresponding open item is confirmation that DLCS and iiif-builder tolerate the storage `externalIdentifier` differing from the METS record identifier, which the recommended scheme would make moot by keeping them equal.

### Where each identifier lives after migration

Post-migration, with the recommended scheme (P = the Folio HRID):

| Identifier | What it is | Used for |
| --- | --- | --- |
| `P` | The preservation identifier, the instance HRID, also carried in the METS record identifier | Package handle: storage `externalIdentifier`, METS and JP2 naming, DLCS asset ids, canonical IIIF URI `/presentation/P`. In the METS it drives the own-identity and the merge candidate, the dual role the b-number plays today |
| `mets/<hrid>` | The METS work's source identity | Mints (downstream, as today) the METS work's own canonical id |
| `folio-instance-hrid/<hrid>` | The merge candidate the METS work and the Folio work both emit | The two works meet on it; this is the merge join |
| `folio-instance/<uuid>` | The Folio work's source identity, keyed on the instance UUID | Mints the public Work id for Folio-catalogued material |
| Public Work id | The Folio work's own canonical id, or the Axiell work's for Axiell-catalogued material | The public-facing catalogue work at `/works/{workId}`; `/presentation/{workId}` redirects to `/presentation/P` |

For cross-migration the same shape holds with the b-number as both `P` and the record identifier, and `sierra-system-number` in place of `folio-instance-hrid`, with no transformer change.

### Axiell material through the sync

Everything catalogued in Axiell Collections that is digitised through Goobi is keyed on the HRID of its Folio stub, or on the b-number the stub carries where there is a predecessor. That covers archive material now, and visual material and AV once they are catalogued in Axiell and synced (platform#6697, answered 2026-09-09, and confirmed by collections information on 2026-11-27 in platform#6944). Born-digital material goes through Archivematica and keeps the Axiell ref, unchanged.

The RFC 090 sync writes a stub (an Inventory-native instance, holdings and item) for an Axiell record that is item-level and has its harvest flag set. Folio assigns the stub an instance HRID from the shared `in` sequence, and the stub's instance id is the Axiell GUID (platform#6805). An archive record that is above item level, or not flagged for harvest, has no stub and so no HRID, and it has to be flagged and synced before Goobi can create a process for it. Whether records above item level are ever digitised as a unit is an open question (see [Open questions](#open-questions)).

Three parts of the stub design in RFC 090 are not built yet, and are tracked in platform#6771:

- The stub carries only the Axiell object number as a searchable identifier. The Axiell GUID, the reference number and any predecessor b-number follow in platform#6946. Until then Goobi can resolve a stub by HRID or object number, and cannot apply the predecessor rule to it.
- Every stub has the instance type `text`. A type per Axiell category (platform#6947), with the stub marker, is what lets Goobi set the MARC leader and choose the right document type. The marker in the code is the instance status "Synched by Axiell".
- The sync selects archive records only. Selecting museum and film records is platform#6948, after a check of their record shapes (platform#6945).

Visual and AV material also waits on the Axiell OAI feed being widened from the `archivecatalogue` dataset to the `museum` and `film` datasets where it will land (platform#6770; verified on the production endpoint on 2026-10-13 that neither dataset is in the feed), followed by a full reharvest. Collections information expect the visual and AV migrations to run together, with first data before the end of 2026 and validation from January to March 2027, so Goobi's lookup serves Folio-mastered books and archive stubs first and visual and AV material when those land.

In the catalogue the stub is not the public work. The Axiell work is, and it names its stub with a `folio-instance/<guid>` merge candidate so the Folio stub work merges into it (catalogue-pipeline#3935). A METS work keyed on a stub's HRID therefore reaches the public work in two steps: it meets the stub work on the HRID, and the stub work merges into the Axiell work. A stub that is suppressed from discovery, as unpublished records are (platform#6941), is a deleted work in the pipeline, so its METS work has nothing visible to merge into until the record is published. iiif-builder builds a manifest only when it finds a catalogue work for the package, and acts only on workflow messages, so an item digitised before its record is published gets no manifest until the package is re-run after publication, as today.

### Worked examples

Concrete identifier strings at every layer, for the four permutations. Work ids are illustrative.

**Digitised, cross-migration.** A book catalogued in Sierra as `b18035978`, its record now migrated to Folio instance `in00067890` with a predecessor relationship. It may or may not have been digitised before; either way the b-number is reused.

| Layer | Identifier |
| --- | --- |
| Folio record | `in00067890`, predecessor `b18035978` |
| Preservation identifier | `b18035978` (reused) |
| Storage | `digitised/b18035978/vN` (version history continues) |
| METS file / images | `b18035978.xml`, `b18035978_0001.jp2` |
| METS record identifier | `b18035978` |
| Merge candidate | `sierra-system-number/b18035978` |
| Public Work id | `zjytxny8` (inherited via predecessor) |
| Canonical manifest | `/presentation/b18035978` |
| Redirects | `/presentation/zjytxny8` redirects to `/presentation/b18035978` |

**Digitised, post-migration, Folio-catalogued.** A new printed book, catalogued only in Folio as `in00012345`.

| Layer | Identifier |
| --- | --- |
| Folio record | `in00012345`, no predecessor |
| Preservation identifier | `in00012345`, the Folio instance HRID |
| Storage | `digitised/in00012345/v1` |
| METS file / images | `in00012345.xml`, `in00012345_0001.jp2` |
| METS record identifier | `in00012345` |
| Merge candidate | `folio-instance-hrid/in00012345` |
| Public Work id | `abcd3456` (newly minted, downstream) |
| Canonical manifest | `/presentation/in00012345` |
| Redirects | `/presentation/abcd3456` redirects to `/presentation/in00012345`; the work page is `/works/abcd3456` |

**Digitised, post-migration, Axiell-catalogued.** An archival item digitised through Goobi. Before the migration this item would have been given a b-number through the CALM to Sierra harvest; now the HRID of its Folio stub plays that role. The ref stays on the Axiell record and in Goobi's process title, and is not part of any package, file or manifest name.

| Layer | Identifier |
| --- | --- |
| Axiell record | ref `PPCRI/D/4/2`, item-level and flagged for harvest, no Sierra ancestry |
| Folio stub | `in00054321`, written by the RFC 090 sync, no predecessor |
| Preservation identifier | `in00054321`, the stub's instance HRID |
| Storage | `digitised/in00054321/v1` |
| METS file / images | `in00054321.xml`, `in00054321_0001.jp2` |
| METS record identifier | `in00054321` |
| Merge candidate | `folio-instance-hrid/in00054321`, which reaches the stub's Folio work; the Axiell work's `folio-instance/<guid>` candidate merges the stub work into the Axiell work |
| Public Work id | `mkt6dqe2`, the Axiell work's (newly minted, downstream) |
| Canonical manifest | `/presentation/in00054321` |
| Redirects | `/presentation/mkt6dqe2` redirects to `/presentation/in00054321` |

Where the stub carries a predecessor b-number, as a migrated archive record that was digitised before the migration does, the item follows the first example and reuses the b-number.

**Born-digital, Axiell-catalogued.** Through Archivematica, and unchanged from today in every respect.

| Layer | Identifier |
| --- | --- |
| Axiell record | ref `SABTS/A/2/10` |
| Preservation identifier | `SABTS/A/2/10` |
| Storage | `born-digital/SABTS/A/2/10/v1` |
| Files | original filenames retained, e.g. `BTSARCH.LST`, giving canvas ids like `/presentation/SABTS/A/2/10/canvases/SABTS_A_2_10---BTSARCH.LST` |
| METS record identifier | `SABTS/A/2/10` |
| Merge candidate | `calm-ref-no/SABTS/A/2/10` |
| Public Work id | `h3jc4wga` |
| Canonical manifest | `/presentation/SABTS/A/2/10` |
| Redirects | `/presentation/h3jc4wga` redirects to `/presentation/SABTS/A/2/10`, as it does today |

File naming is the one place where born-digital genuinely differs from the digitised examples above. Archivematica does not rename anything, so born-digital files keep the names they arrived with, subject to URL-safety changes, and the DLCS-served URI keeps that original name at the tail. There is no `<P>_0001.jp2` sequence and no multi-volume suffix, so the suffix convention in open question 1 applies only to Goobi digitisation. The preservation identifier names the package; the files inside keep their own names.

A fifth permutation, born-digital material catalogued in Folio, is expected eventually (it was the original driver for the DDS identity service in RFC 081). It takes the same shape as the second example with `born-digital` as the space and Archivematica as the generator, and needs no new mechanics beyond those above.

## Alternatives considered

**Use the Work id as the canonical manifest URI.** The position of RFC 085 as drafted, and of the earlier version of this RFC. Rejected for the three reasons in [The decision](#the-decision): the merge that binds a digital object to its public work is computed downstream from mutable metadata, so the Work id cannot be baked into immutable artefacts; works and digital objects are not reliably 1:1; and canvas ids, image URIs and annotation targets can never be redirected, so the flip would buy a matching URL tail at the cost of permanent internal inconsistency in every document.

**Mint catalogue-style ids at ingest.** The earlier draft of this RFC: a secured resolve-or-mint endpoint on the Identifiers API, a pre-minted canonical id C as the storage handle, the transformer carrying C into the identifier block, and a fail-loud id_minter guard verifying the binding. Withdrawn. Once the manifest URI does not need to be a catalogue-style id, the minted handle buys nothing the preservation identifier does not already provide, and the design carried real costs: a write path on an otherwise read-only API, a second minting client, new id_minter verification behaviour, a transformer change to carry the id, and a hard dependency on RFC 081's identity service before any post-migration item could be ingested.

**Mint an independent digitisation identifier.** Raised at the 2026-08 meeting with digital production and collections information, and the direction platform#6669 was opened to scope: an identifier minted outside Folio and Axiell, carried into Goobi in the marc.xml and written back to the source record. Parked on 2026-10-13. Once visual and AV material has Folio stubs with Folio-assigned HRIDs (see [Axiell material through the sync](#axiell-material-through-the-sync)), the HRID with b-number reuse covers every case the independent identifier was proposed for, and the minted identifier would add a minting service, a write-back into two source systems and a third identifier shape for every consumer, for no gain in coverage. It is revisited if the sync cannot assign real HRIDs, if digitising before cataloguing turns out to be a real workflow, if collections information will not sync a material type digital production needs, or if a third identifier shape becomes unavoidable for another reason.

**A platform-built export tool.** The primary mechanism from 2026-10-13 until the 2026-11-12 meeting with Intranda: staff drop a CSV of bib-level identifiers into an S3 requests prefix, and the tool resolves each against Folio inventory, fetches the MARC from mod-oai-pmh through Okapi, sets 001 and 907 to the preservation identifier and writes one marc.xml per record and a results CSV for Goobi's existing mass import. Digital production found the CSV round trip workable but preferred an in-Goobi pull, and Intranda need to change Goobi's identifiers either way, so building the lookup into Goobi removes a platform-owned service and a manual step. The tool is kept as the fallback if Intranda cannot deliver the Folio pull before Sierra retires; its specification is in platform#6411.

**Feed the Folio id into Goobi as the package id for existing items.** The simplest option for cross-migration would be to use the Folio id where the b-number is used today. This breaks two independent mechanisms.

The first is storage versioning. The `externalIdentifier` is effectively immutable; there is no rename operation. Whether the storage service creates a new bag or updates an existing one is decided purely by whether the `(space, externalIdentifier)` pair already exists. Changing the identifier produces a different bag whose version counter starts again at v1, and the version history that IIIF and the catalogue rely on does not carry across.

The second, and more serious because it is silent, is the merge join key. If the package identifier moved off the b-number, `MetsMergeCandidate` would emit a non-matching candidate, the id_minter would mint a *different* canonical id, the matcher would leave the two works in separate graph components, and the digitised content would never reach the public work. The METS work stays invisible (`MetsWorksAreNotVisible`), so nothing is surfaced and no error is raised. The digitisation would be missing from the public record with no error and no obvious signal.

Neither mechanism applies to wholly new items, which have no history to reset and whose merge candidate is driven by the Folio id in any case. That is why the Folio HRID is proposed for the *new-item* scheme in [The form of the new preservation identifier](#the-form-of-the-new-preservation-identifier) while remaining rejected as a replacement identifier for existing ones.

## Impact

### Risks

The principal risk is unchanged from the earlier draft: a mis-handled package identifier leaves digitised content invisible on the public record with no error, because the METS work is invisible by design. The mitigation is now simpler. The cross-migration path reuses the b-number so the join key is untouched, and the post-migration path drives the merge from the METS record identifier exactly as today, so the failure mode reduces to a wrong or missing record identifier, the same class of error the current system already carries.

### Backwards compatibility

This decision is maximally conservative for existing URIs. Every `https://iiif.wellcomecollection.org/presentation/{b-number}` URL and every born-digital ref URL stays canonical rather than becoming a redirect, and the `wellcomelibrary.org` 301s keep resolving unchanged. External annotations whose targets embed b-number canvas ids remain consistent with the manifests that contain them. The only new behaviour is that new items appear under new preservation identifiers, with no pre-existing URLs to preserve. Work-id redirects already cover digitised and born-digital content alike, so committing to them as a contract adds an obligation rather than a URL.

### Dependencies for each path

After the catalogue pipeline migrates to Folio, **both** paths need the Folio-target merger rules: a predicate in `WorkPredicates`, an entry in `TargetPrecedence`, and a Folio target on the METS fold rule in `ItemsRule`. In both cases the work a digitisation attaches to is now a Folio work.

The **post-migration path additionally** depends on:

1. the Folio HRID being confirmed as the preservation identifier, and its suffix convention defined (open question 1), since Goobi stamps both into filenames on day one,
2. the `folio-instance-hrid` branch in the METS transformer (`MetsMergeCandidate`, plus the `mets/<hrid>` own-identity in `MetsData`), and
3. the DDS recognising the new identifier form (shape-distinct classification plus the authoritative-source lookups in [DDS and DLCS changes](#dds-and-dlcs-changes)), coordinated with Digirati. This is a bounded DDS change, not the full RFC 081 programme.

Cross-migration needs none of these: it reuses the b-number, keeps the transformer on `sierra-system-number`, and gives iiif-builder an identifier it already understands.

### Open questions

1. **Confirming the Folio HRID, and the multi-volume suffix convention.** The form itself is proposed rather than open (see [The form of the new preservation identifier](#the-form-of-the-new-preservation-identifier)). Digital production confirmed on 2026-10-13 that their request lists are bib-level b-numbers and that they understand the HRID as the equivalent after migration. Digirati proposed the suffix convention recorded in [The multi-volume suffix convention](#the-multi-volume-suffix-convention) on 2026-12-03. Formal sign-off on the form is still outstanding from digital production, Digirati and Internet Archive, and on the suffix convention from digital production and Intranda. The convention cannot be left implicit because Goobi stamps it into METS and JP2 filenames upstream of any service. It is tracked in platform#6936.
2. **Storage identifier and record identifier divergence.** Post-migration the storage `externalIdentifier` (P) need not be the same string as the METS record identifier. Today both are the b-number, and whether iiif-builder and DLCS rely on the two being equal is unconfirmed: iiif-builder loads the package by its storage handle but derives Canvas and DLCS asset identifiers from file names recorded in the METS. Choosing the Folio HRID as P keeps the two equal and makes this question moot; any other scheme must answer it before the post-migration path ships.
3. **Axiell ref stability across the CALM migration.** The born-digital story above assumes archival refs survive the move to Axiell Collections identically, in which case born-digital needs no change, ever. If refs can be restructured in Axiell, born-digital needs the same predecessor mechanism as b-numbers, and that mechanism is currently only specified for Sierra to Folio. Related: whether the METS merge candidate for born-digital material stays `calm-ref-no` or becomes an Axiell identifier type, which touches the same transformer fallback. Axiell-catalogued material digitised through Goobi does not use that fallback, because its METS names the stub's HRID.
4. **The AV e-bib rule.** For AV the storage package was ingested under the e-bib's b-number rather than the physical bib's, because the merger attaches METS to the e-bib (platform#4876). A predecessor lookup from the physical record therefore returns the wrong b-number, and Goobi's lookup has to consult the linked e-bib, or what the storage service holds, before treating the item as new. Which record a request names for AV is undecided.
5. **Which identifiers the hosted Z39.50 server can search.** Intranda's configuration-only route needs searches on the instance HRID and on the Sierra system number identifier. EBSCO are confirming the searchable fields; if either search is missing, Goobi uses the Folio REST API for that step. Axiell-synced stubs need the REST API in any case (see [Finding the predecessor](#finding-the-predecessor)), so Intranda's estimate should cover both routes.
6. **The merge path for Axiell material digitised under a stub HRID.** The METS work meets the stub's Folio work on the HRID, and the stub work merges into the Axiell work through the candidate catalogue-pipeline#3935 added. Each step exists or is specified, but the three works have not been run through the matcher and merger together, and the merger has to choose the Axiell work as the target and fold the METS location onto it. The run should also confirm that the merged Axiell work lists the HRID among its identifiers (as `mets/<hrid>` and `folio-instance-hrid/<hrid>`), since that is how iiif-builder finds the public work for the package and builds the Work-id redirect.
7. **Archive records with no stub.** The sync writes stubs for item-level records flagged for harvest. Whether digital production ever digitise a record above item level as one package, and what flags a record for harvest when a digitisation request arrives before collections information have flagged it, are to be confirmed with digital production and collections information.

## Next steps

1. **Confirm the Folio HRID and agree its multi-volume suffix convention** (open question 1) with digital production, the pipeline team and Digirati, since all three consume its shape.
2. **Intranda build the Folio pull and the identifier change in Goobi** described in [Proposal](#proposal), tracked in platform#6769 (the identifier change in platform#6937 and the pull in platform#6938): resolve by HRID or b-number, apply the predecessor rule, set 001 and 907, and name the process and package from the preservation identifier. Platform give Intranda a read-only account on the Folio test environment and a sample marc.xml built from real records, and digital production accept the result there.
3. **Keep the platform export tool as the fallback** (platform#6411), built only if Intranda cannot deliver the Folio pull in time. Timing is not pressing: digital production have created enough Sierra records to work until March 2027 (Nicola Cook, 2026-10-13), so the first batch sourced from Folio is expected after that date and cross-migration reuse of b-numbers remains the live path until then. Whether any accession catalogued only in Folio is wanted for digitisation before March is an open residual.
4. **Cross-migration first.** It is the lower-risk path: reuse the b-number, leave the METS transformer untouched, and lean on the RFC 083 predecessor relationship to keep canonical ids stable. It needs only the Folio-target merger rules (step 6).
5. **Add the `folio-instance-hrid` transformer branch** (`MetsMergeCandidate`, `MetsData`), shape-gated so b-numbers and refs are unaffected.
6. **Update the merger rules for Folio targets.** Add a `FolioInstance` predicate to `WorkPredicates`, an entry to `TargetPrecedence`, and a Folio target on the METS fold rule in `ItemsRule`, so that after migration a Folio work is selected as the merge target. Both paths need this; it does not touch the id_minter or the canonical id, and it is independent of the transformer change.
7. **Scope the DDS recognition change with Digirati**: shape-distinct classification of the new form, authoritative-source lookups for generator and space, and committing to the Work-id redirect behaviour the DDS already provides as a contract.
8. **Amend RFC 085** to invert its "Use the Work ID" position, as a deliverable of this RFC rather than a follow-up intention, so the two documents do not disagree in the interim.
9. **Resolve the open questions**, in particular Axiell ref stability (open question 3), which decides whether born-digital needs predecessor support at all.
10. **Keep existing IIIF URLs permanent.** Existing `iiif.wellcomecollection.org/presentation/{b-number}` URLs, born-digital ref URLs and the `wellcomelibrary.org` redirects stay canonical and keep resolving; this decision strengthens that guarantee rather than weakening it.

| Aspect | Cross-migration ingest | Post-migration ingest |
| --- | --- | --- |
| Predecessor present? | Yes | No |
| Signal | Sierra system number identifier on the Folio instance | No such identifier |
| Preservation identifier (storage `externalIdentifier`) | Reused old b-number | The Folio HRID |
| METS record identifier | b-number | The Folio HRID |
| METS merge candidate | `sierra-system-number/<old-b-number>` | `folio-instance-hrid/<hrid>` |
| Folio-target merger rules | Required after migration | Required after migration |
| Public work canonical id | Inherited via RFC 083 predecessor link | Newly minted downstream from `folio-instance` |
| Canonical manifest URI | `/presentation/<b-number>` (unchanged) | `/presentation/<P>` |
| Storage version history | Preserved (id unchanged) | Starts at v1 (new item, expected) |

Axiell stubs follow the post-migration column, or the cross-migration column where the stub carries a predecessor b-number, and their public work is the Axiell work the stub merges into. AV and visual material stays on the Sierra route until it migrates to Axiell and reaches Folio through the sync.
