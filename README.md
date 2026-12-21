# AppsKit SDK v10 for Unity: integration guide (Android and iOS)

Banner, interstitial, rewarded, app open, native and icon ads, consent, remote config, events, revenue reporting and paywalls from a Unity game, through the same AppsKit v10 engine the native apps use.

- **Version:** `10.0.4.7`
- **Unity:** 2022.3 or newer (tested with 6000.x), Android and iOS build support installed
- **Android:** Minimum API level 26 or higher. **iOS:** 15.0 or higher, Mac with Xcode 15+ and CocoaPods

---

## 1. Get the package

Download `AppsKit-0.1.0-sdk10.0.4.7.unitypackage` from the release page:
`https://github.com/Pentabit-Labs-LLC/appskitsdk-unity/releases/latest`

Import it: *Assets > Import Package > Custom Package*. (A `.tgz` of the same content is attached to the release for *Package Manager > Add package from tarball*.)

The package already contains the Android library, the iOS frameworks and the C# API, so nothing else is downloaded for the SDK itself. Third-party libraries (Firebase, AdMob, AppLovin, ...) are fetched by the External Dependency Manager.

## 2. Setup

1. Install **External Dependency Manager for Unity** (EDM4U, `com.google.external-dependency-manager`) from OpenUPM or Google's `.unitypackage`.
2. Remove any other ads or Firebase SDK from the project (Google Mobile Ads Unity plugin, Firebase Unity SDK). The build stops with a message if one is found.

### Android

