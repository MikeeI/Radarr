# ISSUE-024 — movie editor: bulk notifications repeat resource data queries

State: Published
Mode: Pull request
Target: New pull request
Location: https://github.com/Radarr/Radarr/pull/11606
Priority: High
Confidence: High
Type: Performance — resource mapping orchestration
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `MoviesBulkEditedEvent` mapped each movie through the single-item resource path.
That path issued one translation query and two statistics queries for every edited movie.

## Reach and impact

Reach [S]: Every resource emitted for one bulk-edit event follows the same translation, statistics, cover, and root-folder mapping contract.
The event collection provides one bounded set of IDs for loading that shared data.
Impact [S]: The source path changes from N translation plus 2N statistics queries to one translation plus two statistics queries.
Impact [S]: Root-folder records are also loaded once per event.
Impact [O]: The controlled in-memory query benchmark measured only a 5.25% median elapsed-time reduction, below the acceptance threshold.
Impact [N]: It excludes row materialization, controller mapping, SignalR, disk I/O, and connection contention.
Impact [N]: No production SQL trace or production latency reduction has been measured.

## Evidence

- [S] `src/Radarr.Api.V3/Movies/MovieController.cs:341-346` called `MapToResource` once per event movie.
- [S] `MovieController.cs:177-196` loaded translations, statistics, covers, and root-folder data per movie.
- [S] `MovieStatisticsRepository.cs:34-37` issued two result queries for a single movie.
- [S] `MovieTranslationService.cs:29-32` delegated each metadata translation lookup to its repository.
- [S] Pull request commit `384a90759` adds ID-scoped batch methods and one batch resource mapper.
- [O] `Radarr.Api.V3` built successfully, `MovieStatisticsFixture` passed three tests, and `MovieEditorFixture` passed.
- [O] A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples against warm in-memory SQLite.
- [O] With 10,000 indexed rows and 250 edited IDs, the baseline ran 750 scalar queries and the candidate ran three `IN` queries.
- [O] Median elapsed time fell from 7.2449 ms to 6.8647 ms (5.25%), below the predefined 20% meaningful-improvement threshold.
- [O] Median current-thread managed allocations fell from 948,200 to 190,176 bytes (79.94%); checksum `1179520500` matched.
- [O] Baseline and candidate elapsed-time coefficients of variation were 5.72% and 7.08%.
- [O] https://github.com/Radarr/Radarr/pull/11606 — OPEN; review decision REVIEW_REQUIRED; merge state BLOCKED; checked=2026-08-10.

## Prior art

Coverage: Complete pull request thread and merge metadata checked=2026-08-10.
Gaps:
- Review decision remains REVIEW_REQUIRED; no terminal disposition is present.

Target fit: https://github.com/Radarr/Radarr/pull/11606 — canonical published contribution; OPEN, REVIEW_REQUIRED, and BLOCKED.

## Direction

Load translations and statistics only for the event IDs, load root folders once, and map resources in event order.
The published pull request keeps individual SignalR broadcasts and the single-item mapper unchanged.

## Bounds

- Preserve resource fields, cover URL conversion, missing-statistics defaults, and broadcast order.
- Return without querying when the event collection is empty.
- Rebase the statistics repository overlap if pull request #11604 merges first.

## Verification

- Build `Radarr.Api.V3`.
- Run `MovieStatisticsFixture` and the `MovieEditorFixture` integration test.
- Compare emitted resources and SignalR broadcast order for one and multiple edited movies.
- The controlled query benchmark passed the checksum guardrail but not the predefined 20% meaningful-improvement threshold.
- Count production SQL queries and benchmark the end-to-end bulk-edit path before claiming user-visible latency improvement.

## Missing

- Review decision and terminal disposition remain pending.

## Resume

Index: Recheck maintainer disposition
Next: Recheck the pull request after a maintainer review, state change, or requested revision.
Done when: The record captures the resulting review, merge, closure, or required revision.

## Performance evidence

Workload: With 10,000 indexed rows and 250 edited IDs, the baseline ran 750 scalar queries and the candidate ran three `IN` queries.
Baseline [O]: 7.2449 ms
Candidate [O]: 6.8647 ms (5.25%)
Guard [O]: Median current-thread managed allocations fell from 948,200 to 190,176 bytes (79.94%); checksum `1179520500` matched.
Boundary [N]: It excludes row materialization, controller mapping, SignalR, disk I/O, and connection contention.

## Implementation

Branch: perf-bulk-movie-resource-mapping
Base: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`
Scope: Load translations and statistics only for the event IDs, load root folders once, and map resources in event order.
Commit: 384a90759
Push: origin/perf-bulk-movie-resource-mapping
Checks:

- Build `Radarr.Api.V3`.
- Run `MovieStatisticsFixture` and the `MovieEditorFixture` integration test.
- Compare emitted resources and SignalR broadcast order for one and multiple edited movies.
- The controlled query benchmark passed the checksum guardrail but not the predefined 20% meaningful-improvement threshold.
- Count production SQL queries and benchmark the end-to-end bulk-edit path before claiming user-visible latency improvement.

## Draft

Title:

```text
Batch movie resource data for bulk edit notifications
```

Body:

````markdown
#### Database Migration
NO

#### Description
`MoviesBulkEditedEvent` mapped each movie through the single-item resource path. That issued one translation query and two statistics queries per movie, and repeatedly resolved root folders.

This change adds ID-scoped statistics and translation queries, loads root folders once, and maps the same resources in the original broadcast order. The bulk path now uses one translation query and two statistics queries per event instead of 3N queries.

This complements #11604, which optimizes the in-memory statistics result linking used by both the existing and new repository paths. The changes are independent, but this branch will be rebased if #11604 lands first.

#### Screenshot (if UI related)
Not applicable; the emitted resources and UI behavior are unchanged.

#### Todos
- [x] Tests
- [x] Translation Keys (not applicable)
- [x] Wiki Updates (not applicable)

Focused verification passed:

```text
dotnet build src/Radarr.Api.V3/Radarr.Api.V3.csproj -p:RunAnalyzers=false
Build succeeded.

dotnet test src/NzbDrone.Core.Test/Radarr.Core.Test.csproj --filter FullyQualifiedName~MovieStatisticsFixture -p:RunAnalyzers=false
Passed: 3, Failed: 0, Skipped: 0

dotnet test src/NzbDrone.Integration.Test/Radarr.Integration.Test.csproj -c Debug --filter FullyQualifiedName~MovieEditorFixture --no-restore -p:RunAnalyzers=false
Passed: 1, Failed: 0, Skipped: 0
```

The integration target was built in Debug together with `Radarr.Mono` before running the fixture. The changed files have no `git diff --check` findings.

#### Controlled Benchmark

A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples to model the pre/post query orchestration against warm in-memory SQLite.

- Workload: 10,000 indexed rows and 250 edited IDs.
- Query shape: 750 scalar queries before and three parameterized `IN` queries after.
- Median elapsed time: 7.2449 ms before and 6.8647 ms after, a 5.25% reduction.
- Median current-thread managed allocations: 948,200 bytes before and 190,176 bytes after, a 79.94% reduction.
- Correctness guardrail: both implementations produced checksum `1179520500`.
- Baseline/candidate elapsed-time coefficients of variation: 5.72% and 7.08%.

The elapsed-time result did not reach the predefined 20% meaningful-improvement threshold. The benchmark excludes row materialization, controller/resource mapping, SignalR, root-folder resolution, disk I/O, and connection contention; it does not establish production latency improvement.

#### Issues Fixed or Closed by this PR
None.

### Disclosure

Investigated thoroughly with GPT-5.6 Codex (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
````
