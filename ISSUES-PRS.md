# Issue and Pull Request Publication Status

This file is the sole source of truth for every finding's ID, delivery mode, lifecycle status, evidence, and location.
Read and update this ledger instead of inferring state from chat history, clone reports, or earlier reviews.
`FORMAT.md` owns research, drafting, implementation authorization, approval, and publication rules.

Next finding ID: ISSUE-2026-025

## Datastore Findings

### ISSUE-2026-001 — datastore: SQL where visitors duplicate dialect-independent traversal

Status: Hold — upstream prior-art and focused database verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; runtime divergence is not reproduced.
Internal priority: High.
Confidence: High.
Type: DRY — algorithm duplication.
Publication target: Undecided.

#### Summary

The PostgreSQL and SQLite where builders duplicate the expression visitor and parameter-building algorithm.
The SQL dialect differences occupy only a few output operations and do not justify two complete traversal owners.

#### Evidence

- `src/NzbDrone.Core/Datastore/WhereBuilderPostgres.cs:22-386` contains the PostgreSQL implementation.
- `src/NzbDrone.Core/Datastore/WhereBuilderSqlite.cs:22-386` contains the SQLite implementation.
- Clone analysis found 293 identical consecutive lines from construction through `ParseEnumerableContains`.
- A complete file diff found only nine dialect-specific changes involving `ANY`, `IN`, `LIKE`, and `ILIKE`.
- `src/NzbDrone.Core/Datastore/WhereBuilder.cs:5-8` currently owns only the shared `Parameters` property.
- `src/NzbDrone.Core/Datastore/Extensions/BuilderExtensions.cs:147-156` selects a builder only by database type.

#### Shared change pressure

Any new supported LINQ expression, parameter rule, null rule, or operator dispatch changes both database backends.

#### Impact

A future one-sided edit can make repository filtering backend-dependent.
No current query mismatch, data corruption, or user-visible failure has been reproduced.

#### Proposed direction

Move dialect-independent traversal and parameter handling into `WhereBuilder`.
Use narrow dialect hooks for collection membership and case-insensitive string SQL.

#### Risks and boundaries

PostgreSQL array parameters and SQLite parameter limits must remain distinct.
The refactor must preserve generated SQL, parameter names, null handling, and concrete-value detection.

#### Verification

- Run existing datastore query coverage against SQLite and PostgreSQL.
- Compare generated SQL and parameters for membership, null, contains, starts-with, and ends-with expressions.
- Confirm every shared `Visit*` and `Parse*` decision has one owner after consolidation.

#### Missing publication evidence

- Search Radarr issues and pull requests for existing PostgreSQL where-builder work.
- Compare the current implementation with Sonarr only as a research lead.
- Establish whether maintainers prefer inheritance hooks, composition, or explicit duplication here.

## Indexer Findings

### ISSUE-2026-002 — indexers: Newznab and Torznab duplicate capability policy

Status: Hold — current behavior is source-proven, but upstream ownership research is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; saved-provider impact is bounded and user impact is not measured.
Internal priority: Medium.
Confidence: High.
Type: DRY — logic and validation duplication.
Publication target: Undecided.

#### Summary

Newznab and Torznab implement the same category flattening, capability validation, page-size selection, and common settings rules.
Torznab adds protocol-specific behavior, so a shared policy is safer than a deeper shared indexer hierarchy.

#### Evidence

- `src/NzbDrone.Core/Indexers/Newznab/Newznab.cs:104-158` duplicates `TestCapabilities`.
- `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:97-151` contains the matching 55-line implementation.
- `src/NzbDrone.Core/Indexers/Newznab/Newznab.cs:186-198` duplicates capability-based page sizing.
- `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:193-205` contains the matching page-size rule.
- `src/NzbDrone.Core/Indexers/Newznab/NewznabSettings.cs:34-48` owns common validation rules.
- `src/NzbDrone.Core/Indexers/Torznab/TorznabSettings.cs:26-40` copies those rules before adding seed criteria.
- `TorznabSettings` derives from `NewznabSettings` at `src/NzbDrone.Core/Indexers/Torznab/TorznabSettings.cs:46`.
- `Torznab.GetDefinition` hardcodes `DownloadProtocol.Usenet` at `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:64`.
- `Torznab.Protocol` correctly returns `DownloadProtocol.Torrent` at `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:23`.
- Presets are mapped at `src/Radarr.Api.V3/ProviderControllerBase.cs:207-211` before normal provider characteristics are reapplied.
- Persisted provider instances are later normalized by `src/NzbDrone.Core/Indexers/IndexerFactory.cs:43-49`.
- Git history contains synchronized Newznab/Torznab capability and page-size changes.

#### Shared change pressure

New search parameters, category semantics, and capability response changes apply to both Nab protocol variants.

#### Impact

The duplicated policy requires paired edits and has already allowed an inconsistent preset protocol value.
The saved provider is normalized later, so no persistent protocol corruption is established.

#### Proposed direction

Extract a focused capability and category policy used by both indexers.
Keep parser choice, protocol, presets, Jackett checks, and torrent-specific validation in concrete implementations.

#### Risks and boundaries

Do not introduce a generic base class that forces Torznab behavior through Newznab abstractions.
Do not unify provider definitions whose external protocol semantics differ.

#### Verification

- Run existing Newznab and Torznab capability checks.
- Verify category warnings, supported search parameters, and page-size fallback for both providers.
- Verify Torznab preset resources and saved providers both report `Torrent`.

#### Missing publication evidence

- Search existing Radarr issues and pull requests for Nab capability consolidation.
- Determine whether the preset protocol mismatch is visible in the current frontend.
- Inspect Sonarr's current ownership only as comparative evidence.

## Download Client Findings

### ISSUE-2026-003 — downloadstation: torrent and usenet clients duplicate validation flow

Status: Hold — diagnostic drift is source-proven; broader functional drift is not reproduced.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; functional user impact is not measured.
Internal priority: Medium.
Confidence: High.
Type: DRY — validation and orchestration duplication.
Publication target: Undecided.

#### Summary

The two Synology DownloadStation clients copy output-path, connection, API-version, ID, and directory helpers.
The clients inherit different protocol bases, so only cohesive shared operations should be extracted.

#### Evidence

- `src/NzbDrone.Core/Download/Clients/DownloadStation/TorrentDownloadStation.cs:115-466` contains six clone regions.
- `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:137-446` contains matching regions.
- Clone blocks range from 18 to 49 lines and cover validation, status, IDs, and directory resolution.
- `TorrentDownloadStation.TestOutputPath` spans `src/NzbDrone.Core/Download/Clients/DownloadStation/TorrentDownloadStation.cs:309-357`.
- `UsenetDownloadStation.TestOutputPath` spans `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:210-259`.
- Both clients duplicate `TestConnection` and `ValidateVersion`.
- `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:291` logs `Error testing Torrent Download Station`.
- No shared DownloadStation base or support owner exists in this directory.

#### Shared change pressure

Synology authentication, API-version support, shared-folder resolution, and download-ID format apply to both protocols.

#### Impact

Diagnostics already identify the wrong protocol in one path.
No divergent task lifecycle, removal behavior, or download result has been reproduced.

#### Proposed direction

Extract shared validation into a narrowly named collaborator.
Extract pure download-ID and directory helpers separately when doing so removes repeated policy.

#### Risks and boundaries

Do not create a support object that owns validation, status mapping, task lifecycle, transport, and presentation together.
Torrent seeding behavior and Usenet completion behavior must remain explicit in their clients.

#### Verification

- Run existing DownloadStation settings and connection validation coverage for both clients.
- Exercise missing destination, missing folder, authentication failure, connection failure, and API-version mismatch.
- Confirm task addition, completion, and removal remain protocol-specific.

#### Missing publication evidence

