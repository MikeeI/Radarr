# Issue and Pull Request Publication Status

This file is the sole source of truth for every finding's ID, delivery mode, lifecycle status, evidence, and location.
Read and update this ledger instead of inferring state from chat history, clone reports, or earlier reviews.
`FORMAT.md` owns research, drafting, implementation authorization, approval, and publication rules.

Next finding ID: ISSUE-2026-015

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
