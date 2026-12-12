---
name: levelplay-ads
description: "Unity LevelPlay ads: install, init, rewarded/interstitial/banner, consent, test suite, builds."
requires:
  unity: ">=6000.0"
packages:
  com.unity.services.levelplay: ">=9.5.0"
tools: [packages, docs, settings]
---

# Unity LevelPlay ads (mediation)

## When this applies

The user wants ads (rewarded, interstitial, banner) in a mobile game, or is moving off the direct Unity Ads SDK.
LevelPlay (formerly ironSource) is Unity's mediation platform; Unity Ads and other networks plug in as adapters.
Ads SDKs change fast: read the current pages with `unity_docs` (`url`, the Docs list below) before writing code.

Check what is installed with `list_packages`:

- `com.unity.services.levelplay` (display name **Ads Mediation**) is the current package. This guide was checked
  against 9.5.1 (docs) and 9.6.0 (Package Manager, 28 October 2026). The LevelPlay changelog numbers the Unity
  package and the native SDK separately, so quote the package version from `list_packages`.
- `com.unity.ads` (**Advertisement Legacy**) is the old direct Unity Ads SDK. The Manual says direct integration of
  it is no longer supported for monetization as of 31 January 2026, and LevelPlay's notice says such apps might see
  reduced ad performance from 1 April 2026. The package still installs, but don't build on it: use LevelPlay.
  LevelPlay and Advertisement Legacy must not stay installed together: remove the legacy package after the code
  is migrated (step 6). It also doesn't support Enter Play Mode with domain reload off.
- `grep` for `IronSource.Agent` or `IronSourceEvents`: that is pre-9.0 code. 9.0 renamed the public API from
  `IronSource` to `LevelPlay`, removed the deprecated APIs and requires the ad-unit APIs (migration guides below).

Decisions: which formats; whether rewards are granted on the client or by server-to-server callbacks (then pass a
user ID to `LevelPlay.Init`); which mediated networks; and the privacy flags the game's audience needs.

## Steps

1. **Install.** `search_packages` `query:"com.unity.services.levelplay"`, then `add_package` with that identifier,
   as the last call of its own plan step. Accept the Mobile Dependency Resolver prompt if one appears; LevelPlay
   needs a dependency resolver (Mobile Dependency Resolver or EDM4U) for its Android and iOS libraries.
2. **Dashboard (the user):** add one app per store listing (App Store, Google Play) in the LevelPlay dashboard,
   create its ad units, and note each app's **App Key** and **Ad Unit IDs**; the code picks them per platform.
3. **Networks (the user):** Ads Mediation > Network Manager installs and updates adapters (Unity Ads is installed by
   default from 8.8.1). On Android, run Assets > Mobile Dependency Manager > Android Resolver > Resolve after each
   change, or let Gradle fetch the artifacts: Player > Android > Publishing Settings > Custom Main Gradle Template,
   then the resolver's "Patch mainTemplate.gradle".
4. **Privacy first, then init** (in `Start` of a persistent object; `using Unity.Services.LevelPlay;`). Set the
   flags before `LevelPlay.Init`, as the docs recommend:
   - GDPR: `LevelPlayPrivacySettings.SetGDPRConsent(bool)` (9.5+). Consent collected by Google UMP or a CMP that
     supports Google Additional Consent is passed on automatically.
   - US state privacy laws (CCPA and similar): `LevelPlayPrivacySettings.SetCCPA(true)` when the user opted out of
     the sale or sharing of their personal information.
   - Child-directed users (COPPA): `LevelPlayPrivacySettings.SetCOPPA(true)`, and flag the app on the platform. Apps
     in Google Play's Families program follow the Families steps (Advertising ID access in the manifest).
   - Then register `LevelPlay.OnInitSuccess` and `LevelPlay.OnInitFailed`, and call `LevelPlay.Init(appKey)` (or
     `Init(appKey, userId)`). On failure, retry later (no network is the usual cause).
5. **Ad objects, created only after `OnInitSuccess`:**
   - Rewarded: `new LevelPlayRewardedAd(adUnitId)`; register `OnAdLoaded`, `OnAdLoadFailed`, `OnAdDisplayed`,
     `OnAdDisplayFailed`, `OnAdRewarded`, `OnAdClosed` before `LoadAd()`; show with `ShowAd()` only when
     `IsAdReady()`; grant in `OnAdRewarded` (or on the server callback), then load the next ad.
   - Interstitial: `new LevelPlayInterstitialAd(adUnitId)`, the same load / `IsAdReady()` / `ShowAd(placement)` flow.
     The static `LevelPlayInterstitialAd.IsPlacementCapped(placement)` tells whether a placement is capped.
   - Banner: `new LevelPlayBannerAd(adUnitId, config)` with `LevelPlayBannerAd.Config.Builder` (`SetSize`, for
     example `LevelPlayAdSize.CreateAdaptiveAdSize()`, and `SetPosition`), then `LoadAd()`; `DestroyAd()` when done.
   - Callbacks run on the main thread.