- Search Radarr and Sonarr history for earlier attempts to share DownloadStation behavior.
- Reproduce the incorrect diagnostic through the current client test endpoint.
- Identify the smallest existing test fixture that covers both validation paths.

## Movie Import Findings

### ISSUE-2026-004 — movie import: quality augmenters duplicate confidence mapping

Status: Hold — the duplicated rule is source-proven; upstream prior-art research is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current result divergence is not established.
Internal priority: High.
Confidence: High.
Type: DRY — mapping duplication.
Publication target: Undecided.

#### Summary

Four quality augmenters map the same detection sources to the same four confidence values.
Three of them duplicate the complete `AugmentQualityResult` construction algorithm.

#### Evidence

- `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromDownloadClientItem.cs:12-44` contains one full mapping copy.
- `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromFileName.cs:12-44` contains a second full copy.
- `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromFolder.cs:12-44` contains a third full copy.
- `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromReleaseName.cs:21-53` repeats the same confidence decisions.
- AST matching found four identical `SourceDetectionSource` mappings.
- Source, resolution, modifier, and revision each repeat the same `Name` to `Tag` decision.
- Commit `bb5f5eeee` changed three augmenter copies in one quality fix.

#### Shared change pressure

Any change to confidence semantics or `QualityModel` interpretation applies to every quality source.

#### Impact

A one-sided edit can alter import or upgrade decisions by source.
No current quality result mismatch has been reproduced.

#### Proposed direction

Make `AugmentQualityResult` or a focused factory own construction from `QualityModel`.
Each augmenter should only select or obtain its quality source.

#### Risks and boundaries

Source selection order and history lookup must remain in their respective augmenters.
The shared mapper must not decide which quality source wins.

#### Verification

- Run the existing `AggregateQualityFixture` coverage.
- Cover source, resolution, modifier, revision, and v0-to-v1 upgrade behavior.
- Search for remaining detection-source-to-confidence mappings after consolidation.

#### Missing publication evidence

- Search current upstream issues and pull requests for quality aggregation ownership work.
- Verify the exact current upstream line ranges and fixture names.

## Frontend Settings Findings

### ISSUE-2026-005 — frontend settings: bulk provider modals duplicate presentation workflow

Status: Hold — large shared blocks are source-proven; the right abstraction boundary needs validation.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; user-visible divergence is not established.
Internal priority: Medium.
Confidence: Medium.
Type: DRY — structural and orchestration duplication.
Publication target: Undecided.

#### Summary

Download client, import list, and indexer management modals repeat table, loading, selection, footer, and modal rendering.
Their edit payloads and actions differ, so a presentational frame is safer than a generic domain workflow hook.

#### Evidence

- `frontend/src/Settings/DownloadClients/DownloadClients/Manage/ManageDownloadClientsModalContent.tsx:87-314` contains the download client implementation.
- `frontend/src/Settings/ImportLists/ImportLists/Manage/ManageImportListsModalContent.tsx:91-300` contains the import list implementation.
- `frontend/src/Settings/Indexers/Indexers/Manage/ManageIndexersModalContent.tsx:87-309` contains the indexer implementation.
- LSP symbol trees show matching selection, modal-state, delete, edit, tag, and rendering structures.
- All three files repeat the condition `!isFetching && !isFetching`.
- Commit `48b9c1e8b` changed the related bulk-management workflows together.
- Existing `useSelectState` already owns part of the shared selection behavior.

#### Shared change pressure

Common loading, empty-state, selection, action-footer, and confirmation UX changes all three modals.

#### Impact

Common UX fixes require three edits and can leave one provider screen inconsistent.
No current bulk mutation mismatch has been reproduced.

#### Proposed direction

Prototype a presentational modal frame for loading, table placement, common footer controls, and confirmations.
Keep columns, rows, selectors, edit payloads, and Redux actions feature-local.

#### Risks and boundaries

Reject the abstraction if it requires broad mode flags, many render props, or domain-specific callback matrices.
Do not hide provider mutation ownership inside a generic hook.

#### Verification

- Smoke-test select-all, delete, edit, tags, loading, empty state, and close behavior for all three provider types.
- Use TypeScript diagnostics and LSP references to confirm feature actions remain explicit.
- Compare the proposed frame's prop surface with the duplicated code removed.

#### Missing publication evidence

- Search upstream issues and pull requests for bulk provider UI consolidation.
- Determine whether maintainers accept a shared component or prefer explicit feature components.
- Verify the duplicated `isFetching` condition's intended second predicate.

### ISSUE-2026-006 — wanted: missing and cutoff pages duplicate page state

Status: Hold — shared page and store decisions are source-proven; implementation scope needs narrowing.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current behavioral divergence is not established.
Internal priority: High.
Confidence: High.
Type: DRY — structural and state duplication.
Publication target: Undecided.

#### Summary

Missing and Cutoff Unmet repeat most page orchestration and duplicate columns, filters, and persisted defaults.
Missing also owns interactive import behavior, so the consolidation must preserve explicit feature differences.

#### Evidence

- `frontend/src/Wanted/CutoffUnmet/CutoffUnmet.tsx:59-367` contains one page workflow.
- `frontend/src/Wanted/Missing/Missing.tsx:59-377` contains the matching workflow.
- A full diff changed only 105 lines across the approximately 370-line components.
- `frontend/src/Store/Actions/wantedActions.js:20-197` duplicates page size, sorting, columns, and monitored filters.
- Cutoff Unmet adds a `languages` column while Missing adds interactive import behavior.
- Commit `ef9836d71` corrected movie status on both Wanted pages.

#### Shared change pressure

Paging, selection, search confirmation, status display, columns, filters, and persisted view settings change together.

#### Impact

Common Wanted behavior requires paired page and store edits.
No current difference in paging, selection, or status output has been reproduced.

#### Proposed direction

Share column and filter builders first.
Extract only page sections whose props remain small and domain-neutral.
Keep Missing interactive import and mode-specific commands explicit.

#### Risks and boundaries

Do not replace two readable pages with a large mode object or conditional component engine.
Persisted Redux keys and route-specific command names must remain stable.

#### Verification

- Smoke-test paging, filtering, sorting, selection, search-all, and row actions on both routes.
- Verify persisted columns and filters survive reload for both store sections.
- Run frontend TypeScript and lint checks on the touched files.

#### Missing publication evidence

- Search upstream work on Wanted page consolidation and state ownership.
- Establish whether maintainers consider this worthwhile without a current behavior defect.

### ISSUE-2026-007 — frontend tags: four dialogs duplicate apply semantics

Status: Hold — the duplication and shared decision are source-proven; prior-art research is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current output divergence is not established.
Internal priority: High.
Confidence: High.
Type: DRY — logic and output duplication.
Publication target: Undecided.

#### Summary

Movie, download client, import list, and indexer tag dialogs implement the same add, remove, replace, and preview rules.
Only entity selection and one help-text key are materially different.

#### Evidence

- `frontend/src/Movie/Index/Select/Tags/TagsModalContent.tsx:28-180` contains the movie copy.
- `frontend/src/Settings/DownloadClients/DownloadClients/Manage/Tags/TagsModalContent.tsx:29-200` contains the client copy.
- `frontend/src/Settings/ImportLists/ImportLists/Manage/Tags/TagsModalContent.tsx:29-198` contains the list copy.
- `frontend/src/Settings/Indexers/Indexers/Manage/Tags/TagsModalContent.tsx:29-198` contains the indexer copy.
- Import list and indexer files differ in only ten lines.
- All copies build the same `add`, `remove`, and `replace` option list.
- All copies use the same removal and addition preview decisions.

#### Shared change pressure

Any change to tag application semantics, help text ordering, or preview styling applies to all four entity types.

#### Impact

A one-sided edit can display or submit different tag semantics by entity type.
No current cross-entity mismatch has been reproduced.

#### Proposed direction

