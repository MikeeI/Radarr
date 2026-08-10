# ISSUE-011 — TMDb import lists: discover parser and paging logic are copied

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — parser and orchestration duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: TMDb company and keyword import lists duplicate release-date filtering and discover paging.
Parser and request responsibilities should remain separate even if each receives one shared owner.

## Reach and impact

Reach [S]: TMDb discover response parsing, missing-date policy, endpoint paging, and request construction change together.
Impact [S]: A one-sided TMDb API adjustment can make company and keyword lists return different results.
Impact [N]: No current paging failure or filtering mismatch has been reproduced.

## Evidence

- [S] `src/NzbDrone.Core/ImportLists/TMDb/Company/TMDbCompanyParser.cs:8-41` contains one parser.
- [S] `src/NzbDrone.Core/ImportLists/TMDb/Keyword/TMDbKeywordParser.cs:8-41` contains an identical 34-line parser.
- [S] `src/NzbDrone.Core/ImportLists/TMDb/Company/TMDbCompanyRequestGenerator.cs:8-52` contains one discover request loop.
- [S] `src/NzbDrone.Core/ImportLists/TMDb/Keyword/TMDbKeywordRequestGenerator.cs:8-52` contains the matching request loop.
- [S] Generator differences are settings type, log text, query key, and query value.
- [S] Both fetch `TotalPages` and emit the same numbered page sequence.
- [S] The existing base `TMDbParser` has different missing-release-date behavior.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Use one shared `TMDbDiscoverParser` for the identical response policy.
Use a separate request generator owner parameterized only by filter key, value, and log context.

## Bounds

- Do not combine parsing and transport into one adapter.
- Do not force TMDb v4 list behavior through the v3 discover abstraction.

## Verification

- Compare company and keyword paging for zero, one, and multiple pages.
- Verify missing release dates are filtered identically.
- Verify query keys remain `with_companies` and `with_keywords`.

## Missing

- Search upstream issues and pull requests for TMDb paging and import-list consolidation.
- Reproduce both list types against the current TMDb boundary or focused HTTP fixtures.

## Resume

Index: Research TMDb consolidation
Next: Search upstream issues and pull requests for TMDb paging and import-list consolidation.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: TMDb discover response parsing, missing-date policy, endpoint paging, and request construction change together.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Use one shared `TMDbDiscoverParser` for the identical response policy.
Cost: Do not combine parsing and transport into one adapter.
