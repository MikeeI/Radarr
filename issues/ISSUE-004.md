# ISSUE-004 — movie import: quality augmenters duplicate confidence mapping

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: High
Confidence: High
Type: DRY — mapping duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Four quality augmenters map the same detection sources to the same four confidence values.
Three of them duplicate the complete `AugmentQualityResult` construction algorithm.

## Reach and impact

Reach [S]: Any change to confidence semantics or `QualityModel` interpretation applies to every quality source.
Impact [S]: A one-sided edit can alter import or upgrade decisions by source.
Impact [N]: No current quality result mismatch has been reproduced.

## Evidence

- [S] `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromDownloadClientItem.cs:12-44` contains one full mapping copy.
- [S] `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromFileName.cs:12-44` contains a second full copy.
- [S] `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromFolder.cs:12-44` contains a third full copy.
- [S] `src/NzbDrone.Core/MediaFiles/MovieImport/Aggregation/Aggregators/Augmenters/Quality/AugmentQualityFromReleaseName.cs:21-53` repeats the same confidence decisions.
- [S] AST matching found four identical `SourceDetectionSource` mappings.
- [S] Source, resolution, modifier, and revision each repeat the same `Name` to `Tag` decision.
- [S] Commit `bb5f5eeee` changed three augmenter copies in one quality fix.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Make `AugmentQualityResult` or a focused factory own construction from `QualityModel`.
Each augmenter should only select or obtain its quality source.

## Bounds

- Source selection order and history lookup must remain in their respective augmenters.
- The shared mapper must not decide which quality source wins.

## Verification

- Run the existing `AggregateQualityFixture` coverage.
- Cover source, resolution, modifier, revision, and v0-to-v1 upgrade behavior.
- Search for remaining detection-source-to-confidence mappings after consolidation.

## Missing

- Search current upstream issues and pull requests for quality aggregation ownership work.
- Verify the exact current upstream line ranges and fixture names.

## Resume

Index: Search quality aggregation work
Next: Search current upstream issues and pull requests for quality aggregation ownership work.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Any change to confidence semantics or `QualityModel` interpretation applies to every quality source.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Make `AugmentQualityResult` or a focused factory own construction from `QualityModel`.
Cost: Source selection order and history lookup must remain in their respective augmenters.
