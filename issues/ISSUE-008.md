# ISSUE-008 — persistence: specification converters duplicate polymorphic JSON parsing

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — serialization algorithm duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: Auto-tagging and custom-format converters duplicate wrapper writing, token validation, type lookup, and list reading.
The interface and namespace resolver are the only material differences.

## Reach and impact

Reach [S]: Any persisted specification envelope, token rule, or deserialization error policy applies to both specification families.
Impact [S]: A one-sided parser change can make stored custom formats and auto tags behave differently.
Impact [N]: No incompatible persisted payload or failed round-trip has been reproduced.

## Evidence

- [S] `src/NzbDrone.Core/Datastore/Converters/AutoTagSpecificationConverter.cs:10-74` contains one converter.
- [S] `src/NzbDrone.Core/Datastore/Converters/CustomFormatSpecificationConverter.cs:10-74` contains the second.
- [S] Clone analysis found two matching blocks totaling 48 lines.
- [S] A complete diff changed only interface, namespace, casts, and one comment.
- [S] `src/NzbDrone.Core/Datastore/TableMapping.cs:194-195` registers both handlers side by side.
- [S] Both converters emit a wrapper with `Type` and `Body`.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Create a generic specification-list converter that owns the envelope and parser algorithm.
Use thin domain-specific type resolvers so namespace and interface ownership remain explicit.

## Bounds

- Preserve exact type names, JSON shape, token order, exception type, and registered Dapper behavior.
- Do not introduce fallback type resolution that hides corrupt persisted data.

## Verification

- Round-trip representative lists for both registered handlers.
- Read payloads written by the current converter with the consolidated converter.
- Verify malformed tokens and unknown types fail with equivalent diagnostics.

## Missing

- Search upstream history for converter consolidation or persisted-format constraints.
- Identify existing focused converter or datastore type-handler fixtures.

## Resume

Index: Research converter compatibility
Next: Search upstream history for converter consolidation or persisted-format constraints.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Any persisted specification envelope, token rule, or deserialization error policy applies to both specification families.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Create a generic specification-list converter that owns the envelope and parser algorithm.
Cost: Preserve exact type names, JSON shape, token order, exception type, and registered Dapper behavior.
