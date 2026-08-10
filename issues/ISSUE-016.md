# ISSUE-016 — health checks: disabled RSS still reports missing RSS indexers

State: Hold
Mode: Undecided
Target: Undecided
Location: Not published.
Priority: Medium
Confidence: Medium
Type: Correctness — configuration and health-policy orchestration
Created: 2026-08-09
Updated: 2026-08-10
Source: `upstream/develop@c6fef4309de3ffdd5e0e9607ad30beb12d791333`

## Root

Root [S]: `RssSyncInterval` uses zero to disable RSS scheduling, but `IndexerRssCheck` ignores that configuration.
Operators who intentionally disable RSS can therefore retain a health error about having no RSS-enabled indexers.

## Reach and impact

Reach [S]: The scheduler and RSS health check interpret the same authoritative `RssSyncInterval` setting.
Impact [S]: The scheduler disables RSS at zero, but the health check can still classify the resulting indexer state as unhealthy.
Impact [N]: The linked issues report persistent health noise, but the desired upstream warning policy is not established.

## Evidence

- [S] `src/NzbDrone.Core/Configuration/ConfigService.cs:106-110` owns the RSS interval and its default.
- [S] `src/NzbDrone.Core/Jobs/TaskManager.cs:184-198` returns an interval of zero and disables RSS scheduling.
- [S] `src/NzbDrone.Core/HealthCheck/Checks/IndexerRssCheck.cs:8-38` only inspects indexer capabilities.
- [S] `src/NzbDrone.Core/Localization/Core/en.json:1722-1724` documents zero as the RSS-disable value.
- [S] `src/NzbDrone.Core.Test/HealthCheck/Checks/IndexerRssCheckFixture.cs:16-99` owns focused check coverage.
- [S] [Radarr issue #11387](https://github.com/Radarr/Radarr/issues/11387) reports the warning with external automation.
- [S] [Radarr issue #11577](https://github.com/Radarr/Radarr/issues/11577) reports the same intentional configuration.

## Prior art

Coverage: Legacy evidence migrated; upstream search coverage remains incomplete; checked=2026-08-10.
Gaps: See Missing.

Target fit: Undecided — publication target remains unresolved.

## Direction

Let `IndexerRssCheck` return OK when the authoritative RSS interval is zero.
Recheck on `ConfigSavedEvent` so the health state follows configuration changes promptly.

## Bounds

- This is a product-policy choice because the existing warning remains factually useful for accidental RSS deactivation.
- Skip only this RSS capability check at zero and preserve every positive-interval warning and error.
- Existing fixture cases must explicitly configure a positive interval because mock integer defaults are zero.

## Verification

- Update `IndexerRssCheckFixture` so every existing warning and error case uses a positive RSS interval.
- Cover the intentional zero interval in the same fixture and expect an OK result.
- Confirm saving zero or a positive interval causes the health check to be evaluated again.

## Missing

- Confirm the exact behavior on current `upstream/develop`.
- Search complete issue and pull request history for an accepted RSS-disable health policy.
- Obtain maintainer direction on whether zero should suppress the warning or keep accidental deactivation visible.

## Resume

Index: Resolve RSS health policy
Next: Confirm the exact behavior on current `upstream/develop`.
Done when: The record contains current evidence resolving this action.
