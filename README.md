# Kovalee SDK for Android: releases

Compiled libraries of the Kovalee SDK for Android, served as a Maven repository. The Android counterpart of [Kovalee-iOS-SDK](https://github.com/cotyapps/Kovalee-iOS-SDK).

## Use it in an app

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://cotyapps.github.io/Kovalee-Android-SDK-Releases") {
            content { includeGroup("com.kovalee.sdk") }
        }
        // Only for kovalee-tiktok: the TikTok Business SDK is distributed through JitPack.
        maven("https://jitpack.io") { content { includeGroup("com.github.tiktok") } }
    }
}
```

`app/build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.kovalee.sdk:kovalee-sdk:0.0.2")
    implementation("com.kovalee.sdk:kovalee-remote-config:0.0.2")
    implementation("com.kovalee.sdk:kovalee-purchases:0.0.2")
    implementation("com.kovalee.sdk:kovalee-attribution:0.0.2")
    implementation("com.kovalee.sdk:kovalee-tiktok:0.0.2") // optional
    implementation("com.kovalee.sdk:kovalee-sdk-ui:0.0.2") // optional, Jetpack Compose screens
}
```

Requires minSdk 24. Published versions are the folders under `com/kovalee/sdk/kovalee-sdk/`.

The files here are pushed by the SDK's release workflow. Don't edit them by hand.
