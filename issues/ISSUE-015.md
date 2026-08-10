# ISSUE-015 — add movie: validation failures are hidden by modal lifecycle

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: High
Confidence: High
Type: Correctness — validation output and lifecycle orchestration
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The Add Movie selector derives validation errors and warnings, but the shared modal content does not pass them to `Form`.
The Discover variant also closes immediately after dispatch, before the request can expose a rejected result.

## Reach and impact

Reach [S]: The selector, modal content, and Add Movie actions implement one validation feedback lifecycle.
Impact [S]: A structured HTTP 400 can be retained in Redux while the form receives no validation output.
Impact [S]: Issue #11408 reports that users see the dialog flash and must inspect logs to identify the path conflict.
Impact [N]: Network and HTTP 5xx presentation are not established by this finding.

## Evidence

- [S] `frontend/src/AddMovie/AddNewMovie/AddNewMovieModalContentConnector.js:17-37` derives both validation collections.
- [S] `frontend/src/AddMovie/AddNewMovie/AddNewMovieModalContent.js:203-221` renders `Form` without those collections.
- [S] `frontend/src/Components/Form/Form.tsx:7-40` already owns global validation error and warning presentation.
- [S] `frontend/src/Collection/AddNewMovieCollectionMovieModalContent.tsx:155-158` passes both collections to `Form`.
- [S] `frontend/src/DiscoverMovie/AddNewDiscoverMovieModalContentConnector.js:56-78` closes immediately after dispatch.
- [S] `frontend/src/Store/Actions/addMovieActions.js:115-170` stores `addError` across the Add Movie request lifecycle.
- [S] `frontend/src/Store/Actions/discoverMovieActions.js:691-713` stores the same failure and updates success state.
- [S] [Radarr issue #11408](https://github.com/Radarr/Radarr/issues/11408) reports a flashed dialog and hidden path conflict.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Pass the existing validation collections to `Form` and declare them in the component prop contract.
Clear `addError` when each request starts and let the existing Discover success state close the modal.

## Bounds

- Preserve the current success transition through `isExisting` or item removal after deleting the eager close.
- Do not claim that the existing validation selector covers network failures or HTTP 5xx responses.
- Do not introduce a second error model beside the current settings selector and Redux state.

## Verification

- Reproduce a structured path-conflict response and confirm the modal remains open with the returned validation message.
- Submit a corrected movie and confirm the existing success transition closes the modal.
- Retry after a failure and confirm the previous `addError` is absent while the new request is pending.

## Missing

- Confirm the exact control flow and line ranges on current `upstream/develop`.
- Reproduce the #11408 path-conflict scenario against current upstream.
- Search open and merged pull requests for an active Add Movie validation or modal-lifecycle fix.

## Resume

Index: Reproduce Add Movie validation
Next: Confirm the exact control flow and line ranges on current `upstream/develop`.
Done when: The record contains current evidence resolving this action.
