# ISSUE-009 — API: movie translation fallback has multiple owners

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — logic and mapping duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Movie, bulk editor, and collection controllers repeat original-language and English-fallback selection.
The collection controller contains both list- and dictionary-based copies of the same policy.

## Reach and impact

Reach [S]: The API's translation and fallback policy applies consistently to movie, collection, and bulk responses.
Impact [S]: A one-sided policy change can make API endpoints return different titles for the same metadata and language.
Impact [N]: No current endpoint mismatch has been reproduced.

## Evidence

- [S] `src/Radarr.Api.V3/Collections/CollectionController.cs:239-284` contains two fallback implementations.
- [S] `src/Radarr.Api.V3/Movies/MovieController.cs:213-234` contains a dictionary implementation.
- [S] `src/Radarr.Api.V3/Movies/MovieEditorController.cs:146-167` contains the matching implementation.
- [S] Each path builds original-title metadata for `Language.Original`.
- [S] Each missing dictionary entry falls back to title plus `Language.English`.
- [S] Commit `69a9c7228` changed all three controllers for duplicated translation handling.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Move translation selection into the movie resource mapping boundary.
Controllers should provide metadata, target language, and available translations without interpreting fallback policy.

## Bounds

- List lookup and dictionary lookup may remain separate mechanics while sharing fallback ownership.
- Preserve original overview behavior and English fallback shape exactly.

## Verification

- Compare movie, bulk editor, and collection responses for original language.
- Compare all paths when the configured translation is missing.
- Verify duplicate translation records retain current handling.

## Missing

- Search upstream issues and pull requests around commit `69a9c7228` and translation mapping.
- Identify existing API fixtures that cover the three response paths.

## Resume

Index: Research translation mapping history
Next: Search upstream issues and pull requests around commit `69a9c7228` and translation mapping.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: The API's translation and fallback policy applies consistently to movie, collection, and bulk responses.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Move translation selection into the movie resource mapping boundary.
Cost: List lookup and dictionary lookup may remain separate mechanics while sharing fallback ownership.
