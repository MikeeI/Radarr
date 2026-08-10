# ISSUE-010 — API: discover resource overloads duplicate movie metadata mapping

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — mapping duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The `Movie` and `ImportListMovie` overloads map nearly 30 identical fields into `ImportListMoviesResource`.
Only source identity and the import-list membership field require separate handling.

## Reach and impact

Reach [S]: Any new Discover resource field backed by shared `MovieMetadata` applies to both source model paths.
Impact [S]: A one-sided mapping edit can return incomplete Discover resources depending on source type.
Impact [N]: No current field mismatch beyond intentional `Lists` handling is established.

## Evidence

- [S] `src/Radarr.Api.V3/ImportLists/ImportListMoviesResource.cs:54-88` maps `Movie`.
- [S] `src/Radarr.Api.V3/ImportLists/ImportListMoviesResource.cs:91-126` maps `ImportListMovie`.
- [S] Clone analysis found a 30-line identical initializer region.
- [S] Both copies map releases, language, status, overview, images, ratings, collection, studio, and popularity.
- [S] The `ImportListMovie` overload additionally sets `Lists`.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Extract a small `MapMovieMetadata` owner for shared fields.
Keep identity, year source, and import-list membership in the overloads.

## Bounds

- Do not introduce a shared domain interface solely for API mapping.
- Keep the helper feature-local and preserve null behavior.

## Verification

- Map equivalent `Movie` and `ImportListMovie` metadata and compare shared resource fields.
- Verify `Lists` appears only for the import-list model.
- Search every shared field assignment after consolidation.

## Missing

- Search upstream work on Discover resource mapping.
- Identify existing API mapper coverage or a focused endpoint smoke path.

## Resume

Index: Search Discover mapping work
Next: Search upstream work on Discover resource mapping.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Any new Discover resource field backed by shared `MovieMetadata` applies to both source model paths.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Extract a small `MapMovieMetadata` owner for shared fields.
Cost: Do not introduce a shared domain interface solely for API mapping.