Extract a presentational `ApplyTagsModalContent` that owns selection, modes, and preview rendering.
Feature adapters should supply current tag IDs, the entity help text, and the apply callback.

#### Risks and boundaries

Do not move Redux entity lookup into the shared presentational component.
Keep entity-specific state selection and mutation ownership outside the shared UI.

#### Verification

- Smoke-test add, remove, and replace for all four entity types.
- Verify existing, added, and removed preview labels for overlapping and missing tags.
- Run TypeScript diagnostics and LSP reference checks.

#### Missing publication evidence

- Search upstream issues and pull requests for shared tag UI work.
- Confirm no newer shared component exists on current `upstream/develop`.

## Persistence Findings

### ISSUE-2026-008 — persistence: specification converters duplicate polymorphic JSON parsing

Status: Hold — persistence duplication is source-proven; serialized compatibility needs focused proof.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; stored-data divergence is not established.
Internal priority: Medium.
Confidence: High.
Type: DRY — serialization algorithm duplication.
Publication target: Undecided.

#### Summary

Auto-tagging and custom-format converters duplicate wrapper writing, token validation, type lookup, and list reading.
The interface and namespace resolver are the only material differences.

#### Evidence

- `src/NzbDrone.Core/Datastore/Converters/AutoTagSpecificationConverter.cs:10-74` contains one converter.
- `src/NzbDrone.Core/Datastore/Converters/CustomFormatSpecificationConverter.cs:10-74` contains the second.
- Clone analysis found two matching blocks totaling 48 lines.
- A complete diff changed only interface, namespace, casts, and one comment.
- `src/NzbDrone.Core/Datastore/TableMapping.cs:194-195` registers both handlers side by side.
- Both converters emit a wrapper with `Type` and `Body`.

#### Shared change pressure

Any persisted specification envelope, token rule, or deserialization error policy applies to both specification families.

#### Impact

A one-sided parser change can make stored custom formats and auto tags behave differently.
No incompatible persisted payload or failed round-trip has been reproduced.

#### Proposed direction

Create a generic specification-list converter that owns the envelope and parser algorithm.
Use thin domain-specific type resolvers so namespace and interface ownership remain explicit.

#### Risks and boundaries

Preserve exact type names, JSON shape, token order, exception type, and registered Dapper behavior.
Do not introduce fallback type resolution that hides corrupt persisted data.

#### Verification

- Round-trip representative lists for both registered handlers.
- Read payloads written by the current converter with the consolidated converter.
- Verify malformed tokens and unknown types fail with equivalent diagnostics.

#### Missing publication evidence

- Search upstream history for converter consolidation or persisted-format constraints.
- Identify existing focused converter or datastore type-handler fixtures.

## API Findings

### ISSUE-2026-009 — API: movie translation fallback has multiple owners

Status: Hold — repeated policy and synchronized history are source-proven.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current response mismatch is not reproduced.
Internal priority: Medium.
Confidence: High.
Type: DRY — logic and mapping duplication.
Publication target: Undecided.

#### Summary

Movie, bulk editor, and collection controllers repeat original-language and English-fallback selection.
The collection controller contains both list- and dictionary-based copies of the same policy.

#### Evidence

- `src/Radarr.Api.V3/Collections/CollectionController.cs:239-284` contains two fallback implementations.
- `src/Radarr.Api.V3/Movies/MovieController.cs:213-234` contains a dictionary implementation.
- `src/Radarr.Api.V3/Movies/MovieEditorController.cs:146-167` contains the matching implementation.
- Each path builds original-title metadata for `Language.Original`.
- Each missing dictionary entry falls back to title plus `Language.English`.
- Commit `69a9c7228` changed all three controllers for duplicated translation handling.

#### Shared change pressure

The API's translation and fallback policy applies consistently to movie, collection, and bulk responses.

#### Impact

A one-sided policy change can make API endpoints return different titles for the same metadata and language.
No current endpoint mismatch has been reproduced.

#### Proposed direction

Move translation selection into the movie resource mapping boundary.
Controllers should provide metadata, target language, and available translations without interpreting fallback policy.

#### Risks and boundaries

List lookup and dictionary lookup may remain separate mechanics while sharing fallback ownership.
Preserve original overview behavior and English fallback shape exactly.

#### Verification

- Compare movie, bulk editor, and collection responses for original language.
- Compare all paths when the configured translation is missing.
- Verify duplicate translation records retain current handling.

#### Missing publication evidence

- Search upstream issues and pull requests around commit `69a9c7228` and translation mapping.
- Identify existing API fixtures that cover the three response paths.

### ISSUE-2026-010 — API: discover resource overloads duplicate movie metadata mapping

Status: Hold — the mapping copy is source-proven; upstream prior-art is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current resource divergence is not established.
Internal priority: Medium.
Confidence: High.
Type: DRY — mapping duplication.
Publication target: Undecided.

#### Summary

The `Movie` and `ImportListMovie` overloads map nearly 30 identical fields into `ImportListMoviesResource`.
Only source identity and the import-list membership field require separate handling.

#### Evidence

- `src/Radarr.Api.V3/ImportLists/ImportListMoviesResource.cs:54-88` maps `Movie`.
- `src/Radarr.Api.V3/ImportLists/ImportListMoviesResource.cs:91-126` maps `ImportListMovie`.
- Clone analysis found a 30-line identical initializer region.
- Both copies map releases, language, status, overview, images, ratings, collection, studio, and popularity.
- The `ImportListMovie` overload additionally sets `Lists`.

#### Shared change pressure

Any new Discover resource field backed by shared `MovieMetadata` applies to both source model paths.

#### Impact

A one-sided mapping edit can return incomplete Discover resources depending on source type.
No current field mismatch beyond intentional `Lists` handling is established.

#### Proposed direction

Extract a small `MapMovieMetadata` owner for shared fields.
Keep identity, year source, and import-list membership in the overloads.

#### Risks and boundaries

Do not introduce a shared domain interface solely for API mapping.
Keep the helper feature-local and preserve null behavior.

#### Verification

- Map equivalent `Movie` and `ImportListMovie` metadata and compare shared resource fields.
- Verify `Lists` appears only for the import-list model.
- Search every shared field assignment after consolidation.

#### Missing publication evidence

- Search upstream work on Discover resource mapping.
- Identify existing API mapper coverage or a focused endpoint smoke path.

## Import List Findings

### ISSUE-2026-011 — TMDb import lists: discover parser and paging logic are copied

Status: Hold — parser and request duplication are source-proven; runtime behavior is not reproduced.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; paging and filtering impact are not measured.
Internal priority: Medium.
Confidence: High.
Type: DRY — parser and orchestration duplication.
Publication target: Undecided.

#### Summary

TMDb company and keyword import lists duplicate release-date filtering and discover paging.
Parser and request responsibilities should remain separate even if each receives one shared owner.

#### Evidence

- `src/NzbDrone.Core/ImportLists/TMDb/Company/TMDbCompanyParser.cs:8-41` contains one parser.
- `src/NzbDrone.Core/ImportLists/TMDb/Keyword/TMDbKeywordParser.cs:8-41` contains an identical 34-line parser.
- `src/NzbDrone.Core/ImportLists/TMDb/Company/TMDbCompanyRequestGenerator.cs:8-52` contains one discover request loop.
- `src/NzbDrone.Core/ImportLists/TMDb/Keyword/TMDbKeywordRequestGenerator.cs:8-52` contains the matching request loop.
- Generator differences are settings type, log text, query key, and query value.
- Both fetch `TotalPages` and emit the same numbered page sequence.
- The existing base `TMDbParser` has different missing-release-date behavior.

#### Shared change pressure

TMDb discover response parsing, missing-date policy, endpoint paging, and request construction change together.

#### Impact

A one-sided TMDb API adjustment can make company and keyword lists return different results.
No current paging failure or filtering mismatch has been reproduced.

