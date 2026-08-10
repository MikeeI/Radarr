# ISSUE-023 — queue API: bulk removal rebuilds pending lookup for every ID

State: Published
Mode: Pull request
Target: New pull request
Location: https://github.com/Radarr/Radarr/pull/11605
Priority: Medium
Confidence: High
Type: Performance — request orchestration
Created: 2026-08-09
Updated: 2026-08-11
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `QueueController.RemoveMany` called `FindPendingQueueItem` separately for every requested queue ID.
Each lookup rebuilt and hydrated the complete pending queue before the controller performed any removal.

## Reach and impact

Reach [S]: Every selected ID in one bulk request must be classified against the same pre-removal queue state.
That classification has one request-level reason to build and retain a pending lookup.
Impact [S]: The initial pending classification changes from B complete queue builds to one build plus B dictionary lookups.
Impact [S]: `RemovePendingQueueItems` can still rebuild pending data for each actual pending removal.
Impact [O]: The isolated classification benchmark measured a 99.16% median elapsed-time reduction.
Impact [N]: It excludes pending-queue hydration and removal, so no request or production latency reduction has been measured.

## Evidence

- [S] `src/Radarr.Api.V3/Queue/QueueController.cs:96-124` resolved all selected IDs before removing any item.
- [S] `src/NzbDrone.Core/Download/Pending/PendingReleaseService.cs:178-217` rebuilt the pending queue per lookup.
- [S] Pull request commit `ee1cfd5c1` indexes one `GetPendingQueue()` snapshot by queue ID.
- [O] `Radarr.Api.V3` built successfully with the change.
- [O] `PendingReleaseServiceFixture` passed two tests and `QueueFixture` passed two integration tests.
- [O] `git diff --check` passed for the changed file.
- [O] A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples with 1,000 synthetic pending items.
- [O] For 250 selected IDs, median elapsed time fell from 8.2230 ms to 0.0691 ms (99.16%).
- [O] Median current-thread managed allocations fell from 48,048,136 to 225,208 bytes (99.53%); checksum `62750` matched.
- [O] Baseline and candidate elapsed-time coefficients of variation were 6.00% and 4.79%.
- [O] https://github.com/Radarr/Radarr/pull/11605 — OPEN; review decision REVIEW_REQUIRED; merge state BLOCKED; checked=2026-08-11.
- [O] Maintainer review asked for before/after memory usage with many pending results:
  https://github.com/Radarr/Radarr/pull/11605#discussion_r3752043302; checked=2026-08-11.

## Prior art

Coverage: Complete pull request thread and merge metadata checked=2026-08-11.
Gaps:
- The maintainer requested memory measurements for a large pending queue; no reply or terminal disposition is present.

Target fit: https://github.com/Radarr/Radarr/pull/11605 — canonical published contribution with an unanswered review question.

## Direction

Build one request-scoped pending queue snapshot and index it by queue ID before classifying selected IDs.
The published pull request implements only this safe controller boundary.

## Bounds

- Keep pending and tracked removal order, blocklist behavior, and unknown-ID handling unchanged.
- Do not apply the snapshot model to bulk grabs, where each download may change state before the next ID.

## Verification

- Build `Radarr.Api.V3`.
- Run `PendingReleaseServiceFixture` and `QueueFixture`.
- Exercise mixed pending, tracked, duplicate, and unknown IDs while comparing removals and blocklist effects.
- The controlled microbenchmark passed the checksum guardrail and the predefined 20% meaningful-improvement threshold.
- Benchmark real requests with increasing selected-ID and pending-queue counts before claiming production latency improvement.

## Missing

- The exact benchmark reply awaits publication approval; review decision and terminal disposition remain pending.

## Resume

Index: Approve queue memory reply
Next: Show the exact target and benchmark reply draft for publication approval.
Done when: The user approves the exact current draft and target or declines publication.

## Performance evidence