6. **Migrating from Advertisement Legacy:** the Game ID becomes the App Key; `Advertisement` calls become ad-unit
   objects as above; then remove `com.unity.ads` with `remove_package`.

## Build settings

- **Android:** Unity sets the floor: Android 6.0 (API level 23) on Unity 6000.0, Android 7.1 (API level 25) on
  6000.3. Read `android.minSdkVersion` and `applicationIdentifier` with
  `get_project_settings` `section:"player"` `target:"Android"`; `set_project_settings` changes them when asked.
  Re-run the Android Resolver after adding adapters.
- **iOS:** LevelPlay mediation needs iOS 13+ and Xcode 16+. A fresh install of 9.1.0+ adds the SKAdNetwork IDs of
  installed networks to `Info.plist` automatically (older versions: the Network Manager setting, or add
  `SKAdNetworkItems` by hand). If the game shows Apple's App Tracking Transparency prompt, `Info.plist` needs
  `NSUserTrackingUsageDescription`. LevelPlay 7.9.0+ ships a privacy manifest. `ios.targetOSVersion` is the
  `player` key for the minimum iOS version.
- **app-ads.txt:** host the file at the root of the developer website listed in the store, with the authorized
  sellers the Unity Monetization Dashboard lists (Setup > Organization Settings). Unity Ads requires it for banners:
  without it, banner demand drops sharply.
- A test build: `build_player` (load the `build` family) builds only the active platform, so switch to Android or
  iOS first with `manage_build_settings` `action:"switch_target"` `target:"Android"` (or `"iOS"`). The switch
  is deferred and reloads scripts: make it the last call of its own plan step.

## Verify

- **Mock ads in the Editor:** in Play mode the LevelPlay API shows mock banner, interstitial and rewarded ads, so
  the call flow and layout can be checked with `capture_screenshot` and `get_console`. They don't simulate
  latency, failures or reward logic.
- **Integration Helper:** `LevelPlay.ValidateIntegration()` logs each adapter as VERIFIED, MISSING (not installed,
  fine if intended) or NOT VERIFIED; remove the call afterwards.
- **Test suite (on a device, portrait only):** `LevelPlay.SetMetaData("is_test_suite", "enable")` before `Init`,
  then `LevelPlay.LaunchTestSuite()` after `OnInitSuccess`. It shows app info, regulation settings, each network's
  integration status, and loads and shows test ads per format. Remove it before release.
- **Per-network check:** register a test device (Settings > Test devices in the LevelPlay dashboard, with its
  advertising ID from the Integration Helper log) and choose **Test ads** to get ads from one network only.

## Pitfalls

- Creating ad objects before `OnInitSuccess`, or calling `ShowAd()` without `IsAdReady()`.
- Privacy flags set after `Init`: set them first so the first requests honor them.
- Leaving `com.unity.ads` installed next to Ads Mediation.
- One App Key for both platforms: each store listing's app has its own key and ad units.
- Turning off domain reload on Enter Play Mode with the legacy Unity Ads package (unsupported).

## Docs

`unity_docs` (the `docs` family) reads these with `url`; LevelPlay is a section of the Grow docs index.

- [Grow docs index (llms.txt)](https://docs.unity.com/en-us/grow/llms.txt)
- [Unity package integration](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/package-integration.md)
- [Advertisement Legacy in the 6000.3 package list](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe/com-unity-ads.md)
- [Migrate from Unity Ads to LevelPlay](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/migrate-from-unity-ads-to-levelplay.md)
- [9.0.0 API changes](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/9-0-0-api-changes.md)
- [Rewarded ads](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/rewarded-ad-integration-package.md)
- [Interstitial](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/interstitial-integration.md)
- [Banner and MREC](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/banner-integration.md)
- [Regulation advanced settings](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/regulation-advanced-settings.md)
- [iOS privacy settings](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/ios-privacy-settings-configurations.md)
- [Integration test suite](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/integration-test-suite.md)
- [Integration Helper](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/integration-helper.md)
- [Preview mock ads in the Editor](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/preview-mock-ads-in-editor.md)
- [app-ads.txt support](https://docs.unity.com/en-us/grow/ads/optimization/app-ads-txt.md)
- [LevelPlay API (9.6)](https://docs.unity3d.com/Packages/com.unity.services.levelplay@9.6/api/Unity.Services.LevelPlay.LevelPlay.html)
- [LevelPlayPrivacySettings API (9.6)](https://docs.unity3d.com/Packages/com.unity.services.levelplay@9.6/api/Unity.Services.LevelPlay.LevelPlayPrivacySettings.html)
