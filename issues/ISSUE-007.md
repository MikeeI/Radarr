# ISSUE-007 — frontend tags: four dialogs duplicate apply semantics

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: High
Confidence: High
Type: DRY — logic and output duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Movie, download client, import list, and indexer tag dialogs implement the same add, remove, replace, and preview rules.
Only entity selection and one help-text key are materially different.

## Reach and impact

Reach [S]: Any change to tag application semantics, help text ordering, or preview styling applies to all four entity types.
Impact [S]: A one-sided edit can display or submit different tag semantics by entity type.
Impact [N]: No current cross-entity mismatch has been reproduced.

## Evidence

- [S] `frontend/src/Movie/Index/Select/Tags/TagsModalContent.tsx:28-180` contains the movie copy.
- [S] `frontend/src/Settings/DownloadClients/DownloadClients/Manage/Tags/TagsModalContent.tsx:29-200` contains the client copy.
- [S] `frontend/src/Settings/ImportLists/ImportLists/Manage/Tags/TagsModalContent.tsx:29-198` contains the list copy.
- [S] `frontend/src/Settings/Indexers/Indexers/Manage/Tags/TagsModalContent.tsx:29-198` contains the indexer copy.
- [S] Import list and indexer files differ in only ten lines.
- [S] All copies build the same `add`, `remove`, and `replace` option list.
- [S] All copies use the same removal and addition preview decisions.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

[Showing lines 1-400 of 1588. Use :401 to continue]
Extract a presentational `ApplyTagsModalContent` that owns selection, modes, and preview rendering.
Feature adapters should supply current tag IDs, the entity help text, and the apply callback.

## Bounds

- Do not move Redux entity lookup into the shared presentational component.
- Keep entity-specific state selection and mutation ownership outside the shared UI.

## Verification

- Smoke-test add, remove, and replace for all four entity types.
- Verify existing, added, and removed preview labels for overlapping and missing tags.
- Run TypeScript diagnostics and LSP reference checks.

## Missing

- Search upstream issues and pull requests for shared tag UI work.
- Confirm no newer shared component exists on current `upstream/develop`.

## Resume

Index: Search shared tag UI
Next: Search upstream issues and pull requests for shared tag UI work.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Any change to tag application semantics, help text ordering, or preview styling applies to all four entity types.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: [Showing lines 1-400 of 1588.
Cost: Do not move Redux entity lookup into the shared presentational component.
