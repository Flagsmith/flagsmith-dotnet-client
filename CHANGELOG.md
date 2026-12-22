# Changelog

## [10.2.1](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v10.2.0...v10.2.1) (2026-12-22)


### Dependency Updates

* Update dependency Flagsmith.EngineTest/EngineTestData to v3.13.2 ([#198](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/198)) ([12dd6af](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/12dd6af26ac992fe2925aa99d26c5105158f3ef9))
* Update dependency System.Text.Json to 10.0.16 [SECURITY] ([#232](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/232)) ([99a034b](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/99a034b87265add1161387cd14effb5052056a2c))
* Update Flagsmith.Benchmarks/CodSpeed/instrument-hooks digest to b8a85ec ([#225](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/225)) ([7b5a8b6](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/7b5a8b6dae849fbda08b4123b4ed6ff0dce06ddd))


### CI

* Add explicit read-only `GITHUB_TOKEN` permissions to Formatting & Tests workflow ([#229](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/229)) ([abb7167](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/abb71677a479b7739b0f488c358bceee9fe5e657))
* Publish from a protected environment and pin actions ([#230](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/230)) ([a8099d3](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/a8099d340078859cda499fc23a1a5e60717899b7))
* Update sdk-spec to v0.10.1 ([#231](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/231)) ([fa256be](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/fa256bedd071436fe212cb70eb988e2d24a7e823))
* Upload release asset from a separate job with `contents: write` ([#223](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/223)) ([2dc1671](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/2dc1671dcff2dabb34fb48bfe1127ba1e60807ab))

## [10.2.0](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v10.1.0...v10.2.0) (2026-11-23)


### Features

* Every SDK includes `reason` in responses for identity and environment flags ([#220](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/220)) ([8c2486c](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/8c2486c7109948611ff5447ac205bf80107ea404))

## [10.1.0](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v10.0.0...v10.1.0) (2026-11-13)


### Features

* Retry event delivery and flush on close ([#217](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/217)) ([0e94d8b](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/0e94d8b6b9e084221b2632feb80ef642ecfdc22f))

## [10.0.0](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v9.1.0...v10.0.0) (2026-11-10)


### ⚠ BREAKING CHANGES

* `IFlagsmithClient` has new members `GetExperimentFlag`, `TrackEvent`, `TrackExposureEvent` and `FlushEvents`. Classes that implement `IFlagsmithClient` must implement them. Code that only calls the interface, or mocks it, is unaffected.

### Features

* Support `getExperimentFlag`, `trackEvent` and `trackExposure` methods ([#214](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/214)) ([af82ba5](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/af82ba58ff1e294fb3ef72d238fef2089d8e1d2b))

## [9.1.0](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v9.0.0...v9.1.0) (2026-11-04)


### Features

* **Flag Dependency:** Evaluate flags that depend on other flags ([#210](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/210)) ([9715e11](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/9715e11db40e58183c0c47d9e0b5fe08df5a1014))


### Bug Fixes

* **CI:** Run CI tests against the expected .NET version ([#182](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/182)) ([281f11f](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/281f11f3e99fba9459f9b78e77f30526c6f1dd90))
* **Engine:** Fix numeric comparison in the .NET SDK ([#207](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/207)) ([4bf53c2](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/4bf53c24f34064541bea303578715c6d45c64a6b))
* respect rule type for sub-rules in segment evaluation ([#189](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/189)) ([fc8f50f](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/fc8f50f2004363c951d3c64dcd04d8ffd3cc0c87))


### Dependency Updates

* update dependency flagsmith.enginetest/enginetestdata to v3.10.0 ([#193](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/193)) ([a61d428](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/a61d4286145936d328ac80fb2f9d9a601a9c3982))


### CI

* Add CodSpeed to the .NET SDK ([#208](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/208)) ([c9c0571](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/c9c05717d2e1f8d2e41593275fd7ec5c9fd6c5d5))
* Label Renovate's SDK spec bump PRs ([#204](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/204)) ([e2c5320](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/e2c5320bf13abb1ffef48a0d7f64d74c1b49656d))
* Run the Flagsmith SDK behavioural spec ([#202](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/202)) ([7ce0c90](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/7ce0c90fd086f63e0b8d93daa326f4f53262a0cf))
* setup Renovate for engine-test-data tracking ([#188](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/188)) ([1333de9](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/1333de9b3c02f2ad1b6424c54d3cba204f6cb3f2))
* track engine-test-data semver tags via Renovate ([#192](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/192)) ([1f93d10](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/1f93d10636134e50f3274af3eba5c0a7363fef5b))
* Use NuGet trusted publishing via OIDC ([#186](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/186)) ([44a9201](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/44a9201c5db6536811a1d8cbe27f205997945e17))

## [9.0.0](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v8.0.2...v9.0.0) (2025-11-28)


### ⚠ BREAKING CHANGES

* **Client:** Integrate SDK with context-based engine ([#179](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/179))

### Features

* **Client:** Add mapper layer for context-based engine ([#177](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/177)) ([ef5082b](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/ef5082bd59f5a5f3026d14e6d6f529ba3b17eba1))
* **Client:** Integrate SDK with context-based engine ([#179](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/179)) ([a5f15b6](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/a5f15b668bf1693c601fde33b933fa3080a7d618))
* Context Values support, `GetEvaluationResult` ([#171](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/171)) ([b064127](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/b0641279374da7cec66afea6d1dc7bcd00b6d7aa))
* Send a standard `User-Agent: sdk-name/version` header ([#172](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/172)) ([743b767](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/743b76770d42fe93b776a9f81cb2131533422fae))


### Bug Fixes

* **Engine:** Fix segment condition evaluation across all system locales ([#175](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/175)) ([be7ad72](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/be7ad72b5a2e14f533602b1cbc3b42c3033efeb2))
* Exclude identities when PERCENTAGE_SPLIT trait is undefined ([#181](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/181)) ([78f9814](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/78f9814bf58e802fcd4bd5e74085efa33549af85))


### Docs

* removing hero image from SDK readme ([#163](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/163)) ([357788f](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/357788fca1023224152d7d50ebd71f93f037e01f))

## [8.0.2](https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v8.0.1...v8.0.2) (2025-05-23)


### Bug Fixes

* Analytics update is blocking ([#156](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/156)) ([06afacc](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/06afacc7237e560cb42e5e68669d0e49e747ceb1))


### CI

* Add release-please ([#159](https://github.com/Flagsmith/flagsmith-dotnet-client/issues/159)) ([a99ea42](https://github.com/Flagsmith/flagsmith-dotnet-client/commit/a99ea42e8c82dff54029873cdfa9e579a6464200))

## Changelog

## [v8.0.1](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v8.0.1) - 06 May 2025

## What's Changed
* fix: Fix default request timeout being 0 by [@rolodato](https://github.com/rolodato) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/155

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v8.0.0...v8.0.1

[Changes][v8.0.1]

## [v8.0.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v8.0.0) - 28 Apr 2025

## What's Changed

### BREAKING CHANGES

* fix!: Remove deprecated methods and constructors. Throw error if using local eval without server-side key by [@rolodato](https://github.com/rolodato) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/147

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.1.1...v8.0.0

[Changes][v8.0.0]

## [v7.1.1](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v7.1.1) - 10 Apr 2025

## What's Changed
* fix: RequestTimeout would return the seconds component of its TimeSpan instead of the total duration in seconds by [@rolodato](https://github.com/rolodato) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/149

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.1.0...v7.1.1

[Changes][v7.1.1]

## [v7.1.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v7.1.0) - 04 Apr 2025

## What's Changed

### Deprecated `FlagsmithClient` constructors with more than one parameter

The preferred way to instantiate a `FlagsmithClient` is now to use the `FlagsmithClient(FlagsmithConfiguration)` constructor. All other constructors are deprecated.

For example, if you were previously initialising the client like this:

```csharp
new FlagsmithClient(environmentKey: "my-key", enableAnalytics: true);
```

You should pass the equivalent `FlagsmithConfiguration` object instead:

```csharp
new FlagsmithClient(new FlagsmithConfiguration
{
    EnvironmentKey = "my-key",
    EnableAnalytics = true
});
```

This gives us more flexibility as SDK authors to add or change configuration options without requiring further breaking changes. It also allows us to provide better inline documentation for each configuration parameter.

### Deprecated `ApiUrl`, `EnableClientSideEvaluation`, and `EnvironmentRefreshIntervalSeconds` options

Instead, use `ApiUri`, `EnableLocalEvaluation`, and `EnvironmentRefreshInterval` respectively. This change makes this SDK more consistent with Flagsmith documentation and other SDKs, and improves type safety by accepting `Uri` and `TimeSpan` objects instead of deriving them from raw strings or numbers.

### Deprecated `PollingManager(Func<Task>, int)` constructor

Instead, use `new PollingManager(callback, TimeSpan.FromSeconds(intervalSeconds))`. Almost no users will be affected by this change, as `PollingManager` is meant for internal use.

[Changes][v7.1.0]

## [v7.0.1](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v7.0.1) - 15 Jan 2025

## What's Changed
* ci: fix testing workflow by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/132
* fix: missing semver dependency by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/130
* ci: fix release workflow by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/133
* chore: bump version 7.0.1 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/134

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.0.0...v7.0.1

[Changes][v7.0.1]

## [v7.0.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v7.0.0) - 18 Dec 2024

## What's Changed
* fix!: Remove flag ID properties/methods by [@rolodato](https://github.com/rolodato) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/129

## Breaking Changes

Version 7 removes the `Id` methods from the `IFlag` interface and `Flag` class to avoid deserialisation problems if this ID is null. A flag's internal ID is an implementation detail that should not be relevant to SDK users. If you have a use case that requires using a flag's internal ID, please create an issue here: https://github.com/Flagsmith/flagsmith-dotnet-client/issues

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v6.0.0...v7.0.0

[Changes][v7.0.0]

## [v6.0.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v6.0.0) - 18 Dec 2024

## What's Changed
* Fixes by [@mjwills-k](https://github.com/mjwills-k) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/126

## Breaking Changes
The changes in this release affect the encoding of identifiers. This is technically fixing an issue where an identifier such as `"abc&def"` would actually retrieve the flags for the identity `"abc"` and discard the `"&def"` portion. Since this change will affect the behaviour for these identities, we are marking it as a major version release. 

## New Contributors
* [@mjwills-k](https://github.com/mjwills-k) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/126

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.3...v6.0.0

[Changes][v6.0.0]

## [v5.4.3](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.4.3) - 30 Oct 2024

## What's Changed
* fix: handle null django_id in identity overrides for local evaluation mode by [@rolodato](https://github.com/rolodato) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/122

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.2...v5.4.3

[Changes][v5.4.3]

## [v5.4.2](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.4.2) - 17 Oct 2024

## What's Changed
* Fix constructor deadlock when using local evaluation by [@rolodato](https://github.com/rolodato) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/121

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.1...v5.4.2

[Changes][v5.4.2]

## [v5.4.1](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.4.1) - 09 Oct 2024

## What's Changed
* deps: bump artifact options by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/115
* Add ConfigureAwait(false) to Flags by [@ben-buckli](https://github.com/ben-buckli) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/118

## New Contributors
* [@ben-buckli](https://github.com/ben-buckli) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/118

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.0...v5.4.1

[Changes][v5.4.1]

## [v5.4.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.4.0) - 11 Sep 2024

## What's Changed
* feat: Transient identities and traits by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/111
* Add ConfigureAwait(false) to AnalyticsProcessor by [@DavidPerish](https://github.com/DavidPerish) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/117

## New Contributors
* [@DavidPerish](https://github.com/DavidPerish) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/117

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.3.2...v5.4.0

[Changes][v5.4.0]

## [v5.3.2](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.3.2) - 29 Jul 2024

## What's Changed
* fix: OfflineHandler causes the SDK to bypass live flag lookups by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/110

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.3.1...v5.3.2

[Changes][v5.3.2]

## [v5.3.1](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.3.1) - 18 Jul 2024

## What's Changed
* fix: Prevent SynchronizationContext deadlock on dotnet framework by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/107

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.3.0...v5.3.1

[Changes][v5.3.1]

## [v5.3.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.3.0) - 19 Apr 2024

## What's Changed
* feat: Offline mode by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/86
* feat: Identity overrides in local evaluation mode by [@khvn26](https://github.com/khvn26) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/90
* feat: Implement multi-threading support for analytics Processor by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/95
* chore(infra): Publish NuGet package automatically by [@khvn26](https://github.com/khvn26) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/97
* chore(infra): test against dotnet core 8 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/91
* chore: Delete example by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/92

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.2.2...v5.3.0

[Changes][v5.3.0]

## [Version 5.2.2 (v5.2.2)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.2.2) - 19 Apr 2024

## What's Changed
* fix: Ensure environment is retrieved on start polling by [@novakzaballa](https://github.com/novakzaballa) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/83
* fix: exception on get identity cache by [@vpetrusevici](https://github.com/vpetrusevici) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/84

## New Contributors
* [@vpetrusevici](https://github.com/vpetrusevici) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/84

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.2.1...v5.2.2

[Changes][v5.2.2]

## [Version 5.2.1 (v5.2.1)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.2.1) - 27 Oct 2023

## What's Changed
* Fix cache initialisation that was some kind of circular reference. by [@JFCote](https://github.com/JFCote) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/81

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.2.0...v5.2.1

[Changes][v5.2.1]

## [Version 5.2.0 (v5.2.0)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.2.0) - 26 Oct 2023

## What's Changed
* chore: test support for other .NET versions by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/75
* Add caching by [@JFCote](https://github.com/JFCote) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/77

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.1.0...v5.2.0

[Changes][v5.2.0]

## [Version 5.1.0 (v5.1.0)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.1.0) - 26 Oct 2023

## What's Changed
* feat: implement `IN` operator by [@khvn26](https://github.com/khvn26) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/72

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.0.1...v5.1.0

[Changes][v5.1.0]

## [Version 5.0.1 (v5.0.1)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.0.1) - 22 Jun 2023

## What's Changed
* feat: accept FlagsmithConfiguration in FlagsmithClient & small refactor by [@luk355](https://github.com/luk355) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/67

## New Contributors
* [@luk355](https://github.com/luk355) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/67

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.0.0...v5.0.1

[Changes][v5.0.1]

## [v5.0.0](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v5.0.0) - 15 Jun 2023

## What's Changed
* *BREAKING CHANGE*: fix: consistent split evaluations by [@khvn26](https://github.com/khvn26) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/69

**WARNING**: We modified the local evaluation behaviour. You may see different flags returned to identities attributed to your percentage split-based segments after upgrading to this version.

## New Contributors
* [@khvn26](https://github.com/khvn26) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/69

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.3...v5.0.0

[Changes][v5.0.0]

## [v4.3.3](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.3.3) - 15 Jun 2023

## What's Changed
* Bump copyright notices by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/63
* Add Environment API key to identity init by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/65

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.2...v4.3.3

[Changes][v4.3.3]

## [v4.3.2](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.3.2) - 08 Jun 2023

## What's Changed
* Feature/use interfaces by [@tberger](https://github.com/tberger) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/61
* Bump version 4.3.2 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/62

## New Contributors
* [@tberger](https://github.com/tberger) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/61

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.1...v4.3.2

[Changes][v4.3.2]

## [Version 4.3.1 (v4.3.1)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.3.1) - 29 Mar 2023

## What's Changed
* Release 4.3.1 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/60

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.0...v4.3.1

[Changes][v4.3.1]

## [Version 4.3.0 (v4.3.0)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.3.0) - 07 Mar 2023

## What's Changed
* Update engine test data submodule by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/58
* Add interfaces to allow unit testing in .NET app using the FlagsmithClient by [@JFCote](https://github.com/JFCote) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/57
* Release 4.3.0 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/59

## New Contributors
* [@JFCote](https://github.com/JFCote) made their first contribution in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/57

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.2.1...v4.3.0

[Changes][v4.3.0]

## [Version 4.2.1 (v4.2.1)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.2.1) - 03 Nov 2022

## What's Changed
* Use identity get request if no traits by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/54
* Release 4.2.1 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/53

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.2.0...v4.2.1

[Changes][v4.2.1]

## [Version 4.2.0 (v4.2.0)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.2.0) - 01 Nov 2022

## What's Changed
* Add Modulo operator by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/50
* Add IS_SET and IS_NOT_SET operators by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/51
* Release 4.2.0 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/49

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.1.0...v4.2.0

[Changes][v4.2.0]

## [Version 4.1.0 (v4.1.0)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.1.0) - 29 Jul 2022

## What's Changed
* Add GetIdentitySegments method by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/45
* Release 4.1.0 by [@matthewelwell](https://github.com/matthewelwell) in https://github.com/Flagsmith/flagsmith-dotnet-client/pull/46

**Full Changelog**: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.0.3...v4.1.0

[Changes][v4.1.0]

## [Version 4.0.0 (v4.0.0)](https://github.com/Flagsmith/flagsmith-dotnet-client/releases/tag/v4.0.0) - 07 Jun 2022


[Changes][v4.0.0]

[v8.0.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v8.0.0...v8.0.1
[v8.0.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.1.1...v8.0.0
[v7.1.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.1.0...v7.1.1
[v7.1.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.0.1...v7.1.0
[v7.0.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v7.0.0...v7.0.1
[v7.0.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v6.0.0...v7.0.0
[v6.0.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.3...v6.0.0
[v5.4.3]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.2...v5.4.3
[v5.4.2]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.1...v5.4.2
[v5.4.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.4.0...v5.4.1
[v5.4.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.3.2...v5.4.0
[v5.3.2]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.3.1...v5.3.2
[v5.3.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.3.0...v5.3.1
[v5.3.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.2.2...v5.3.0
[v5.2.2]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.2.1...v5.2.2
[v5.2.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.2.0...v5.2.1
[v5.2.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.1.0...v5.2.0
[v5.1.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.0.1...v5.1.0
[v5.0.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v5.0.0...v5.0.1
[v5.0.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.3...v5.0.0
[v4.3.3]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.2...v4.3.3
[v4.3.2]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.1...v4.3.2
[v4.3.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.3.0...v4.3.1
[v4.3.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.2.1...v4.3.0
[v4.2.1]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.2.0...v4.2.1
[v4.2.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.1.0...v4.2.0
[v4.1.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/compare/v4.0.0...v4.1.0
[v4.0.0]: https://github.com/Flagsmith/flagsmith-dotnet-client/tree/v4.0.0

<!-- Generated by https://github.com/rhysd/changelog-from-release v3.7.2 -->
