# ISSUE-005 — frontend settings: bulk provider modals duplicate presentation workflow

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: Medium
Type: DRY — structural and orchestration duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Download client, import list, and indexer management modals repeat table, loading, selection, footer, and modal rendering.
Their edit payloads and actions differ, so a presentational frame is safer than a generic domain workflow hook.

## Reach and impact

Reach [S]: Common loading, empty-state, selection, action-footer, and confirmation UX changes all three modals.
Impact [S]: Common UX fixes require three edits and can leave one provider screen inconsistent.
Impact [N]: No current bulk mutation mismatch has been reproduced.

## Evidence

- [S] `frontend/src/Settings/DownloadClients/DownloadClients/Manage/ManageDownloadClientsModalContent.tsx:87-314` contains the download client implementation.
- [S] `frontend/src/Settings/ImportLists/ImportLists/Manage/ManageImportListsModalContent.tsx:91-300` contains the import list implementation.
- [S] `frontend/src/Settings/Indexers/Indexers/Manage/ManageIndexersModalContent.tsx:87-309` contains the indexer implementation.
- [S] LSP symbol trees show matching selection, modal-state, delete, edit, tag, and rendering structures.
- [S] All three files repeat the condition `!isFetching && !isFetching`.
- [S] Commit `48b9c1e8b` changed the related bulk-management workflows together.
- [S] Existing `useSelectState` already owns part of the shared selection behavior.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Prototype a presentational modal frame for loading, table placement, common footer controls, and confirmations.
Keep columns, rows, selectors, edit payloads, and Redux actions feature-local.

## Bounds

- Reject the abstraction if it requires broad mode flags, many render props, or domain-specific callback matrices.
- Do not hide provider mutation ownership inside a generic hook.

## Verification

- Smoke-test select-all, delete, edit, tags, loading, empty state, and close behavior for all three provider types.
- Use TypeScript diagnostics and LSP references to confirm feature actions remain explicit.
- Compare the proposed frame's prop surface with the duplicated code removed.

## Missing

- Search upstream issues and pull requests for bulk provider UI consolidation.
- Determine whether maintainers accept a shared component or prefer explicit feature components.
- Verify the duplicated `isFetching` condition's intended second predicate.

## Resume

Index: Research bulk modal ownership
Next: Search upstream issues and pull requests for bulk provider UI consolidation.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Common loading, empty-state, selection, action-footer, and confirmation UX changes all three modals.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Prototype a presentational modal frame for loading, table placement, common footer controls, and confirmations.
Cost: Reject the abstraction if it requires broad mode flags, many render props, or domain-specific callback matrices.
