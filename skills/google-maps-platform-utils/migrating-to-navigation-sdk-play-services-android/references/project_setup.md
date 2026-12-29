# Project Setup Details: Gradle, Dependencies, Application ID, Permissions, and Tests

Details for Phase 1 of the migration in [SKILL.md](../SKILL.md).

## Gradle (Groovy)

```groovy
dependencies {
    // REMOVE static fat library:
    // implementation 'com.google.android.libraries.navigation:navigation:x.y.z'

    // ADD Navigation SDK in Google Play services:
    implementation 'com.google.android.gms:play-services-navigation:<version>'
    // Note: play-services-base is transitively included via Gradle POM.
}
```

Find the latest `<version>` on
[Google's Maven Repository](https://maven.google.com/web/index.html#com.google.android.gms:play-services-navigation).

### Version catalogs

If the project uses a Gradle version catalog (`gradle/libs.versions.toml`),
replace the library entry and its version key there instead of editing
`build.gradle(.kts)` directly, and update every `libs.<alias>` reference:

```toml
[versions]
playServicesNavigation = "<version>"

[libraries]
play-services-navigation = { group = "com.google.android.gms", name = "play-services-navigation", version.ref = "playServicesNavigation" }
```

```kotlin
dependencies {
    implementation(libs.play.services.navigation)
}
```

## Other dependencies

*   **Cronet:** `play-services-navigation` doesn't need Cronet. Remove
    `org.chromium.net:cronet-*` unless your app uses Cronet itself.
*   **Classes that came with the standalone AAR:** classes your code got
    transitively from the standalone SDK (for example `com.google.auto.value.*`,
    Guava or Glide) are no longer on the classpath. If a compile error points at
    one, add the library explicitly or remove the unused import.
*   **Existing `play-services-maps` exclusions:** if your build already excludes
    `play-services-maps` (for example in `configurations.all { exclude(...) }`),
    keep the exclusion. Excluding it from Places or Maps Compose doesn't make
    those libraries work, because they call standalone Maps SDK classes.
*   **API key:** keep your `com.google.android.geo.API_KEY` `<meta-data>` entry.
    The Play services NavSDK reads the same key.

## Package and application ID changes

To install the migrated app next to the original (for example, with a
`.playservices` suffix), change `applicationId` (or `applicationIdSuffix`) in
Gradle and keep `namespace` (and any `<manifest package="...">`) unchanged.
Relative component names (`android:name=".MainActivity"`) resolve against
`namespace`, so they keep working. If you change `namespace` or
`<manifest package="...">` without moving your sources, or your build writes
`applicationId` into the manifest `package`, fully qualify relative component
names in `AndroidManifest.xml` (`android:name=".MainActivity"` ->
`android:name="com.example.app.MainActivity"`); otherwise the app crashes on
launch with `ClassNotFoundException`.

Also update anything that hardcodes the old package name: `adb shell am start -n
<applicationId>/<fully.qualified.Activity>` in scripts and Gradle tasks,
UiAutomator `By.pkg(...)`, and deep links. With a suffix, the component is
`com.example.app.playservices/com.example.app.MainActivity` (the class name
doesn't change).

## Manifest permissions

`play-services-navigation` declares the location, notification, foreground
service and network permissions it needs, and Gradle merges them into your app.
Declaring them in your app's `AndroidManifest.xml` anyway is harmless (merging
the same permission twice is a no-op), and it protects builds that don't merge
library manifests (for example, some custom or non-Gradle build setups). In
those builds the permissions silently go missing: the location permission
request is denied immediately without a dialog, and apps that `finish()` when
location is denied appear to close right after launch.

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

To check, inspect the merged manifest (Android Studio's **Merged Manifest** tab,
or `app/build/intermediates/merged_manifests/`) or run
`adb shell dumpsys package <your.package> | grep -A20 "requested permissions"`
on a device.

## Tests

Rename standalone SDK classes in unit and instrumented tests too. Robolectric
shadows that target `com.google.android.libraries.navigation.*` (for example
`SupportNavigationFragment` or `NavigationApi`) must be rewritten for the
`com.google.android.gms.navigation.*` classes. Because the Play services classes
call into Google Play services, prefer faking your own wrapper interfaces over
shadowing SDK internals.
