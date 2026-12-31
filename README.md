# Kovalee SDK for Android

The Kovalee SDK for Android apps: one wrapper around the third-party tools Kovalee apps use (Amplitude, Firebase, RevenueCat, Adjust, TikTok). It is the Android counterpart of [Kovalee-iOS-SDK](https://github.com/cotyapps/Kovalee-iOS-SDK), with the same event names, user properties, keys file and API shape.

This repository holds the compiled libraries, served as a Maven repository at `https://cotyapps.github.io/Kovalee-Android-SDK-Releases`. Apps need no token to download them. The files are pushed by the SDK's release workflow: don't edit them by hand.

- [Modules](#modules)
- [Setup](#setup)
- [Usage](#usage)
- [Coming from the iOS SDK](#coming-from-the-ios-sdk)
- [Set it up with Claude or Codex](#set-it-up-with-claude-or-codex)
- [Versions](#versions)

## Modules

| Library | Needed | What it does |
|---|---|---|
| `kovalee-sdk` | Always | Events and user properties: Amplitude (with Session Replay) and Firebase Analytics |
| `kovalee-remote-config` | Always | Firebase Remote Config and A/B tests |
| `kovalee-purchases` | Always | Purchases and subscriptions with RevenueCat |
| `kovalee-attribution` | Always | Install attribution with Adjust |
| `kovalee-tiktok` | With TikTok keys | TikTok Business SDK events |
| `kovalee-sdk-ui` | For the ready-made screens | Paywall, subscription upsell, feedback form and debug console, in Jetpack Compose |

Coordinates are `com.kovalee.sdk:<library>:<version>`. Every library of an app uses the same version. Requires minSdk 24.

## Setup

1. Add the dependencies:

   ```kotlin
   dependencies {
       implementation("com.kovalee.sdk:kovalee-sdk:0.0.2")
       implementation("com.kovalee.sdk:kovalee-remote-config:0.0.2")
       implementation("com.kovalee.sdk:kovalee-purchases:0.0.2")
       implementation("com.kovalee.sdk:kovalee-attribution:0.0.2")
       implementation("com.kovalee.sdk:kovalee-tiktok:0.0.2") // when using the TikTok keys below
   }
   ```

   Add this repository to the app's `settings.gradle.kts`, with JitPack when using `kovalee-tiktok`:

   ```kotlin
   dependencyResolutionManagement {
       repositories {
           google()
           mavenCentral()
           maven("https://cotyapps.github.io/Kovalee-Android-SDK-Releases") {
               content { includeGroup("com.kovalee.sdk") }
           }
           maven("https://jitpack.io") { content { includeGroup("com.github.tiktok") } } // kovalee-tiktok
       }
   }
   ```

2. Add `KovaleeKeys.json` to `app/src/main/assets/`. The schema is the iOS one; the values are the Android ones (RevenueCat `goog_…` key, Android TikTok app id):

   ```json
   {
     "app_code": "ABC",
     "adjust": "adjust-app-token",
     "amplitude": { "prodSDKId": "…", "devSDKId": "…" },
     "revenue_cat": { "sdkId": "goog_…", "observerMode": false },
     "firebase": { "configuredInApp": false, "analyticsEnabled": true },
     "tiktok": { "appId": "com.your.app", "tiktokAppId": "…", "accessToken": "…" }
   }
   ```

   `Kovalee.initialize` checks the whole setup before starting any service. If a required module or keys file section is missing, nothing starts and it throws one error that lists every problem. TikTok is optional, as on iOS: without a `tiktok` section the module stays off even when it is linked, and its functions do nothing. A `tiktok` section without the TikTok module fails.

   In debuggable builds, an alert over the app's first screen lists the problems, so an app that catches the error can't hide them. It also warns when the SDK starts but a service stays silent: no Amplitude key for the environment, or Firebase not configured. Release builds only log.

3. For Firebase (remote config, A/B test, Firebase Analytics), add `google-services.json` and the `com.google.gms.google-services` Gradle plugin to the app.

4. Initialize in `Application.onCreate`:

   ```kotlin
   Kovalee.initialize(
       context = this,
       configuration = Configuration(environment = Configuration.Environment.PRODUCTION),
   )
   ```

   If the app has its own identifier for the current user, pass it as `userId` in the `Configuration`. Amplitude and RevenueCat then start with it instead of one read from their own storage. Pass the identifier you already use with `Kovalee.setAmplitudeUserId` and `Kovalee.setRevenueCatUserId`, and keep calling `Kovalee.setRevenueCatUserId` the first time a user gets one: RevenueCat does not link an identifier given at start to an earlier anonymous customer. Leave it out when the app has no identifier yet.

## Usage

The API hangs off the `Kovalee` object as extension functions, so call sites read like the Swift ones. Async Swift functions are `suspend` functions.

```kotlin
Kovalee.sendEvent(BasicEvent.PageView(screen = "home"))
Kovalee.sendEvent("create_list", mapOf("source" to "home"))
Kovalee.setUserProperty("gender", "female")

val variant = Kovalee.abTestValue()                       // kovalee-remote-config
val flag = Kovalee.remoteValue("new_onboarding")?.boolValue

val offering = Kovalee.fetchCurrentOffering()             // kovalee-purchases
val result = Kovalee.purchase(activity, offering!!.annual!!, source = "onboarding")
val isPremium = Kovalee.isUserPremium()
```

Links that open the app (`kovalee-attribution`): hand each one to Adjust, so a click on an Adjust link is recorded and can reattribute the user. Leave out the app's own links, such as widget and notification taps.

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    if (savedInstanceState == null) intent.data?.let { Kovalee.processDeeplink(it) }
}

override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    intent.data?.let { Kovalee.processDeeplink(it) }
}
```

Feedback sheets (`kovalee-sdk-ui`): create the coordinator with `rememberFeedbackCoordinator()` so an open sheet and a send in progress survive rotation, then place `UserFeedback(coordinator)` once at the root of the UI.

### Purchase and tracking behavior

- `purchaseSubscription` requires an exact product ID from a RevenueCat offering. A missing package returns `null`. A catalog or store error propagates to the caller.
- Upsell period triggers match the active base plan. An explicit `ProductIdentifiers` trigger can use `premium:annual` to target one plan or `premium` to target all plans of that subscription.
- A native restore sends `payment_restore_finish` once per active subscription. Lifetime entitlements still grant premium access. The paywall and upsell report a successful restore when it recovers an entitlement.
- TikTok receives `Subscribe` for paid conversions, including lifetime purchases. Trials send `StartTrial` and `Subscribe` and skip the Firebase revenue event.
- `isWebUserPremium` returns `false` on redemption or login failure and records the diagnostic for the debug console.
- `activity.checkWebUserPremium(isUserPremium = { … }, onError = { … })`, called from `onCreate`, is the counterpart of the iOS `.checkWebUserPremium` modifier: it checks the link that opened the activity and every later one (`onNewIntent`). A check in progress survives rotation, and the recreated activity gets its result.
- Purchases and restores send their outcome events even when the calling screen goes away while the Play sheet is open, as iOS does.
- With `alreadyIntegrated = true`, the first SDK launch reports `app_open` on both fresh and existing installs.
- **Ignored test purchases** (iOS 2.6.8): in the debug console, "Reset Test Purchases" lets a tester ignore their Google Play test purchases to test the paywall again as a free user. Only test purchases (`isSandbox` on the Play Store) can be ignored. `Kovalee.customerInfo()` and `Kovalee.isUserPremium()` leave ignored purchases out; apps that read RevenueCat directly use `IgnoredTestPurchases.isPremium(customerInfo)`. Apps that keep premium status in memory refresh it when `IgnoredTestPurchases.changes` emits. Buying the product again or restoring stops ignoring it, and so does the badge the paywall shows while purchases are ignored.

## Coming from the iOS SDK

The API and the events are the same. These are the differences an app has to handle:

- **Purchases take an `Activity`**, which Google Play needs to show its purchase sheet.
- **Product identifiers are RevenueCat's**: `subscriptionId:basePlanId` for Play subscriptions.
- **No ATT prompt and no SKAdNetwork.** Report the result of the app's own consent flow with `Kovalee.setAdvertisingConsentGranted(…)`.
- **A setup error doesn't stop the app.** iOS stops with a `fatalError`. Android throws from `Kovalee.initialize` before starting any service, and debuggable builds show the problems in an alert.
- **Hand opened links to the SDK** with `Kovalee.processDeeplink`, as shown above.
- **No Survicate.** The iOS `KovaleeSurvey` product has no Android library.
- **Test builds are debuggable builds.** Android has no TestFlight, so what iOS enables for TestFlight testers works in debuggable builds and on devices that made a Google Play test purchase.

## Set it up with Claude or Codex

The `kovalee-android-sdk-setup` skill walks a coding agent through the setup above in an app, then checks on a device that every service started. Install it once:

```bash
url=https://cotyapps.github.io/Kovalee-Android-SDK-Releases/skills/kovalee-android-sdk-setup/SKILL.md
for dir in ~/.claude/skills ~/.codex/skills; do
  mkdir -p "$dir/kovalee-android-sdk-setup" && curl -fsSL "$url" -o "$dir/kovalee-android-sdk-setup/SKILL.md"
done
```

Then, in the app's folder, ask "set up the Kovalee SDK in this app". Run the command again to update the skill. The skill never invents a key: it asks for the values of `KovaleeKeys.json` and for `google-services.json`.

## Versions

The published versions are the folders under [`com/kovalee/sdk/kovalee-sdk`](com/kovalee/sdk/kovalee-sdk). The latest is the one used in the snippets above.
