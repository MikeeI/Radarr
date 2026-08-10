# ISSUE-003 — downloadstation: torrent and usenet clients duplicate validation flow

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — validation and orchestration duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The two Synology DownloadStation clients copy output-path, connection, API-version, ID, and directory helpers.
The clients inherit different protocol bases, so only cohesive shared operations should be extracted.

## Reach and impact

Reach [S]: Synology authentication, API-version support, shared-folder resolution, and download-ID format apply to both protocols.
Impact [S]: Diagnostics already identify the wrong protocol in one path.
Impact [N]: No divergent task lifecycle, removal behavior, or download result has been reproduced.

## Evidence

- [S] `src/NzbDrone.Core/Download/Clients/DownloadStation/TorrentDownloadStation.cs:115-466` contains six clone regions.
- [S] `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:137-446` contains matching regions.
- [S] Clone blocks range from 18 to 49 lines and cover validation, status, IDs, and directory resolution.
- [S] `TorrentDownloadStation.TestOutputPath` spans `src/NzbDrone.Core/Download/Clients/DownloadStation/TorrentDownloadStation.cs:309-357`.
- [S] `UsenetDownloadStation.TestOutputPath` spans `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:210-259`.
- [S] Both clients duplicate `TestConnection` and `ValidateVersion`.
- [S] `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:291` logs `Error testing Torrent Download Station`.
- [S] No shared DownloadStation base or support owner exists in this directory.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Extract shared validation into a narrowly named collaborator.
Extract pure download-ID and directory helpers separately when doing so removes repeated policy.

## Bounds

- Do not create a support object that owns validation, status mapping, task lifecycle, transport, and presentation together.
- Torrent seeding behavior and Usenet completion behavior must remain explicit in their clients.

## Verification

- Run existing DownloadStation settings and connection validation coverage for both clients.
- Exercise missing destination, missing folder, authentication failure, connection failure, and API-version mismatch.
- Confirm task addition, completion, and removal remain protocol-specific.

## Missing

- Search Radarr and Sonarr history for earlier attempts to share DownloadStation behavior.
- Reproduce the incorrect diagnostic through the current client test endpoint.
- Identify the smallest existing test fixture that covers both validation paths.

## Resume

Index: Research DownloadStation history
Next: Search Radarr and Sonarr history for earlier attempts to share DownloadStation behavior.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Synology authentication, API-version support, shared-folder resolution, and download-ID format apply to both protocols.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Extract shared validation into a narrowly named collaborator.
Cost: Do not create a support object that owns validation, status mapping, task lifecycle, transport, and presentation together.
