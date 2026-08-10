# ISSUE-017 — freebox: an empty torrent queue can reach LINQ as null

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: Correctness — external response normalization
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The Freebox torrent-list endpoint can return success without a `result` property for an empty queue.
`GetTorrents()` forwards the resulting null value to a caller that immediately applies LINQ.

## Reach and impact

Reach [S]: The Freebox adapter owns translation from the external torrent-list response into Radarr's internal queue contract.
Impact [S]: The source path deterministically permits a null LINQ source when Freebox omits `result`.
Impact [S]: Issue #11388 reports repeated health errors while the queue is validly empty.

## Evidence

- [S] `src/NzbDrone.Core/Download/Clients/FreeboxDownload/FreeboxDownloadProxy.cs:109-114` returns `.Result` directly.
- [S] `src/NzbDrone.Core/Download/Clients/FreeboxDownload/Responses/FreeboxResponse.cs:10-17` can omit the generic result.
- [O] `src/NzbDrone.Core/Download/Clients/FreeboxDownload/TorrentFreeboxDownload.cs:39-46` calls `.Where` on the returned value.
- [S] [Radarr issue #11388](https://github.com/Radarr/Radarr/issues/11388) reports `success: true` without `result`.
- [S] The same issue reports `ArgumentNullException` from `Enumerable.Where` during each empty-queue poll.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Normalize a missing result to an empty list only in `GetTorrents()`.
Keep the generic `FreeboxResponse<T>` contract unchanged for endpoints where a missing result may mean something else.

## Bounds

- The endpoint-local fallback treats `success: true` without `result` as an empty queue.
- Do not add a global DTO default that could hide malformed responses from unrelated Freebox endpoints.
- Preserve existing handling for unsuccessful responses.

## Verification

- Replay the reported `{"success":true}` torrent-list response and expect an empty non-null queue.
- Confirm the immediate `.Where` consumer completes without an exception.
- Replay a populated response and confirm every torrent remains present.

## Missing

- Confirm the response path on current `upstream/develop`.
- Search open and merged pull requests for an active Freebox empty-queue fix.
- Reproduce the response through a focused existing HTTP fixture or captured provider response.

## Resume

Index: Replay empty Freebox queue
Next: Confirm the response path on current `upstream/develop`.
Done when: The record contains current evidence resolving this action.