#### Proposed direction

Use one shared `TMDbDiscoverParser` for the identical response policy.
Use a separate request generator owner parameterized only by filter key, value, and log context.

#### Risks and boundaries

Do not combine parsing and transport into one adapter.
Do not force TMDb v4 list behavior through the v3 discover abstraction.

#### Verification

- Compare company and keyword paging for zero, one, and multiple pages.
- Verify missing release dates are filtered identically.
- Verify query keys remain `with_companies` and `with_keywords`.

#### Missing publication evidence

- Search upstream issues and pull requests for TMDb paging and import-list consolidation.
- Reproduce both list types against the current TMDb boundary or focused HTTP fixtures.

## Parse UI Findings

### ISSUE-2026-012 — parse UI: page and modal duplicate the Redux workflow

Status: Hold — the shared UI workflow is source-proven; prior-art research is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current UI divergence is not established.
Internal priority: Medium.
Confidence: High.
Type: DRY — orchestration and output duplication.
Publication target: Undecided.

#### Summary

The Parse page and Parse modal duplicate title state, fetch, clear, cleanup, loading, errors, and result rendering.
Their only substantial difference is the page or modal container.

#### Evidence

- `frontend/src/Parse/Parse.tsx:19-105` contains the page workflow.
- `frontend/src/Parse/ParseModalContent.tsx:26-114` contains the modal workflow.
- Clone analysis found 87 matching workflow and rendering lines.
- Both dispatch the same `fetch` and `clear` actions.
- Both clear parse state on unmount and render the same result conditions.
- Commit `4c2fcef74` changed both views during translation work.

#### Shared change pressure

Input normalization, request timing, cleanup, errors, help text, and results are one Parse UI contract.

#### Impact

A one-sided edit can make route and modal parsing behave or render differently.
No current difference has been reproduced.

#### Proposed direction

Extract a shared `ParseForm` that owns state, Redux interaction, and result rendering.
Keep Page and Modal wrappers responsible only for their containers and close behavior.

#### Risks and boundaries

Do not make the shared form own page titles or modal lifecycle beyond unmount cleanup.
Preserve autofocus, trim behavior, and clear semantics.

#### Verification

- Smoke-test typing, trimming, clear, loading, error, unable-to-parse, and successful result paths.
- Test both Page and Modal wrappers.
- Run TypeScript diagnostics and LSP references for both consumers.

#### Missing publication evidence

- Search upstream issues and pull requests for Parse UI reuse.
- Confirm the current upstream components still have the same state contract.

## Movie Credits UI Findings

### ISSUE-2026-013 — movie credits: cast and crew posters duplicate interaction logic

Status: Hold — component duplication is source-proven; current behavior is consistent.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; user-visible divergence is not established.
Internal priority: Medium.
Confidence: High.
Type: DRY — structural duplication.
Publication target: Undecided.

#### Summary

Cast and crew poster components duplicate image state, links, monitor controls, import-list editing, and deletion.
The displayed role field and component names are the only material differences.

#### Evidence

- `frontend/src/Movie/Details/Credits/Cast/MovieCastPoster.tsx:20-179` contains the cast component.
- `frontend/src/Movie/Details/Credits/Crew/MovieCrewPoster.tsx:20-177` contains the crew component.
- The complete diff contains six insertions and eight deletions across approximately 178 lines.
- Cast uses `character`; crew uses `job`.
- LSP symbols show matching hooks, callbacks, modal state, image handling, and import-list operations.

#### Shared change pressure

Poster interactions, TMDb links, image failure handling, and import-list management apply to both credit types.

#### Impact

A one-sided UI fix can leave cast and crew with different controls or error behavior.
No current behavior mismatch is established.

#### Proposed direction

Use one `MovieCreditPoster` with an explicit role string.
Keep cast and crew data selection in their parent components.

#### Risks and boundaries

Do not erase the domain distinction between `character` and `job` in the data model.
The shared component should receive display-ready role text rather than infer credit type.

#### Verification

- Smoke-test role text, TMDb link, image failure, monitor state, import-list selection, edit, and delete.
- Run TypeScript diagnostics and LSP reference checks.

#### Missing publication evidence

- Search upstream issues and pull requests for movie-credit component consolidation.
- Confirm maintainers consider the component stable enough to share.

## Service Helper Findings

### ISSUE-2026-014 — service helpers: install and uninstall duplicate the process runner

Status: Hold — duplicate source and diagnostic drift are established; packaging constraints are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; installation failure impact is not reproduced.
Internal priority: Medium.
Confidence: High.
Type: DRY — orchestration and output duplication.
Publication target: Undecided.

#### Summary

The Windows install and uninstall helpers duplicate administrator checks, process startup, and output forwarding.
The copies already disagree on the missing executable message despite using the same executable path.

#### Evidence

- `src/ServiceHelpers/ServiceInstall/ServiceHelper.cs:8-60` contains the install runner.
- `src/ServiceHelpers/ServiceUninstall/ServiceHelper.cs:8-60` contains the uninstall runner.
- The complete files differ only by namespace and one diagnostic string.
- Both compute `RadarrExe` as `Radarr.Console.exe` at line 11.
- Install reports missing `Radarr.Console.exe`.
- Uninstall reports missing `Radarr.exe` at `src/ServiceHelpers/ServiceUninstall/ServiceHelper.cs:23`.
- `src/ServiceHelpers/ServiceInstall/Program.cs:7` passes `/i`; `src/ServiceHelpers/ServiceUninstall/Program.cs:7` passes `/u`.
- Both project files are otherwise identical small `WinExe` projects.

#### Shared change pressure

Executable discovery, privilege checks, child-process ownership, output forwarding, and exit behavior apply to both helpers.

#### Impact

The uninstall diagnostic currently names a different executable than the code checks.
No failed installation, failed uninstallation, or exit-code handling defect has been reproduced.

#### Proposed direction

Move the shared runner to one parent-level source file linked into both projects.
Keep only `/i` and `/u` in the separate entry points required by packaging.

#### Risks and boundaries

Verify distribution tooling expects both executable names before moving source.
Linked source must remain visible and explicit in both project files.

#### Verification

- Build both ServiceHelper projects.
- Inspect packaged binary names and source inclusion.
- Exercise missing executable and non-administrator paths on Windows.
- Verify stdout and stderr forwarding and child-process exit behavior.

#### Missing publication evidence

- Inspect installer and packaging references to both helper binaries.
- Search upstream history for prior helper consolidation or naming decisions.
- Reproduce the incorrect diagnostic in a supported Windows packaging environment.

## Add Movie Findings

### ISSUE-2026-015 — add movie: validation failures are hidden by modal lifecycle

Status: Hold — current upstream reproduction and pull request research are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; external issue reproduction is reported; local runtime behavior is not reproduced.
Internal priority: High.
Confidence: High.
Type: Correctness — validation output and lifecycle orchestration.
Publication target: Undecided.

#### Summary

The Add Movie selector derives validation errors and warnings, but the shared modal content does not pass them to `Form`.
The Discover variant also closes immediately after dispatch, before the request can expose a rejected result.

#### Evidence

