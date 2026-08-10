# ISSUE-002 — indexers: Newznab and Torznab duplicate capability policy

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — logic and validation duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Newznab and Torznab implement the same category flattening, capability validation, page-size selection, and common settings rules.
Torznab adds protocol-specific behavior, so a shared policy is safer than a deeper shared indexer hierarchy.

## Reach and impact

Reach [S]: New search parameters, category semantics, and capability response changes apply to both Nab protocol variants.
Impact [S]: The duplicated policy requires paired edits and has already allowed an inconsistent preset protocol value.
Impact [N]: The saved provider is normalized later, so no persistent protocol corruption is established.

## Evidence

- [S] `src/NzbDrone.Core/Indexers/Newznab/Newznab.cs:104-158` duplicates `TestCapabilities`.
- [S] `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:97-151` contains the matching 55-line implementation.
- [S] `src/NzbDrone.Core/Indexers/Newznab/Newznab.cs:186-198` duplicates capability-based page sizing.
- [S] `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:193-205` contains the matching page-size rule.
- [S] `src/NzbDrone.Core/Indexers/Newznab/NewznabSettings.cs:34-48` owns common validation rules.
- [S] `src/NzbDrone.Core/Indexers/Torznab/TorznabSettings.cs:26-40` copies those rules before adding seed criteria.
- [S] `TorznabSettings` derives from `NewznabSettings` at `src/NzbDrone.Core/Indexers/Torznab/TorznabSettings.cs:46`.
- [S] `Torznab.GetDefinition` hardcodes `DownloadProtocol.Usenet` at `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:64`.
- [S] `Torznab.Protocol` correctly returns `DownloadProtocol.Torrent` at `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:23`.
- [S] Presets are mapped at `src/Radarr.Api.V3/ProviderControllerBase.cs:207-211` before normal provider characteristics are reapplied.
- [S] Persisted provider instances are later normalized by `src/NzbDrone.Core/Indexers/IndexerFactory.cs:43-49`.
- [S] Git history contains synchronized Newznab/Torznab capability and page-size changes.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Extract a focused capability and category policy used by both indexers.
Keep parser choice, protocol, presets, Jackett checks, and torrent-specific validation in concrete implementations.

## Bounds

- Do not introduce a generic base class that forces Torznab behavior through Newznab abstractions.
- Do not unify provider definitions whose external protocol semantics differ.

## Verification

- Run existing Newznab and Torznab capability checks.
- Verify category warnings, supported search parameters, and page-size fallback for both providers.
- Verify Torznab preset resources and saved providers both report `Torrent`.

## Missing

- Search existing Radarr issues and pull requests for Nab capability consolidation.
- Determine whether the preset protocol mismatch is visible in the current frontend.
- Inspect Sonarr's current ownership only as comparative evidence.

## Resume

Index: Search Nab capability work
Next: Search existing Radarr issues and pull requests for Nab capability consolidation.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: New search parameters, category semantics, and capability response changes apply to both Nab protocol variants.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Extract a focused capability and category policy used by both indexers.
Cost: Do not introduce a generic base class that forces Torznab behavior through Newznab abstractions.
