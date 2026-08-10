# ISSUE-019 — client schema: property-name casing duplicates the common string utility

State: Published
Mode: Pull request
Target: New pull request
Location: https://github.com/Radarr/Radarr/pull/11607
Priority: Low
Confidence: High
Type: DRY — naming transformation duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `SchemaBuilder` owns a private first-character lowercase helper for property names.
The same file already uses the common `FirstCharToLower` extension for client-schema strings.
Both implementations apply invariant lowercase to the first character and preserve the remainder.

## Reach and impact

Reach [S]: Client-schema property names and schema string values use one invariant first-character lowercase convention.
The 2019 partial adoption proves that one casing path can change while the older helper remains untouched.
The tested common extension is the existing owner and already serves the same bounded context.
Impact [S]: The private helper creates a second owner for one naming transformation and can drift from the tested common utility.
Impact [N]: No current schema-name mismatch or user-visible failure has been reproduced.

## Evidence

- [S] Current `upstream/develop` commit `c6fef4309de3ffdd5e0e9607ad30beb12d791333` retained the duplicate helper and both callsites.
- [S] `src/NzbDrone.Common/Extensions/StringExtensions.cs:31-39` owns and tests the common `FirstCharToLower` rule.
- [S] `src/Radarr.Http/ClientSchema/SchemaBuilder.cs:134,182` called the private `GetCamelCaseName` helper.
- [S] `src/Radarr.Http/ClientSchema/SchemaBuilder.cs:344-347` implemented the same invariant first-character transformation.
- [S] `src/Radarr.Http/ClientSchema/SchemaBuilder.cs:142,162` already used `FirstCharToLower` for adjacent schema strings.
- [S] Commit `65efa1555` introduced the private helper in 2018.
- [S] Commits `8a9e2dc90` and `91ab518df` introduced the extension and adopted it in `SchemaBuilder` in 2019 without removing the helper.
- [S] Radarr issue and pull request searches found no active owner for this helper consolidation.
- [S] Radarr issues [#2095](https://github.com/Radarr/Radarr/issues/2095) and [#10851](https://github.com/Radarr/Radarr/issues/10851) concern unrelated UI and movie-title casing.
- [S] Radarr pull request [#4950](https://github.com/Radarr/Radarr/pull/4950) concerns case-sensitive localization keys rather than client-schema property naming.
- [S] Sonarr pull request [#6150](https://github.com/Sonarr/Sonarr/pull/6150) changed adjacent schema code but retained the helper and did not propose this consolidation.
- [S] Commit `3e775f3d8` replaces both private-helper calls and deletes the helper with two insertions and seven deletions.
- [O] https://github.com/Radarr/Radarr/pull/11607 — OPEN; review decision REVIEW_REQUIRED; merge state BLOCKED; checked=2026-08-10.

## Prior art

Coverage: Complete pull request thread and merge metadata checked=2026-08-10.
Gaps:
- Review decision remains REVIEW_REQUIRED; no terminal disposition is present.

Target fit: https://github.com/Radarr/Radarr/pull/11607 — canonical published contribution; OPEN, REVIEW_REQUIRED, and BLOCKED.

## Direction

Commit `3e775f3d8` routes flat and nested property names through `FirstCharToLower`.
It deletes `GetCamelCaseName` without changing mapping, caching, localization, or serialization behavior.

## Bounds

- `PropertyInfo.Name` is non-empty, so the extension's additional null and empty handling does not affect these callers.
- The change preserves flat names such as `firstName` and nested prefixes such as `name.firstName`.
- No unrelated schema mapping or casing rule belongs in this pull request.

## Verification

- `SchemaBuilderFixture` passed all three focused cases with analyzers and the repository StyleCop settings enabled.
- `FirstCharacterToLowerFixture` passed all six focused cases with analyzers and the repository StyleCop settings enabled.
- `git diff --check` passed for the contribution branch.

## Missing

- Review decision and terminal disposition remain pending.

## Resume

Index: Recheck maintainer disposition
Next: Recheck the pull request after a maintainer review, state change, or requested revision.
Done when: The record captures the resulting review, merge, closure, or required revision.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Client-schema property names and schema string values use one invariant first-character lowercase convention.
The 2019 partial adoption proves that one casing path can change while the older helper remains untouched.
The tested common extension is the existing owner and already serves the same bounded context.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Commit `3e775f3d8` routes flat and nested property names through `FirstCharToLower`.
Cost: `PropertyInfo.Name` is non-empty, so the extension's additional null and empty handling does not affect these callers.

## Implementation

Branch: dedupe-schema-casing
Base: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`
Scope: Commit `3e775f3d8` routes flat and nested property names through `FirstCharToLower`.
Commit: 3e775f3d8
Push: origin/dedupe-schema-casing
Checks:

- `SchemaBuilderFixture` passed all three focused cases with analyzers and the repository StyleCop settings enabled.
- `FirstCharacterToLowerFixture` passed all six focused cases with analyzers and the repository StyleCop settings enabled.
- `git diff --check` passed for the contribution branch.

## Draft

Title:

```text
Client schema: reuse common property-name casing
```

Body:

````markdown
#### Database Migration

NO

#### Description

##### Summary

`SchemaBuilder` maintained a private `GetCamelCaseName` implementation even though the same class already uses the common `FirstCharToLower` extension for the identical invariant first-character transformation.
This pull request routes flat and nested schema property names through the common extension and removes the duplicate helper without changing generated names.

##### Evidence

- [`SchemaBuilder.cs`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/src/Radarr.Http/ClientSchema/SchemaBuilder.cs#L132-L146) used the private helper for flat property names while using `FirstCharToLower` for adjacent schema values.
- [`SchemaBuilder.cs`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/src/Radarr.Http/ClientSchema/SchemaBuilder.cs#L180-L182) used the same private helper for nested prefixes.
- [`StringExtensions.cs`](https://github.com/Radarr/Radarr/blob/c6fef4309de3ffdd5e0e9607ad30beb12d791333/src/NzbDrone.Common/Extensions/StringExtensions.cs#L31-L39) owns the tested common transformation.

##### Changes

- Replace both `GetCamelCaseName(propertyInfo.Name)` calls with `propertyInfo.Name.FirstCharToLower()`.
- Delete the private duplicate helper.
- Preserve the existing mapping cache, localization, conversion, and recursion behavior.

##### Risks and boundaries

- CLR property names are non-empty, so the extension's null and empty handling does not change these callsites.
- Flat and nested field names remain unchanged; this does not alter other client-schema mappings or casing rules.

##### Verification

- `SchemaBuilderFixture` — 3 passed.
- `FirstCharacterToLowerFixture` — 6 passed.
- `git diff --check` — passed.

I checked all relevant issues, comments, pull requests, and support discussions; this pull request is not a duplicate.

#### Screenshot (if UI related)

Not applicable; generated schema names and UI behavior are unchanged.

#### Todos

- [x] Tests — existing focused fixtures passed.
- [x] Translation Keys — not applicable; no user-facing strings changed.
- [x] [Wiki Updates](https://wiki.servarr.com) — not applicable; no user-facing behavior changed.

#### Issues Fixed or Closed by this PR

* None.

#### Disclosure

Investigated thoroughly with GPT-5.6 (high reasoning effort), using [Oh My Pi](https://github.com/can1357/oh-my-pi) as the agent framework.

This report is not generic or unreviewed AI-generated output. Its claims were checked against the cited evidence, and it includes the relevant detail intended to help maintainers resolve the issue.

If reports like this are not useful to the project, please let me know and I will refrain from submitting similar ones. My intent is to help without wasting maintainer time or energy or discouraging their work.

Thank you for your work.
````