- `frontend/src/AddMovie/AddNewMovie/AddNewMovieModalContentConnector.js:17-37` derives both validation collections.
- `frontend/src/AddMovie/AddNewMovie/AddNewMovieModalContent.js:203-221` renders `Form` without those collections.
- `frontend/src/Components/Form/Form.tsx:7-40` already owns global validation error and warning presentation.
- `frontend/src/Collection/AddNewMovieCollectionMovieModalContent.tsx:155-158` passes both collections to `Form`.
- `frontend/src/DiscoverMovie/AddNewDiscoverMovieModalContentConnector.js:56-78` closes immediately after dispatch.
- `frontend/src/Store/Actions/addMovieActions.js:115-170` stores `addError` across the Add Movie request lifecycle.
- `frontend/src/Store/Actions/discoverMovieActions.js:691-713` stores the same failure and updates success state.
- [Radarr issue #11408](https://github.com/Radarr/Radarr/issues/11408) reports a flashed dialog and hidden path conflict.

#### Shared change pressure

The selector, modal content, and Add Movie actions implement one validation feedback lifecycle.

#### Impact

A structured HTTP 400 can be retained in Redux while the form receives no validation output.
Issue #11408 reports that users see the dialog flash and must inspect logs to identify the path conflict.
Network and HTTP 5xx presentation are not established by this finding.

#### Proposed direction

Pass the existing validation collections to `Form` and declare them in the component prop contract.
Clear `addError` when each request starts and let the existing Discover success state close the modal.

#### Risks and boundaries

Preserve the current success transition through `isExisting` or item removal after deleting the eager close.
Do not claim that the existing validation selector covers network failures or HTTP 5xx responses.
Do not introduce a second error model beside the current settings selector and Redux state.

#### Verification

- Reproduce a structured path-conflict response and confirm the modal remains open with the returned validation message.
- Submit a corrected movie and confirm the existing success transition closes the modal.
- Retry after a failure and confirm the previous `addError` is absent while the new request is pending.

#### Missing publication evidence

- Confirm the exact control flow and line ranges on current `upstream/develop`.
- Reproduce the #11408 path-conflict scenario against current upstream.
- Search open and merged pull requests for an active Add Movie validation or modal-lifecycle fix.

## Health Check Findings

### ISSUE-2026-016 — health checks: disabled RSS still reports missing RSS indexers

Status: Hold — expected health policy and current upstream behavior need confirmation.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; external issue impact is reported; policy intent and local runtime behavior are not verified.
Internal priority: Medium.
Confidence: Medium.
Type: Correctness — configuration and health-policy orchestration.
Publication target: Undecided.

#### Summary

`RssSyncInterval` uses zero to disable RSS scheduling, but `IndexerRssCheck` ignores that configuration.
Operators who intentionally disable RSS can therefore retain a health error about having no RSS-enabled indexers.

#### Evidence

- `src/NzbDrone.Core/Configuration/ConfigService.cs:106-110` owns the RSS interval and its default.
- `src/NzbDrone.Core/Jobs/TaskManager.cs:184-198` returns an interval of zero and disables RSS scheduling.
- `src/NzbDrone.Core/HealthCheck/Checks/IndexerRssCheck.cs:8-38` only inspects indexer capabilities.
- `src/NzbDrone.Core/Localization/Core/en.json:1722-1724` documents zero as the RSS-disable value.
- `src/NzbDrone.Core.Test/HealthCheck/Checks/IndexerRssCheckFixture.cs:16-99` owns focused check coverage.
- [Radarr issue #11387](https://github.com/Radarr/Radarr/issues/11387) reports the warning with external automation.
- [Radarr issue #11577](https://github.com/Radarr/Radarr/issues/11577) reports the same intentional configuration.

#### Shared change pressure

The scheduler and RSS health check interpret the same authoritative `RssSyncInterval` setting.

#### Impact

The scheduler disables RSS at zero, but the health check can still classify the resulting indexer state as unhealthy.
The linked issues report persistent health noise, but the desired upstream warning policy is not established.

#### Proposed direction

Let `IndexerRssCheck` return OK when the authoritative RSS interval is zero.
Recheck on `ConfigSavedEvent` so the health state follows configuration changes promptly.

#### Risks and boundaries

This is a product-policy choice because the existing warning remains factually useful for accidental RSS deactivation.
Skip only this RSS capability check at zero and preserve every positive-interval warning and error.
Existing fixture cases must explicitly configure a positive interval because mock integer defaults are zero.

#### Verification

- Update `IndexerRssCheckFixture` so every existing warning and error case uses a positive RSS interval.
- Cover the intentional zero interval in the same fixture and expect an OK result.
- Confirm saving zero or a positive interval causes the health check to be evaluated again.

#### Missing publication evidence

- Confirm the exact behavior on current `upstream/develop`.
- Search complete issue and pull request history for an accepted RSS-disable health policy.
- Obtain maintainer direction on whether zero should suppress the warning or keep accidental deactivation visible.

## Freebox Findings

### ISSUE-2026-017 — freebox: an empty torrent queue can reach LINQ as null

Status: Hold — current response replay and pull request research are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; external issue reproduction is reported; local runtime behavior is not reproduced.
Internal priority: Medium.
Confidence: High.
Type: Correctness — external response normalization.
Publication target: Undecided.

#### Summary

The Freebox torrent-list endpoint can return success without a `result` property for an empty queue.
`GetTorrents()` forwards the resulting null value to a caller that immediately applies LINQ.

#### Evidence

- `src/NzbDrone.Core/Download/Clients/FreeboxDownload/FreeboxDownloadProxy.cs:109-114` returns `.Result` directly.
- `src/NzbDrone.Core/Download/Clients/FreeboxDownload/Responses/FreeboxResponse.cs:10-17` can omit the generic result.
- `src/NzbDrone.Core/Download/Clients/FreeboxDownload/TorrentFreeboxDownload.cs:39-46` calls `.Where` on the returned value.
- [Radarr issue #11388](https://github.com/Radarr/Radarr/issues/11388) reports `success: true` without `result`.
- The same issue reports `ArgumentNullException` from `Enumerable.Where` during each empty-queue poll.

#### Shared change pressure

The Freebox adapter owns translation from the external torrent-list response into Radarr's internal queue contract.

#### Impact

The source path deterministically permits a null LINQ source when Freebox omits `result`.
Issue #11388 reports repeated health errors while the queue is validly empty.

#### Proposed direction

Normalize a missing result to an empty list only in `GetTorrents()`.
Keep the generic `FreeboxResponse<T>` contract unchanged for endpoints where a missing result may mean something else.

#### Risks and boundaries

The endpoint-local fallback treats `success: true` without `result` as an empty queue.
Do not add a global DTO default that could hide malformed responses from unrelated Freebox endpoints.
Preserve existing handling for unsuccessful responses.

#### Verification

- Replay the reported `{"success":true}` torrent-list response and expect an empty non-null queue.
- Confirm the immediate `.Where` consumer completes without an exception.
- Replay a populated response and confirm every torrent remains present.

#### Missing publication evidence

- Confirm the response path on current `upstream/develop`.
- Search open and merged pull requests for an active Freebox empty-queue fix.
- Reproduce the response through a focused existing HTTP fixture or captured provider response.

## Plex Notification Findings

### ISSUE-2026-018 — plex: path refresh stops after the first matching library

Status: Hold — focused service verification and prior-art research are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; external issue reproduction is reported; local runtime behavior is not reproduced.
Internal priority: Medium.
Confidence: High.
Type: Correctness — notification loop orchestration.
Publication target: Undecided.

#### Summary

`PlexServerService` returns after refreshing the first library section whose location matches the imported movie path.
Additional Plex libraries mapped to the same Radarr path are therefore not refreshed.

#### Evidence

- `src/NzbDrone.Core/Notifications/Plex/Server/PlexServerService.cs:98-149` scans sections and locations.
- `src/NzbDrone.Core/Notifications/Plex/Server/PlexServerService.cs:123` returns after the first matching update.
- The existing fallback refreshes every section only when no location matches.
- [Radarr issue #11581](https://github.com/Radarr/Radarr/issues/11581) reproduces two libraries with one shared path.
- The issue reports that import and delete events refresh only the first matching library.

#### Shared change pressure

Path matching and section refreshes are one notification workflow for a single imported or deleted movie path.

#### Impact

The early return deterministically prevents later matching sections from receiving an update.
Issue #11581 reports stale Plex content in the second library after imports and deletions.

#### Proposed direction

Compute the mapped path once and retain every matching `(section, location)` pair.
Update each distinct matching section sequentially and use the existing all-sections fallback only when no pair matches.

#### Risks and boundaries

Retain the matching location because `UpdateSectionPath` uses its path to construct the refresh request.
Preserve synchronous fail-fast behavior and do not introduce parallel or best-effort request semantics.
Do not run the no-match fallback after one or more targeted updates.

#### Verification

- Provide two matching sections and one nonmatching section and expect exactly two targeted proxy updates.
- Confirm each update uses the location associated with its section.
- Provide no matching location and confirm the existing all-sections fallback remains unchanged.

#### Missing publication evidence

- Confirm the exact control flow and line ranges on current `upstream/develop`.
- Reproduce the two-library scenario through the focused service boundary.
- Search open and merged pull requests for an active multi-library refresh fix.

## API Client Schema Findings

### ISSUE-2026-019 — client schema: property-name casing duplicates the common string utility

Status: Ready — verified commit `3e775f3d8` is pushed and the exact pull request draft awaits approval.
Delivery mode: Pull request.
Location: Not published.
Evidence class: Source-proven and verified by focused existing tests; user impact is not measured.
Internal priority: Low.
Confidence: High.
Type: DRY — naming transformation duplication.
Publication target: new pull request.

#### Summary

`SchemaBuilder` owns a private first-character lowercase helper for property names.
The same file already uses the common `FirstCharToLower` extension for client-schema strings.
Both implementations apply invariant lowercase to the first character and preserve the remainder.

#### Evidence

- Current `upstream/develop` commit `c6fef4309de3ffdd5e0e9607ad30beb12d791333` retained the duplicate helper and both callsites.
- `src/NzbDrone.Common/Extensions/StringExtensions.cs:31-39` owns and tests the common `FirstCharToLower` rule.
- `src/Radarr.Http/ClientSchema/SchemaBuilder.cs:134,182` called the private `GetCamelCaseName` helper.
- `src/Radarr.Http/ClientSchema/SchemaBuilder.cs:344-347` implemented the same invariant first-character transformation.
- `src/Radarr.Http/ClientSchema/SchemaBuilder.cs:142,162` already used `FirstCharToLower` for adjacent schema strings.
- Commit `65efa1555` introduced the private helper in 2018.
- Commits `8a9e2dc90` and `91ab518df` introduced the extension and adopted it in `SchemaBuilder` in 2019 without removing the helper.
- Radarr issue and pull request searches found no active owner for this helper consolidation.
- Radarr issues [#2095](https://github.com/Radarr/Radarr/issues/2095) and [#10851](https://github.com/Radarr/Radarr/issues/10851) concern unrelated UI and movie-title casing.
- Radarr pull request [#4950](https://github.com/Radarr/Radarr/pull/4950) concerns case-sensitive localization keys rather than client-schema property naming.
- Sonarr pull request [#6150](https://github.com/Sonarr/Sonarr/pull/6150) changed adjacent schema code but retained the helper and did not propose this consolidation.
- Commit `3e775f3d8` replaces both private-helper calls and deletes the helper with two insertions and seven deletions.

#### Shared change pressure

Client-schema property names and schema string values use one invariant first-character lowercase convention.
The 2019 partial adoption proves that one casing path can change while the older helper remains untouched.
The tested common extension is the existing owner and already serves the same bounded context.

#### Impact

The private helper creates a second owner for one naming transformation and can drift from the tested common utility.
No current schema-name mismatch or user-visible failure has been reproduced.

#### Proposed direction

Commit `3e775f3d8` routes flat and nested property names through `FirstCharToLower`.
It deletes `GetCamelCaseName` without changing mapping, caching, localization, or serialization behavior.

#### Risks and boundaries

`PropertyInfo.Name` is non-empty, so the extension's additional null and empty handling does not affect these callers.
The change preserves flat names such as `firstName` and nested prefixes such as `name.firstName`.
No unrelated schema mapping or casing rule belongs in this pull request.

#### Verification

- `SchemaBuilderFixture` passed all three focused cases with analyzers and the repository StyleCop settings enabled.
- `FirstCharacterToLowerFixture` passed all six focused cases with analyzers and the repository StyleCop settings enabled.
- `git diff --check` passed for the contribution branch.

#### Missing publication evidence

No additional technical publication evidence is required.
Exact draft approval, external publication, upstream review, and merge remain pending.

#### Pull request draft

Title:

```text
Client schema: reuse common property-name casing
```

Body:

```markdown
#### Database Migration

NO

#### Description

##### Summary

`SchemaBuilder` maintained a private `GetCamelCaseName` implementation even though the same class already uses the common `FirstCharToLower` extension for the identical invariant first-character transformation.
This pull request routes flat and nested schema property names through the common extension and removes the duplicate helper without changing generated names.

##### Evidence

- [`SchemaBuilder.cs`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/src/Radarr.Http/ClientSchema/SchemaBuilder.cs#L132-L146) used the private helper for flat property names while using `FirstCharToLower` for adjacent schema values.
- [`SchemaBuilder.cs`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/src/Radarr.Http/ClientSchema/SchemaBuilder.cs#L180-L182) used the same private helper for nested prefixes.
- [`StringExtensions.cs`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/src/NzbDrone.Common/Extensions/StringExtensions.cs#L31-L39) owns the tested common transformation.

##### Changes

- Replace both `GetCamelCaseName(propertyInfo.Name)` calls with `propertyInfo.Name.FirstCharToLower()`.
- Delete the private duplicate helper.
- Preserve the existing mapping cache, localization, conversion, and recursion behavior.

##### Risks and boundaries

- CLR property names are non-empty, so the extension's null and empty handling does not change these callsites.
- Flat and nested field names remain unchanged; this does not alter other client-schema mappings or casing rules.

##### Verification

- `SchemaBuilderFixture` — 3 passed.
- `FirstCharacterToLowerFixture` — 6 passed.
- `git diff --check` — passed.

I checked all relevant issues, comments, pull requests, and support discussions; this pull request is not a duplicate.

#### Screenshot (if UI related)

Not applicable; generated schema names and UI behavior are unchanged.

#### Todos

- [x] Tests — existing focused fixtures passed.
- [x] Translation Keys — not applicable; no user-facing strings changed.
- [x] [Wiki Updates](https://wiki.servarr.com) — not applicable; no user-facing behavior changed.

#### Issues Fixed or Closed by this PR

* None.

#### Disclosure

Investigated thoroughly with GPT-5.6 (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
```

## Movie Details UI Findings

### ISSUE-2026-020 — movie details: modal visibility bypasses the existing state hook

Status: Ready — verified commit `b6df1c34e` is pushed and the exact pull request draft awaits approval.
Delivery mode: Pull request.
Location: Not published.
Evidence class: Source-proven and verified by targeted lint and build; runtime modal behavior is not observed.
Internal priority: Low.
Confidence: High.
Type: DRY — local state orchestration duplication.
Publication target: new pull request.

#### Summary

`MovieDetails` repeated six false-initialized modal states and eleven setter-only open or close callbacks.
The supported `useModalOpenState` hook already owns the same mount-local lifecycle and stable callback behavior.

#### Evidence

- Current `upstream/develop` commit `c6fef4309de3ffdd5e0e9607ad30beb12d791333` retained the six state pairs and eleven wrappers.
- `frontend/src/Helpers/Hooks/useModalOpenState.ts:3-17` owns independent state plus stable open and close callbacks.
- `frontend/src/Movie/Details/MovieDetails.tsx:256-262` declared six matching modal visibility states.
- `frontend/src/Movie/Details/MovieDetails.tsx:268-298,305-315` contained eleven setter-only wrappers.
- `frontend/src/Movie/Details/MovieDetails.tsx:300-303` separately owned the edit-to-delete transition.
- LSP references found fourteen existing `useModalOpenState` invocations across ten Radarr production components.
- Radarr commit `a7720e829` introduced the hook in 2024 before commit `f815b31c3` converted `MovieDetails` with explicit modal state in 2025.
- Radarr commit `939e45e64` later made keyboard navigation depend on the same six booleans; the implementation preserves that list.
- Exact Radarr issue and pull request searches found no active `useModalOpenState` or `MovieDetails` modal-state consolidation.
- Sonarr pull request [#6533](https://github.com/Sonarr/Sonarr/pull/6533) explicitly introduced the hook to replace the same repeated state and callbacks.
- Commit `b6df1c34e` replaces the local wrappers with six independent hook calls while preserving the composed delete transition.
- The formatted implementation removes 61 lines, adds 32 lines, and reduces the component by 29 net lines.

#### Shared change pressure

All six simple modals share the hook's false-initialized, mount-local open and close lifecycle.
The hook was explicitly created for this repetition pattern and is already the Radarr owner across ten production components.
The edit-to-delete transition remains a distinct `MovieDetails` workflow and composes the hook callbacks instead of moving policy into the hook.

#### Impact

The component had six local owners for lifecycle machinery already represented by the shared hook.
The implementation removes 29 net lines without combining modal states or changing keyboard-navigation policy.
No incorrect modal behavior or user-visible divergence was reproduced.

#### Proposed direction

Commit `b6df1c34e` uses `useModalOpenState(false)` for the six simple modal states in `MovieDetails`.
It keeps `handleDeleteMoviePress` feature-local and closes edit before opening delete through two stable hook callbacks.

#### Risks and boundaries

Tuple positions and similarly named callbacks can be miswired despite compatible TypeScript signatures.
The implementation gives the delete opener a distinct name and declares both composed callbacks as dependencies.
Each modal retains independent state, and the key handler still reads the same six booleans.
Poster error state, touch state, modal options, and cross-modal policy remain outside the hook.

#### Verification

- Targeted ESLint with `--fix` formatted the changed file successfully.
- The subsequent non-mutating targeted ESLint invocation passed.
- `yarn build` completed successfully with webpack in 11.025 seconds.
- `git diff --check` passed for the contribution branch.
- Source inspection confirmed all six `isOpen` values, close callbacks, and keyboard-gating booleans remain wired to their original consumers.

#### Missing publication evidence

No additional technical publication evidence is required.
Runtime modal behavior was not manually observed, so the unchanged behavior claim remains source-proven rather than observed.
Exact draft approval, external publication, upstream review, and merge remain pending.

#### Pull request draft

Title:

```text
Movie details: reuse the modal state hook
```

Body:

```markdown
#### Database Migration

NO

#### Description

##### Summary

`MovieDetails` repeated six false-initialized modal states and eleven setter-only open or close callbacks even though `useModalOpenState` already owns that lifecycle elsewhere in the frontend.
This pull request replaces the repeated wrappers with six independent hook calls while keeping the edit-to-delete transition and keyboard-navigation policy local to `MovieDetails`.

##### Evidence

- [`MovieDetails.tsx`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/frontend/src/Movie/Details/MovieDetails.tsx#L255-L315) declared six state pairs and eleven setter-only callbacks.
- [`useModalOpenState.ts`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/frontend/src/Helpers/Hooks/useModalOpenState.ts#L1-L17) owns the same independent state and stable open or close callbacks.
- [Sonarr pull request #6533](https://github.com/Sonarr/Sonarr/pull/6533) documents the hook's original purpose as replacing this exact repetition pattern; Radarr already uses the hook across ten production components.

##### Changes

- Replace six modal `useState(false)` pairs and eleven setter-only wrappers with six independent `useModalOpenState(false)` calls.
- Keep `handleDeleteMoviePress` as the feature-local edit-close and delete-open transition.
- Preserve the same six modal booleans used to disable keyboard navigation.

##### Risks and boundaries

- Each modal retains independent mount-local state; this does not combine modal lifecycle or move transition policy into the hook.
- The delete transition closes edit before opening delete and declares both stable callbacks as dependencies.
- Poster loading, touch handling, modal options, and rendered modal components are unchanged.

##### Verification

- `yarn run eslint --config frontend/.eslintrc.js --ignore-path frontend/.eslintignore frontend/src/Movie/Details/MovieDetails.tsx` — passed.
- `yarn build` — webpack compiled successfully.
- `git diff --check` — passed.

I checked all relevant issues, comments, pull requests, and support discussions; this pull request is not a duplicate.

#### Screenshot (if UI related)

Not applicable; this refactor does not change rendered UI or modal behavior.

#### Todos

- [x] Tests — targeted ESLint and the frontend build passed.
- [x] Translation Keys — not applicable; no user-facing strings changed.
- [x] [Wiki Updates](https://wiki.servarr.com) — not applicable; no user-facing behavior changed.

#### Issues Fixed or Closed by this PR

* None.

#### Disclosure

Investigated thoroughly with GPT-5.6 (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
```

## Build and Test Findings

### ISSUE-2026-021 — test runner: shell wrapper suppresses failed test exit codes

Status: Published.
Delivery mode: Pull request.
Location: https://github.com/Radarr/Radarr/pull/11603
Evidence class: Observed and source-proven.
Internal priority: High.
Confidence: High.
Type: Correctness — test orchestration.
Publication target: new pull request.

#### Summary

`test.sh` classified every captured `dotnet test` exit code as success because every process status is nonnegative.
Failed tests therefore returned zero to shell callers instead of propagating the captured status.

#### Evidence

- `test.sh:76-84` tested whether `EXIT_CODE` was greater than or equal to zero and exited zero on that branch.
- Pull request commit `9158b21b5` replaces the conditional with `exit "$EXIT_CODE"`.
- A stubbed `dotnet` returning `7` caused `test.sh Linux Unit Test` to return `7`.
- A stubbed `dotnet` returning `0` caused the same command to return `0`.

#### Shared change pressure

`test.sh` is the shell boundary that owns both test execution and the status observed by local or automated callers.
Its exit contract must follow the selected `dotnet test` invocation without a second interpretation.

#### Impact

The previous wrapper deterministically hid every failed `dotnet test` run from its caller.
The focused stub reproduction observed both the failing and successful status paths.

#### Proposed direction

Return the captured `dotnet test` status directly after the platform and test-type dispatch.
The published pull request implements this one-line ownership rule.

#### Risks and boundaries

Preserve the existing platform, test-type, coverage, and filter argument construction.
Return zero only when `dotnet test` returns zero and preserve every nonzero status.

#### Verification

- Run the wrapper with a stubbed `dotnet` returning zero and expect zero.
- Run the wrapper with a stubbed `dotnet` returning a nonzero status and expect that exact status.
- Confirm invalid platform or test-type inputs retain their existing dedicated exit codes.

#### Missing publication evidence

No additional publication evidence is required.
Upstream review and merge remain pending.

## Performance Findings

### ISSUE-2026-022 — movie statistics: result linking repeatedly scans every file row

Status: Published.
Delivery mode: Pull request.
Location: https://github.com/Radarr/Radarr/pull/11604
Evidence class: Source-proven with focused verification and controlled microbenchmarking; production impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — result-linking algorithm.
Publication target: new pull request.

#### Summary

`MovieStatisticsRepository.MapResults` searched the complete file-statistics list separately for every movie.
The grouped result sets already share `MovieId`, so one request-local index can own the join.

#### Evidence

- `src/NzbDrone.Core/MovieStats/MovieStatisticsRepository.cs:40-48` used `SingleOrDefault` inside the movie loop.
- `MovieFilesBuilder` groups the file result by `MovieId` at repository lines 70-85.
- Pull request commit `30131bc9f` builds one dictionary and uses `TryGetValue` for each movie.
- `MovieStatisticsFixture` passed all three focused cases after the change.
- `git diff --check` passed for the changed file.
- A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples on the exact pre/post loop bodies.
- With 5,000 movies and 4,000 shuffled file rows, median elapsed time fell from 96.0968 ms to 0.1996 ms (99.79%).
- Median current-thread managed allocations fell from 640,080 to 113,584 bytes (82.25%); checksum `148567209` matched.
- Baseline and candidate elapsed-time coefficients of variation were 2.11% and 20.84%; the candidate ran below one millisecond.

#### Shared change pressure

The movie and file-statistics queries are two halves of one statistics result joined by `MovieId`.
Every full-library and ID-scoped statistics caller depends on the same linking rule.

#### Impact

The source-proven linking cost changes from O(N × F) scans to O(N + F) indexing and lookups.
The controlled synthetic workload measured a 99.79% median elapsed-time reduction for the isolated linking algorithm.
No API endpoint benchmark or production latency reduction has been measured.

#### Proposed direction

Index `filesResult` once by `MovieId` and link each movie with `TryGetValue`.
The published pull request implements this local algorithm change without adding an abstraction.

#### Risks and boundaries

Preserve zero size and missing release-group behavior when a movie has no file row.
Keep duplicate-key failure visible because the SQL grouping is expected to return one row per movie.

#### Verification

- Run `MovieStatisticsFixture` for movies with and without files.
- Compare every returned `MovieStatistics` field before and after the algorithm change.
- The controlled microbenchmark passed the checksum guardrail and the predefined 20% meaningful-improvement threshold.
- Benchmark a representative `/api/v3/movie` response before claiming production latency improvement.

#### Missing publication evidence

An end-to-end API or production workload benchmark remains missing.
Upstream review and merge remain pending.

### ISSUE-2026-023 — queue API: bulk removal rebuilds pending lookup for every ID

Status: Published.
Delivery mode: Pull request.
Location: https://github.com/Radarr/Radarr/pull/11605
Evidence class: Source-proven with focused verification and controlled microbenchmarking; production impact is not measured.
Internal priority: Medium.
Confidence: High.
Type: Performance — request orchestration.
Publication target: new pull request.

#### Summary

`QueueController.RemoveMany` called `FindPendingQueueItem` separately for every requested queue ID.
Each lookup rebuilt and hydrated the complete pending queue before the controller performed any removal.

#### Evidence

- `src/Radarr.Api.V3/Queue/QueueController.cs:96-124` resolved all selected IDs before removing any item.
- `src/NzbDrone.Core/Download/Pending/PendingReleaseService.cs:178-217` rebuilt the pending queue per lookup.
- Pull request commit `ee1cfd5c1` indexes one `GetPendingQueue()` snapshot by queue ID.
- `Radarr.Api.V3` built successfully with the change.
- `PendingReleaseServiceFixture` passed two tests and `QueueFixture` passed two integration tests.
- `git diff --check` passed for the changed file.
- A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples with 1,000 synthetic pending items.
- For 250 selected IDs, median elapsed time fell from 8.2230 ms to 0.0691 ms (99.16%).
- Median current-thread managed allocations fell from 48,048,136 to 225,208 bytes (99.53%); checksum `62750` matched.
- Baseline and candidate elapsed-time coefficients of variation were 6.00% and 4.79%.

#### Shared change pressure

Every selected ID in one bulk request must be classified against the same pre-removal queue state.
That classification has one request-level reason to build and retain a pending lookup.

#### Impact

The initial pending classification changes from B complete queue builds to one build plus B dictionary lookups.
`RemovePendingQueueItems` can still rebuild pending data for each actual pending removal.
The isolated classification benchmark measured a 99.16% median elapsed-time reduction.
It excludes pending-queue hydration and removal, so no request or production latency reduction has been measured.

#### Proposed direction

Build one request-scoped pending queue snapshot and index it by queue ID before classifying selected IDs.
The published pull request implements only this safe controller boundary.

#### Risks and boundaries

Keep pending and tracked removal order, blocklist behavior, and unknown-ID handling unchanged.
Do not apply the snapshot model to bulk grabs, where each download may change state before the next ID.

#### Verification

- Build `Radarr.Api.V3`.
- Run `PendingReleaseServiceFixture` and `QueueFixture`.
- Exercise mixed pending, tracked, duplicate, and unknown IDs while comparing removals and blocklist effects.
- The controlled microbenchmark passed the checksum guardrail and the predefined 20% meaningful-improvement threshold.
- Benchmark real requests with increasing selected-ID and pending-queue counts before claiming production latency improvement.

#### Missing publication evidence

An end-to-end bulk-removal benchmark with real pending-queue hydration remains missing.
Upstream review and merge remain pending.

### ISSUE-2026-024 — movie editor: bulk notifications repeat resource data queries

Status: Published.
Delivery mode: Pull request.
Location: https://github.com/Radarr/Radarr/pull/11606
Evidence class: Source-proven with focused verification and controlled query microbenchmarking; production impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — resource mapping orchestration.
Publication target: new pull request.

#### Summary

`MoviesBulkEditedEvent` mapped each movie through the single-item resource path.
That path issued one translation query and two statistics queries for every edited movie.

#### Evidence

- `src/Radarr.Api.V3/Movies/MovieController.cs:341-346` called `MapToResource` once per event movie.
- `MovieController.cs:177-196` loaded translations, statistics, covers, and root-folder data per movie.
- `MovieStatisticsRepository.cs:34-37` issued two result queries for a single movie.
- `MovieTranslationService.cs:29-32` delegated each metadata translation lookup to its repository.
- Pull request commit `384a90759` adds ID-scoped batch methods and one batch resource mapper.
- `Radarr.Api.V3` built successfully, `MovieStatisticsFixture` passed three tests, and `MovieEditorFixture` passed.
- A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples against warm in-memory SQLite.
- With 10,000 indexed rows and 250 edited IDs, the baseline ran 750 scalar queries and the candidate ran three `IN` queries.
- Median elapsed time fell from 7.2449 ms to 6.8647 ms (5.25%), below the predefined 20% meaningful-improvement threshold.
- Median current-thread managed allocations fell from 948,200 to 190,176 bytes (79.94%); checksum `1179520500` matched.
- Baseline and candidate elapsed-time coefficients of variation were 5.72% and 7.08%.

#### Shared change pressure

Every resource emitted for one bulk-edit event follows the same translation, statistics, cover, and root-folder mapping contract.
The event collection provides one bounded set of IDs for loading that shared data.

#### Impact

The source path changes from N translation plus 2N statistics queries to one translation plus two statistics queries.
Root-folder records are also loaded once per event.
The controlled in-memory query benchmark measured only a 5.25% median elapsed-time reduction, below the acceptance threshold.
It excludes row materialization, controller mapping, SignalR, disk I/O, and connection contention.
No production SQL trace or production latency reduction has been measured.

#### Proposed direction

Load translations and statistics only for the event IDs, load root folders once, and map resources in event order.
The published pull request keeps individual SignalR broadcasts and the single-item mapper unchanged.

#### Risks and boundaries

Preserve resource fields, cover URL conversion, missing-statistics defaults, and broadcast order.
Return without querying when the event collection is empty.
Rebase the statistics repository overlap if pull request #11604 merges first.

#### Verification

- Build `Radarr.Api.V3`.
- Run `MovieStatisticsFixture` and the `MovieEditorFixture` integration test.
- Compare emitted resources and SignalR broadcast order for one and multiple edited movies.
- The controlled query benchmark passed the checksum guardrail but not the predefined 20% meaningful-improvement threshold.
- Count production SQL queries and benchmark the end-to-end bulk-edit path before claiming user-visible latency improvement.

#### Missing publication evidence

A production SQL trace and end-to-end bulk-edit benchmark remain missing.
Upstream review, merge, and possible rebase after pull request #11604 remain pending.