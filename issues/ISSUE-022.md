# ISSUE-022 — movie statistics: result linking repeatedly scans every file row

State: Published
Mode: Pull request
Target: New pull request
Location: https://github.com/Radarr/Radarr/pull/11604
Priority: High
Confidence: High
Type: Performance — result-linking algorithm
Created: 2026-08-09
Updated: 2026-08-11
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `MovieStatisticsRepository.MapResults` searched the complete file-statistics list separately for every movie.
The grouped result sets already share `MovieId`, so one request-local index can own the join.

## Reach and impact

Reach [S]: The movie and file-statistics queries are two halves of one statistics result joined by `MovieId`.
Every full-library and ID-scoped statistics caller depends on the same linking rule.
Impact [S]: The source-proven linking cost changes from O(N × F) scans to O(N + F) indexing and lookups.
Impact [O]: The controlled synthetic workload measured a 99.79% median elapsed-time reduction for the isolated linking algorithm.
Impact [N]: No API endpoint benchmark or production latency reduction has been measured.

## Evidence

- [S] `src/NzbDrone.Core/MovieStats/MovieStatisticsRepository.cs:40-48` used `SingleOrDefault` inside the movie loop.
- [S] `MovieFilesBuilder` groups the file result by `MovieId` at repository lines 70-85.
- [S] Pull request commit `30131bc9f` builds one dictionary and uses `TryGetValue` for each movie.
- [O] `MovieStatisticsFixture` passed all three focused cases after the change.
- [O] `git diff --check` passed for the changed file.
- [O] A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples on the exact pre/post loop bodies.
- [O] With 5,000 movies and 4,000 shuffled file rows, median elapsed time fell from 96.0968 ms to 0.1996 ms (99.79%).
- [O] Median current-thread managed allocations fell from 640,080 to 113,584 bytes (82.25%); checksum `148567209` matched.
- [O] Baseline and candidate elapsed-time coefficients of variation were 2.11% and 20.84%; the candidate ran below one millisecond.
- [O] https://github.com/Radarr/Radarr/pull/11604 — OPEN; review decision REVIEW_REQUIRED; merge state BLOCKED; checked=2026-08-11.
- [O] Maintainer review asked for before/after memory usage:
  https://github.com/Radarr/Radarr/pull/11604#discussion_r3752035456; checked=2026-08-11.
- [O] The approved benchmark reply was published verbatim:
  https://github.com/Radarr/Radarr/pull/11604#discussion_r3754159049; checked=2026-08-11.

## Prior art

Coverage: Complete pull request thread and merge metadata checked=2026-08-11.
Gaps:
- The benchmark reply is published; review decision and terminal disposition remain pending.

Target fit: https://github.com/Radarr/Radarr/pull/11604 — canonical published contribution awaiting maintainer disposition.

## Direction

Index `filesResult` once by `MovieId` and link each movie with `TryGetValue`.
The published pull request implements this local algorithm change without adding an abstraction.

## Bounds

- Preserve zero size and missing release-group behavior when a movie has no file row.
- Keep duplicate-key failure visible because the SQL grouping is expected to return one row per movie.

## Verification

- Run `MovieStatisticsFixture` for movies with and without files.
- Compare every returned `MovieStatistics` field before and after the algorithm change.
- The controlled microbenchmark passed the checksum guardrail and the predefined 20% meaningful-improvement threshold.
- Benchmark a representative `/api/v3/movie` response before claiming production latency improvement.

## Missing

- Review decision and terminal disposition remain pending.

## Resume

Index: Recheck maintainer disposition
Next: Recheck the pull request after a maintainer review, state change, or requested revision.
Done when: The record captures the resulting review, merge, closure, or required revision.

## Performance evidence

Workload: With 5,000 movies and 4,000 shuffled file rows, median elapsed time fell from 96.0968 ms to 0.1996 ms (99.79%).
Baseline [O]: 96.0968 ms
Candidate [O]: 0.1996 ms (99.79%)
Guard [O]: Median current-thread managed allocations fell from 640,080 to 113,584 bytes (82.25%); checksum `148567209` matched.
Boundary [N]: No API endpoint benchmark or production latency reduction has been measured.

## Implementation

Branch: perf-movie-statistics-lookup
Base: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`
Scope: Index `filesResult` once by `MovieId` and link each movie with `TryGetValue`.
Commit: 30131bc9f
Push: origin/perf-movie-statistics-lookup
Checks:

- Run `MovieStatisticsFixture` for movies with and without files.
- Compare every returned `MovieStatistics` field before and after the algorithm change.
- The controlled microbenchmark passed the checksum guardrail and the predefined 20% meaningful-improvement threshold.
- Benchmark a representative `/api/v3/movie` response before claiming production latency improvement.

## Draft

Title:

```text
Improve movie statistics result linking performance
```

Body:

````markdown
#### Database Migration
NO

#### Description
`MovieStatisticsRepository.MapResults` scanned the complete file-statistics list for every movie. Indexing those rows once by `MovieId` changes result linking from O(N × F) to O(N + F) while preserving the returned statistics.

#### Screenshot (if UI related)
Not applicable.

#### Todos
- [x] Tests
- [x] Translation Keys (not applicable)
- [x] Wiki Updates (not applicable)

Focused verification passed:

```text
dotnet test src/NzbDrone.Core.Test/Radarr.Core.Test.csproj --filter FullyQualifiedName~MovieStatisticsFixture --no-restore -p:RunAnalyzers=false
Passed: 3, Failed: 0, Skipped: 0
```

The same command without `RunAnalyzers=false` is blocked before test execution by existing SA1200 findings across `NzbDrone.Common`; the changed file has no `git diff --check` findings.

#### Controlled Benchmark

A .NET 8.0.29 Release microbenchmark used three warmups and 15 interleaved samples on the exact pre/post `MapResults` loop bodies.

- Workload: 5,000 movies and 4,000 deterministically shuffled file rows.
- Median elapsed time: 96.0968 ms before and 0.1996 ms after, a 99.79% reduction.
- Median current-thread managed allocations: 640,080 bytes before and 113,584 bytes after, an 82.25% reduction.
- Correctness guardrail: both implementations produced checksum `148567209`.
- Baseline/candidate elapsed-time coefficients of variation: 2.11% and 20.84%; the candidate ran below one millisecond.

The benchmark passed the predefined 20% meaningful-improvement threshold. It isolates result linking over synthetic lists and does not measure `/api/v3/movie` or production latency.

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
https://github.com/Radarr/Radarr/pull/11604#discussion_r3752035456
```

Published reply: https://github.com/Radarr/Radarr/pull/11604#discussion_r3754159049

Published reply body:

````markdown
I measured managed allocation traffic on .NET 8.0.29 Release with 5,000 movie rows and 4,000 deterministically shuffled file-statistics rows, using three warmups and 15 interleaved samples.

Median current-thread allocations fell from 640,080 bytes before to 113,584 bytes after (-82.25%, 5.64x less). Both implementations produced the same checksum (`148567209`).

This is the isolated `MapResults` loop, so it measures allocation traffic rather than peak process working set or end-to-end `/api/v3/movie` memory. The added dictionary is request-local and becomes eligible for collection when `MapResults` returns.

### Disclosure

Investigated thoroughly with GPT-5.6 Codex (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
````