1. Player Settings > Android: Minimum API Level **26+**, Target API Level **37 or the highest your Unity allows** (the SDK's libraries need to compile against Android API 37). Tick **Custom Main Gradle Template** and **Custom Gradle Properties Template**; in the properties template keep `android.useAndroidX=true` and `android.enableJetifier=true` (Assets > External Dependency Manager > Android Resolver > Settings can patch these).
2. Put your Firebase file at `Assets/google-services.json` (same package name as the game). The plugin turns it into Android resources before each build, so you do not need the google-services Gradle plugin.
3. Assets > External Dependency Manager > Android Resolver > **Force Resolve**.
4. If the game uses Adjust, AppsFlyer or Solar Engine through the SDK, enable them in the portal JSON; the libraries are already listed in `Editor/AppsKitDependencies.xml`.

### iOS

1. Player Settings > iOS: *Target minimum iOS Version* **15.0+**; the bundle id must be the one your Firebase iOS app and your AppsKit JSON were made for.
2. Put the Firebase file at `Assets/GoogleService-Info.plist`. The build stops if it is missing or its `BUNDLE_ID` differs from the bundle id.
3. Optional `Assets/AppsKitIos.json`:
   ```json
   { "admobAppId": "ca-app-pub-XXXX~YYYY", "trackingUsageDescription": "Your text for the ATT prompt", "skAdNetworkIds": ["abc123.skadnetwork"] }
   ```
   Without `admobAppId` the build uses Google's test app id (set it before a release build).
4. The iOS post-build step also sets `CADisableMinimumFrameDurationOnPhone` to `true` in `Info.plist`. The SDK draws some ads (Pentabit native and icon ads) and its own paywalls with Compose, and Compose aborts the app on an iPhone when this key is missing. With an older package (10.0.4.6 or earlier) add the key yourself in your own post-build step.
4. Assets > External Dependency Manager > iOS Resolver: leave *Podfile Generation* and *Automatic Pod Installation* on.
5. Build for iOS, open **Unity-iPhone.xcworkspace** (not the `.xcodeproj`) in Xcode, select your team, run on a real iPhone.

If you generate your own Podfile with static linkage, pods that ship a dynamic framework must also be listed in the `Unity-iPhone` target: `pod 'AppLovinSDK'` and, when Adjust is used, `pod 'AdjustSignature'`. Without them the app closes at launch with `Library not loaded: @rpath/...`.

Remote Config keys: `AKS_V2_AND_DEV` / `AKS_V2_AND_LIVE` (Android), `AKS_V2_IOS_DEV` / `AKS_V2_IOS_LIVE` (iOS). Publish the encrypted JSON from the portal under them; the decryption key comes from the application id / bundle id.

---

## 3. Use it in code

```csharp
using Pentabit.AppsKit;

public class Boot : MonoBehaviour
{
    void Start()
    {
        AppsKit.Initialize(new InitSettings
        {
            Mode = Debug.isDebugBuild ? AdsMode.Test : AdsMode.Live,   // Test = Google test ads
            IsDebug = Debug.isDebugBuild,
            FirstScreenKey = "0_SPLASH",                                // warmed up first
        }, ok =>
        {
            if (ok) AppsKit.LoadInterstitial("2_LEVEL_END");
        });
    }
}
```

A **placement key** is a number, an underscore and a name (`2_LEVEL_END`). It must exist in your AppsKit JSON; the JSON decides whether it is enabled, how often it shows and which networks serve it. A malformed key returns `AdResult.InvalidKey`.

| Call | What it does |
|---|---|
| `AppsKit.Initialize(settings, onReady)` | Starts the SDK once, early. `onReady(true)` when ads can be requested. Safe to call again. |
| `AppsKit.LoadInterstitial(key)` | Starts loading so the next show has an ad. Safe before init finishes (queued). |
| `AppsKit.ShowInterstitial(key, done)` | Shows if allowed. `done(AdResult)` runs once. |
| `AppsKit.LoadRewarded(key, done)` | Loads the rewarded ad ahead of time; `done` (optional) gets a `LoadResult` (`Loaded`, `AlreadyCached`, `AlreadyLoading`, `NoAd`, ...). A show never starts a request: call it after init and again after every show. |
| `AppsKit.ShowRewarded(key, done)` | `AdResult.Rewarded` means the reward was earned. |
| `AppsKit.PreloadAppOpen()` / `AppsKit.ShowAppOpen(done)` | Manual app open ad. |
| `AppsKit.ShowBanner(key, BannerPosition.Top/Bottom)` / `HideBanner(key)` | Banner at the screen edge, clear of system bars. |
| `AppsKit.ShowNative(key, rect, done)` / `UpdateNative` / `HideNative` | Native ad inside a screen rectangle. `PreloadNative(key)` warms it up. |
| `AppsKit.ShowIcon(key, rect, size, animation, done)` / `UpdateIcon` / `HideIcon` | Pentabit icon ad with an optional attention animation. |
| `AppsKit.SetRemoveAds(true)` | Pro user: nothing loads or shows, every show returns `AdsDisabled`. |
| `AppsKit.State`, `AppsKit.IsReady` | Init state. |

```csharp
// Rewarded: load, then show from the load callback (or later, from your own button)
AppsKit.LoadRewarded("3_REWARD", load =>
{
    if (load == LoadResult.Loaded || load == LoadResult.AlreadyCached)
        AppsKit.ShowRewarded("3_REWARD", result => { if (result == AdResult.Rewarded) GiveCoins(100); });
});

AppsKit.ShowInterstitial("2_LEVEL_END", result =>
{
    LoadNextLevel();                            // continue the game whatever the result was
    AppsKit.LoadInterstitial("2_LEVEL_END");    // refill
});

AppsKit.ShowRewarded("3_REWARD", result =>
{
    if (result == AdResult.Rewarded) GiveCoins(100);
    else ShowMessage("No reward");              // closed early or no ad
    AppsKit.LoadRewarded("3_REWARD");           // refill
});
```

`AdResult` values: `Shown`, `Rewarded`, `NoAd`, `Throttled`, `Skipped`, `NotInitialized`, `InvalidKey`, `AdsDisabled`, `Busy`, `Failed`, `Timeout`, `Cancelled`, `InvalidRect`. The game always continues in the callback.

### More functions

The package exposes the same functions the native SDKs have: load and preload with result callbacks, `LoadAndShowInterstitial/Rewarded`, `IsAdAvailable`, `CanShow`, app-open control, consent, events (`LogScreen`, `LogClick`, `LogEvent`), click and interval status, revenue and purchase reporting, remote config state, status and debug panel, and paywall calls. A tap logged with `LogClick` is already counted; do not also call `RecordClick`.

### Consent

The SDK runs Google's consent form (UMP) at start. On iOS the tracking-permission prompt is shown before it.

---

## 4. Build and run

1. File > Build Settings > Android or iOS; tick **Development Build** for first tests.
2. Run on a real device (Android emulators without Google Play services and iOS Intel simulators are not suitable).
3. Release builds: IL2CPP, ARM64.

Logs: `adb logcat -s AppsKitUnity AKS_INIT AKS_ADS Unity` (Android); Xcode console filter `AKS` (iOS).

## 5. Common problems

| Symptom | Cause / fix |
|---|---|
| Build stops: another ads or Firebase SDK found | Remove the Google Mobile Ads Unity plugin / Firebase Unity SDK |
| Build stops: `google-services.json` / `GoogleService-Info.plist` | Put the file in `Assets/`; its package name / bundle id must equal the game's |
| Gradle `checkAarMetadata`, "requires ... Android APIs 37" | Raise Target API Level to 37; if your Unity cannot go that high, update Unity |
| `Initialize` returns false | Missing Remote Config JSON, wrong Firebase project, no internet on the first launch |
| Every show returns `NoAd` / `Skipped` | Placement not enabled in the JSON, nothing loaded yet, or consent not given |
| iOS app closes at launch, `Library not loaded` | A dynamic pod is missing from the app target (section 2, iOS) |
| iOS app aborts (SIGABRT) the first time a native, icon ad or paywall is shown; the crash stack names `PlistSanityCheck` | `CADisableMinimumFrameDurationOnPhone` is missing from `Info.plist`: use package 10.0.4.7 or later, or set the key to `true` yourself |
| Rewarded returns `NoAd` | It was not loaded first: call `LoadRewarded(key)` after init and after every show |
