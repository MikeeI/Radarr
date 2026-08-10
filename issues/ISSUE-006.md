# ISSUE-006 — wanted: missing and cutoff pages duplicate page state

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: High
Confidence: High
Type: DRY — structural and state duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Missing and Cutoff Unmet repeat most page orchestration and duplicate columns, filters, and persisted defaults.
Missing also owns interactive import behavior, so the consolidation must preserve explicit feature differences.

## Reach and impact

Reach [S]: Paging, selection, search confirmation, status display, columns, filters, and persisted view settings change together.
Impact [S]: Common Wanted behavior requires paired page and store edits.
Impact [N]: No current difference in paging, selection, or status output has been reproduced.

## Evidence

- [S] `frontend/src/Wanted/CutoffUnmet/CutoffUnmet.tsx:59-367` contains one page workflow.
- [S] `frontend/src/Wanted/Missing/Missing.tsx:59-377` contains the matching workflow.
- [S] A full diff changed only 105 lines across the approximately 370-line components.
- [S] `frontend/src/Store/Actions/wantedActions.js:20-197` duplicates page size, sorting, columns, and monitored filters.
- [S] Cutoff Unmet adds a `languages` column while Missing adds interactive import behavior.
- [S] Commit `ef9836d71` corrected movie status on both Wanted pages.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Share column and filter builders first.
Extract only page sections whose props remain small and domain-neutral.
Keep Missing interactive import and mode-specific commands explicit.

## Bounds

- Do not replace two readable pages with a large mode object or conditional component engine.
- Persisted Redux keys and route-specific command names must remain stable.

## Verification

- Smoke-test paging, filtering, sorting, selection, search-all, and row actions on both routes.
- Verify persisted columns and filters survive reload for both store sections.
- Run frontend TypeScript and lint checks on the touched files.

## Missing

- Search upstream work on Wanted page consolidation and state ownership.
- Establish whether maintainers consider this worthwhile without a current behavior defect.

## Resume

Index: Research Wanted consolidation
Next: Search upstream work on Wanted page consolidation and state ownership.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Paging, selection, search confirmation, status display, columns, filters, and persisted view settings change together.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Share column and filter builders first.
Cost: Do not replace two readable pages with a large mode object or conditional component engine.