Workload: A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples with 1,000 synthetic pending items.
Baseline [O]: 8.2230 ms
Candidate [O]: 0.0691 ms (99.16%)
Guard [O]: Median current-thread managed allocations fell from 48,048,136 to 225,208 bytes (99.53%); checksum `62750` matched.
Boundary [N]: It excludes pending-queue hydration and removal, so no request or production latency reduction has been measured.

## Implementation

Branch: perf-bulk-queue-lookup
Base: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`
Scope: Build one request-scoped pending queue snapshot and index it by queue ID before classifying selected IDs.
Commit: ee1cfd5c1
Push: origin/perf-bulk-queue-lookup
Checks:

- Build `Radarr.Api.V3`.
- Run `PendingReleaseServiceFixture` and `QueueFixture`.
- Exercise mixed pending, tracked, duplicate, and unknown IDs while comparing removals and blocklist effects.
- The controlled microbenchmark passed the checksum guardrail and the predefined 20% meaningful-improvement threshold.
- Benchmark real requests with increasing selected-ID and pending-queue counts before claiming production latency improvement.

## Draft

Title:

```text
Avoid rebuilding the pending queue for each bulk removal
```

Body:

````markdown
#### Database Migration
NO

#### Description
Bulk queue removal called `FindPendingQueueItem` for every selected ID. That method rebuilds and hydrates the complete pending queue each time. This change builds one request-scoped snapshot, indexes it by queue ID, and preserves the existing resolve-before-remove ordering.

#### Screenshot (if UI related)
Not applicable.

#### Todos
- [x] Tests
- [x] Translation Keys (not applicable)
- [x] Wiki Updates (not applicable)

Focused verification passed:

```text
dotnet build src/Radarr.Api.V3/Radarr.Api.V3.csproj -p:RunAnalyzers=false
Build succeeded.

dotnet test src/NzbDrone.Core.Test/Radarr.Core.Test.csproj --filter FullyQualifiedName~PendingReleaseServiceFixture -p:RunAnalyzers=false
Passed: 2, Failed: 0, Skipped: 0

dotnet test src/NzbDrone.Integration.Test/Radarr.Integration.Test.csproj -c Debug --filter FullyQualifiedName~QueueFixture --no-restore -p:RunAnalyzers=false
Passed: 2, Failed: 0, Skipped: 0
```

The integration target was built in Debug together with `Radarr.Mono` before running the fixture. The changed file has no `git diff --check` findings.

#### Controlled Benchmark

A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples on the isolated pending-item classification step.

- Workload: 1,000 synthetic pending items and 250 selected IDs.
- Median elapsed time: 8.2230 ms before and 0.0691 ms after, a 99.16% reduction.
- Median current-thread managed allocations: 48,048,136 bytes before and 225,208 bytes after, a 99.53% reduction.
- Correctness guardrail: both implementations produced checksum `62750`.
- Baseline/candidate elapsed-time coefficients of variation: 6.00% and 4.79%.

The benchmark passed the predefined 20% meaningful-improvement threshold. It excludes real `PendingReleaseService` hydration and removal, including the remaining per-pending-item rebuild in `RemovePendingQueueItems`, so it does not establish request or production latency.

#### Issues Fixed or Closed by this PR
None.

### Disclosure

Investigated thoroughly with GPT-5.6 Codex (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
````

Review reply target:

```text
https://github.com/Radarr/Radarr/pull/11605#discussion_r3752043302
```

Review reply body:

````markdown
I measured managed allocation traffic on .NET 8.0.29 Release with 1,000 synthetic pending items and 250 selected IDs, using three warmups and 15 interleaved samples.

Median current-thread allocations fell from 48,048,136 bytes before to 225,208 bytes after (-99.53%). Both implementations produced the same checksum (`62750`).

This benchmark isolates pending-item classification. It does not include real `PendingReleaseService` hydration, the subsequent calls to `RemovePendingQueueItems`, or peak process working set. In this workload, the change builds the pending queue once and creates one request-scoped dictionary instead of rebuilding the queue for each selected ID.

### Disclosure

Investigated thoroughly with GPT-5.6 Codex (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
````
