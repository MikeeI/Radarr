# ISSUE-013 — movie credits: cast and crew posters duplicate interaction logic

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — structural duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Cast and crew poster components duplicate image state, links, monitor controls, import-list editing, and deletion.
The displayed role field and component names are the only material differences.

## Reach and impact

Reach [S]: Poster interactions, TMDb links, image failure handling, and import-list management apply to both credit types.
Impact [S]: A one-sided UI fix can leave cast and crew with different controls or error behavior.
Impact [N]: No current behavior mismatch is established.

## Evidence

- [S] `frontend/src/Movie/Details/Credits/Cast/MovieCastPoster.tsx:20-179` contains the cast component.
- [S] `frontend/src/Movie/Details/Credits/Crew/MovieCrewPoster.tsx:20-177` contains the crew component.
- [S] The complete diff contains six insertions and eight deletions across approximately 178 lines.
- [S] Cast uses `character`; crew uses `job`.
- [S] LSP symbols show matching hooks, callbacks, modal state, image handling, and import-list operations.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Use one `MovieCreditPoster` with an explicit role string.
Keep cast and crew data selection in their parent components.

## Bounds

- Do not erase the domain distinction between `character` and `job` in the data model.
- The shared component should receive display-ready role text rather than infer credit type.

## Verification

- Smoke-test role text, TMDb link, image failure, monitor state, import-list selection, edit, and delete.
- Run TypeScript diagnostics and LSP reference checks.

## Missing

- Search upstream issues and pull requests for movie-credit component consolidation.
- Confirm maintainers consider the component stable enough to share.

## Resume

Index: Search credit UI reuse
Next: Search upstream issues and pull requests for movie-credit component consolidation.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Poster interactions, TMDb links, image failure handling, and import-list management apply to both credit types.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Use one `MovieCreditPoster` with an explicit role string.
Cost: Do not erase the domain distinction between `character` and `job` in the data model.
