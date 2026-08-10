# ISSUE-014 — service helpers: install and uninstall duplicate the process runner

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: High
Type: DRY — orchestration and output duplication
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: The Windows install and uninstall helpers duplicate administrator checks, process startup, and output forwarding.
The copies already disagree on the missing executable message despite using the same executable path.

## Reach and impact

Reach [S]: Executable discovery, privilege checks, child-process ownership, output forwarding, and exit behavior apply to both helpers.
Impact [S]: The uninstall diagnostic currently names a different executable than the code checks.
Impact [N]: No failed installation, failed uninstallation, or exit-code handling defect has been reproduced.

## Evidence

- [S] `src/ServiceHelpers/ServiceInstall/ServiceHelper.cs:8-60` contains the install runner.
- [S] `src/ServiceHelpers/ServiceUninstall/ServiceHelper.cs:8-60` contains the uninstall runner.
- [S] The complete files differ only by namespace and one diagnostic string.
- [S] Both compute `RadarrExe` as `Radarr.Console.exe` at line 11.
- [S] Install reports missing `Radarr.Console.exe`.
- [S] Uninstall reports missing `Radarr.exe` at `src/ServiceHelpers/ServiceUninstall/ServiceHelper.cs:23`.
- [S] `src/ServiceHelpers/ServiceInstall/Program.cs:7` passes `/i`; `src/ServiceHelpers/ServiceUninstall/Program.cs:7` passes `/u`.
- [S] Both project files are otherwise identical small `WinExe` projects.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Move the shared runner to one parent-level source file linked into both projects.
Keep only `/i` and `/u` in the separate entry points required by packaging.


[Showing lines 401-800 of 1588. Use :801 to continue]

## Bounds

- Verify distribution tooling expects both executable names before moving source.
- Linked source must remain visible and explicit in both project files.

## Verification

- Build both ServiceHelper projects.
- Inspect packaged binary names and source inclusion.
- Exercise missing executable and non-administrator paths on Windows.
- Verify stdout and stderr forwarding and child-process exit behavior.

## Missing

- Inspect installer and packaging references to both helper binaries.
- Search upstream history for prior helper consolidation or naming decisions.
- Reproduce the incorrect diagnostic in a supported Windows packaging environment.

## Resume

Index: Inspect service helper packaging
Next: Inspect installer and packaging references to both helper binaries.
Done when: The record contains current evidence resolving this action.

## Shared change pressure

Copies [S]: Exact live owners are listed under Evidence.
Pressure [S]: Executable discovery, privilege checks, child-process ownership, output forwarding, and exit behavior apply to both helpers.
Drift [N]: No current divergence is established beyond the evidence recorded above.
Owner: Move the shared runner to one parent-level source file linked into both projects.
Cost: Verify distribution tooling expects both executable names before moving source.
