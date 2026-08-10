# ISSUE-020 — movie details: modal visibility bypasses the existing state hook

State: Published
Mode: Pull request
Target: New pull request
Location: https://github.com/Radarr/Radarr/pull/11608
Priority: Low
Confidence: High
Type: DRY — local state orchestration duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `MovieDetails` repeated six false-initialized modal states and eleven setter-only open or close callbacks.
The supported `useModalOpenState` hook already owns the same mount-local lifecycle and stable callback behavior.

## Reach and impact

Reach [S]: All six simple modals share the hook's false-initialized, mount-local open and close lifecycle.
The hook was explicitly created for this repetition pattern and is already the Radarr owner across ten production components.
The edit-to-delete transition remains a distinct `MovieDetails` workflow and composes the hook callbacks instead of moving policy into the hook.
Impact [S]: The component had six local owners for lifecycle machinery already represented by the shared hook.
Impact [S]: The implementation removes 29 net lines without combining modal states or changing keyboard-navigation policy.
Impact [N]: No incorrect modal behavior or user-visible divergence was reproduced.

## Evidence

- [S] Current `upstream/develop` commit `c6fef4309de3ffdd5e0e9607ad30beb12d791333` retained the six state pairs and eleven wrappers.
- [S] `frontend/src/Helpers/Hooks/useModalOpenState.ts:3-17` owns independent state plus stable open and close callbacks.
- [S] `frontend/src/Movie/Details/MovieDetails.tsx:256-262` declared six matching modal visibility states.
- [S] `frontend/src/Movie/Details/MovieDetails.tsx:268-298,305-315` contained eleven setter-only wrappers.
- [S] `frontend/src/Movie/Details/MovieDetails.tsx:300-303` separately owned the edit-to-delete transition.
- [S] LSP references found fourteen existing `useModalOpenState` invocations across ten Radarr production components.
- [S] Radarr commit `a7720e829` introduced the hook in 2024 before commit `f815b31c3` converted `MovieDetails` with explicit modal state in 2025.
- [S] Radarr commit `939e45e64` later made keyboard navigation depend on the same six booleans; the implementation preserves that list.
- [S] Exact Radarr issue and pull request searches found no active `useModalOpenState` or `MovieDetails` modal-state consolidation.
- [S] Sonarr pull request [#6533](https://github.com/Sonarr/Sonarr/pull/6533) explicitly introduced the hook to replace the same repeated state and callbacks.
- [S] Commit `b6df1c34e` replaces the local wrappers with six independent hook calls while preserving the composed delete transition.
- [S] The formatted implementation removes 61 lines, adds 32 lines, and reduces the component by 29 net lines.
- [O] https://github.com/Radarr/Radarr/pull/11608 — OPEN; review decision REVIEW_REQUIRED; merge state BLOCKED; checked=2026-08-10.

## Prior art

Coverage: Complete pull request thread and merge metadata checked=2026-08-10.
Gaps:
- Review decision remains REVIEW_REQUIRED; no terminal disposition is present.

Target fit: https://github.com/Radarr/Radarr/pull/11608 — canonical published contribution; OPEN, REVIEW_REQUIRED, and BLOCKED.

## Direction

Commit `b6df1c34e` uses `useModalOpenState(false)` for the six simple modal states in `MovieDetails`.
It keeps `handleDeleteMoviePress` feature-local and closes edit before opening delete through two stable hook callbacks.

## Bounds

- Tuple positions and similarly named callbacks can be miswired despite compatible TypeScript signatures.
- The implementation gives the delete opener a distinct name and declares both composed callbacks as dependencies.
- Each modal retains independent state, and the key handler still reads the same six booleans.
- Poster error state, touch state, modal options, and cross-modal policy remain outside the hook.

## Verification

- Targeted ESLint with `--fix` formatted the changed file successfully.
- The subsequent non-mutating targeted ESLint invocation passed.
- `yarn build` completed successfully with webpack in 11.025 seconds.
- `git diff --check` passed for the contribution branch.
- Source inspection confirmed all six `isOpen` values, close callbacks, and keyboard-gating booleans remain wired to their original consumers.

## Missing

- Review decision and terminal disposition remain pending.

## Resume

Index: Recheck maintainer disposition
Next: Recheck the pull request after a maintainer review, state change, or requested revision.
Done when: The record captures the resulting review, merge, closure, or required revision.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: All six simple modals share the hook's false-initialized, mount-local open and close lifecycle.
The hook was explicitly created for this repetition pattern and is already the Radarr owner across ten production components.
The edit-to-delete transition remains a distinct `MovieDetails` workflow and composes the hook callbacks instead of moving policy into the hook.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Commit `b6df1c34e` uses `useModalOpenState(false)` for the six simple modal states in `MovieDetails`.
Cost: Tuple positions and similarly named callbacks can be miswired despite compatible TypeScript signatures.

## Implementation

Branch: reuse-modal-state-hook
Base: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`
Scope: Commit `b6df1c34e` uses `useModalOpenState(false)` for the six simple modal states in `MovieDetails`.
Commit: b6df1c34e
Push: origin/reuse-modal-state-hook
Checks:

- Targeted ESLint with `--fix` formatted the changed file successfully.
- The subsequent non-mutating targeted ESLint invocation passed.
- `yarn build` completed successfully with webpack in 11.025 seconds.
- `git diff --check` passed for the contribution branch.
- Source inspection confirmed all six `isOpen` values, close callbacks, and keyboard-gating booleans remain wired to their original consumers.

## Draft

Title:

```text
Movie details: reuse the modal state hook
```

Body:

````markdown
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
````
