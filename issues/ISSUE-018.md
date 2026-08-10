# ISSUE-018 — plex: path refresh stops after the first matching library

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: Correctness — notification loop orchestration
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `PlexServerService` returns after refreshing the first library section whose location matches the imported movie path.
Additional Plex libraries mapped to the same Radarr path are therefore not refreshed.

## Reach and impact

Reach [S]: Path matching and section refreshes are one notification workflow for a single imported or deleted movie path.
Impact [S]: The early return deterministically prevents later matching sections from receiving an update.
Impact [S]: Issue #11581 reports stale Plex content in the second library after imports and deletions.

## Evidence

- [S] `src/NzbDrone.Core/Notifications/Plex/Server/PlexServerService.cs:98-149` scans sections and locations.
- [S] `src/NzbDrone.Core/Notifications/Plex/Server/PlexServerService.cs:123` returns after the first matching update.
- [S] The existing fallback refreshes every section only when no location matches.
- [S] [Radarr issue #11581](https://github.com/Radarr/Radarr/issues/11581) reproduces two libraries with one shared path.
- [S] The issue reports that import and delete events refresh only the first matching library.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Compute the mapped path once and retain every matching `(section, location)` pair.
Update each distinct matching section sequentially and use the existing all-sections fallback only when no pair matches.

## Bounds

- Retain the matching location because `UpdateSectionPath` uses its path to construct the refresh request.
- Preserve synchronous fail-fast behavior and do not introduce parallel or best-effort request semantics.
- Do not run the no-match fallback after one or more targeted updates.

## Verification

- Provide two matching sections and one nonmatching section and expect exactly two targeted proxy updates.
- Confirm each update uses the location associated with its section.
- Provide no matching location and confirm the existing all-sections fallback remains unchanged.

## Missing

- Confirm the exact control flow and line ranges on current `upstream/develop`.
- Reproduce the two-library scenario through the focused service boundary.
- Search open and merged pull requests for an active multi-library refresh fix.

## Resume

Index: Verify multi-library Plex refresh
Next: Confirm the exact control flow and line ranges on current `upstream/develop`.
Done when: The record contains current evidence resolving this action.
