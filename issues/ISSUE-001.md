# ISSUE-001 — datastore: SQL where visitors duplicate dialect-independent traversal

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: High
Confidence: High
Type: DRY — algorithm duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The PostgreSQL and SQLite where builders duplicate the expression visitor and parameter-building algorithm.
The SQL dialect differences occupy only a few output operations and do not justify two complete traversal owners.

## Reach and impact

Reach [S]: Any new supported LINQ expression, parameter rule, null rule, or operator dispatch changes both database backends.
Impact [S]: A future one-sided edit can make repository filtering backend-dependent.
Impact [N]: No current query mismatch, data corruption, or user-visible failure has been reproduced.

## Evidence

- [S] `src/NzbDrone.Core/Datastore/WhereBuilderPostgres.cs:22-386` contains the PostgreSQL implementation.
- [S] `src/NzbDrone.Core/Datastore/WhereBuilderSqlite.cs:22-386` contains the SQLite implementation.
- [S] Clone analysis found 293 identical consecutive lines from construction through `ParseEnumerableContains`.
- [S] A complete file diff found only nine dialect-specific changes involving `ANY`, `IN`, `LIKE`, and `ILIKE`.
- [S] `src/NzbDrone.Core/Datastore/WhereBuilder.cs:5-8` currently owns only the shared `Parameters` property.
- [S] `src/NzbDrone.Core/Datastore/Extensions/BuilderExtensions.cs:147-156` selects a builder only by database type.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Move dialect-independent traversal and parameter handling into `WhereBuilder`.
Use narrow dialect hooks for collection membership and case-insensitive string SQL.

## Bounds

- PostgreSQL array parameters and SQLite parameter limits must remain distinct.
- The refactor must preserve generated SQL, parameter names, null handling, and concrete-value detection.

## Verification

- Run existing datastore query coverage against SQLite and PostgreSQL.
- Compare generated SQL and parameters for membership, null, contains, starts-with, and ends-with expressions.
- Confirm every shared `Visit*` and `Parse*` decision has one owner after consolidation.

## Missing

- Search Radarr issues and pull requests for existing PostgreSQL where-builder work.
- Compare the current implementation with Sonarr only as a research lead.
- Establish whether maintainers prefer inheritance hooks, composition, or explicit duplication here.

## Resume

Index: Search upstream where-builder work
Next: Search Radarr issues and pull requests for existing PostgreSQL where-builder work.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Any new supported LINQ expression, parameter rule, null rule, or operator dispatch changes both database backends.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Move dialect-independent traversal and parameter handling into `WhereBuilder`.
Cost: PostgreSQL array parameters and SQLite parameter limits must remain distinct.
