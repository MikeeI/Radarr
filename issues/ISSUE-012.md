# ISSUE-012 — parse UI: page and modal duplicate the Redux workflow

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — orchestration and output duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The Parse page and Parse modal duplicate title state, fetch, clear, cleanup, loading, errors, and result rendering.
Their only substantial difference is the page or modal container.

## Reach and impact

Reach [S]: Input normalization, request timing, cleanup, errors, help text, and results are one Parse UI contract.
Impact [S]: A one-sided edit can make route and modal parsing behave or render differently.
Impact [N]: No current difference has been reproduced.

## Evidence

- [S] `frontend/src/Parse/Parse.tsx:19-105` contains the page workflow.
- [S] `frontend/src/Parse/ParseModalContent.tsx:26-114` contains the modal workflow.
- [S] Clone analysis found 87 matching workflow and rendering lines.
- [S] Both dispatch the same `fetch` and `clear` actions.
- [S] Both clear parse state on unmount and render the same result conditions.
- [S] Commit `4c2fcef74` changed both views during translation work.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Extract a shared `ParseForm` that owns state, Redux interaction, and result rendering.
Keep Page and Modal wrappers responsible only for their containers and close behavior.

## Bounds

- Do not make the shared form own page titles or modal lifecycle beyond unmount cleanup.
- Preserve autofocus, trim behavior, and clear semantics.

## Verification

- Smoke-test typing, trimming, clear, loading, error, unable-to-parse, and successful result paths.
- Test both Page and Modal wrappers.
- Run TypeScript diagnostics and LSP references for both consumers.

## Missing

- Search upstream issues and pull requests for Parse UI reuse.
- Confirm the current upstream components still have the same state contract.

## Resume

Index: Search Parse UI reuse
Next: Search upstream issues and pull requests for Parse UI reuse.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Input normalization, request timing, cleanup, errors, help text, and results are one Parse UI contract.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Extract a shared `ParseForm` that owns state, Redux interaction, and result rendering.
Cost: Do not make the shared form own page titles or modal lifecycle beyond unmount cleanup.
