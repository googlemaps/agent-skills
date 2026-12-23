# Project Setup Details: Gradle, Application ID, and Manifest Permissions

Details for Phase 1 of the migration in [SKILL.md](../SKILL.md).

## Gradle (Groovy) {#gradle-groovy}

```groovy
dependencies {
    // REMOVE static fat library:
    // implementation 'com.google.android.libraries.navigation:navigation:x.y.z'

    // ADD Navigation SDK in Google Play services:
    implementation 'com.google.android.gms:play-services-navigation:<version>'
    // Note: play-services-base is transitively included via Gradle POM.
}
```

## Package and application ID changes {#application-id}

To install the migrated app next to the original (for example, with a
`.thinclient` suffix), change `applicationId` (or `applicationIdSuffix`) in
Gradle and keep `namespace` (and any `<manifest package="...">`) unchanged.
Relative component names (`android:name=".MainActivity"`) resolve against
`namespace`, so they keep working. If you change `namespace` or
`<manifest package="...">` without moving your sources, or your build writes
`applicationId` into the manifest `package`, fully qualify relative component
names in `AndroidManifest.xml` (`android:name=".MainActivity"` ->
`android:name="com.example.app.MainActivity"`); otherwise the app crashes on
launch with `ClassNotFoundException`.

## Manifest permissions {#manifest-permissions}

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
