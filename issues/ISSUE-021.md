# ISSUE-021 — test runner: shell wrapper suppresses failed test exit codes

State: Published
Mode: Pull request
Target: New pull request
Location: https://github.com/Radarr/Radarr/pull/11603
Priority: High
Confidence: High
Type: Correctness — test orchestration
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `test.sh` classified every captured `dotnet test` exit code as success because every process status is nonnegative.
Failed tests therefore returned zero to shell callers instead of propagating the captured status.

## Reach and impact

Reach [S]: `test.sh` is the shell boundary that owns both test execution and the status observed by local or automated callers.
Its exit contract must follow the selected `dotnet test` invocation without a second interpretation.
Impact [S]: The previous wrapper deterministically hid every failed `dotnet test` run from its caller.
Impact [O]: The focused stub reproduction observed both the failing and successful status paths.

## Evidence

- [S] `test.sh:76-84` tested whether `EXIT_CODE` was greater than or equal to zero and exited zero on that branch.
- [S] Pull request commit `9158b21b5` replaces the conditional with `exit "$EXIT_CODE"`.
- [O] A stubbed `dotnet` returning `7` caused `test.sh Linux Unit Test` to return `7`.
- [O] A stubbed `dotnet` returning `0` caused the same command to return `0`.
- [O] https://github.com/Radarr/Radarr/pull/11603 — OPEN; review decision REVIEW_REQUIRED; merge state BLOCKED; checked=2026-08-10.
- [O] https://github.com/Radarr/Radarr/pull/11603#issuecomment-5233795917 — a thread participant recommended waiting for maintainer feedback before further submissions.
- [O] https://github.com/Radarr/Radarr/pull/11603#issuecomment-5233883195 — the author stated that more complex submissions would wait for maintainer direction.

## Prior art

Coverage: Complete pull request thread, both comments, and merge metadata checked=2026-08-10.
Gaps:
- Review decision remains REVIEW_REQUIRED; no terminal disposition is present.

Target fit: https://github.com/Radarr/Radarr/pull/11603 — canonical published contribution; OPEN, REVIEW_REQUIRED, and BLOCKED.

## Direction

Return the captured `dotnet test` status directly after the platform and test-type dispatch.
The published pull request implements this one-line ownership rule.

## Bounds

- Preserve the existing platform, test-type, coverage, and filter argument construction.
- Return zero only when `dotnet test` returns zero and preserve every nonzero status.

## Verification

- Run the wrapper with a stubbed `dotnet` returning zero and expect zero.
- Run the wrapper with a stubbed `dotnet` returning a nonzero status and expect that exact status.
- Confirm invalid platform or test-type inputs retain their existing dedicated exit codes.

## Missing

- Review decision and terminal disposition remain pending.

## Resume

Index: Recheck maintainer disposition
Next: Recheck the pull request after a maintainer review, state change, or requested revision.
Done when: The record captures the resulting review, merge, closure, or required revision.

## Implementation

Branch: fix-test-sh-exit-code
Base: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`
Scope: Return the captured `dotnet test` status directly after the platform and test-type dispatch.
Commit: 9158b21b5
Push: origin/fix-test-sh-exit-code
Checks:

- Run the wrapper with a stubbed `dotnet` returning zero and expect zero.
- Run the wrapper with a stubbed `dotnet` returning a nonzero status and expect that exact status.
- Confirm invalid platform or test-type inputs retain their existing dedicated exit codes.

## Draft

Title:

```text
Fixed: Propagate test failures from test.sh
```

Body:

````markdown
#### Database Migration

NO

#### Description

`test.sh` currently treats every `dotnet test` result as success because all process exit codes satisfy `-ge 0`.
Return the captured status directly so failed tests propagate to callers and successful runs still return zero.

Verification:

- Stubbed `dotnet` to return `7`; `test.sh Linux Unit Test` returned `7`.
- Stubbed `dotnet` to return `0`; `test.sh Linux Unit Test` returned `0`.

#### Screenshot (if UI related)

Not applicable.

#### Todos

- [x] Tests
- [x] Translation Keys (not applicable)
- [x] Wiki Updates (not applicable)

#### Issues Fixed or Closed by this PR

None. No matching issue or pull request was found.

### Disclosure

Investigated thoroughly with OpenAI GPT-5.6 (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
````
