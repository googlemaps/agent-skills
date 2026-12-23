---
name: migrating-to-navigation-sdk-play-services-android
description: >-
  Migrates Java and Kotlin Android apps from the standalone Navigation SDK
  (`com.google.android.libraries.navigation`) to the Navigation SDK in Google
  Play services (`com.google.android.gms:play-services-navigation`), covering
  package mapping, upfront `NavigationSdkInitializer` setup, resolution
  intents, removed APIs, and R8/Proguard rules. Use when porting an Android
  app from the standalone NavSDK AAR to the Play services NavSDK. Don't use for
  upgrading between standalone Navigation SDK versions (for 7.x to 8.0, use
  `migrating-navsdk-7x-to-8x-android`) or for building or testing the
  Navigation SDK itself.
license: Apache-2.0
metadata:
  version: 1.0.0
---

### Overview

Use this skill when converting an existing Android application (written in
**Java** or **Kotlin**) from the **Static Navigation SDK**
(`com.google.android.libraries.navigation`) to the **Navigation SDK in Google
Play services** (`com.google.android.gms.navigation`).

--------------------------------------------------------------------------------

## 🚀 Primary Migration Orchestration Workflow

Follow this sequential checklist to migrate your application. Satisfy each
checkpoint before proceeding.

--------------------------------------------------------------------------------

### 📦 Phase 1: Dependency & Package Updates

#### Step 1.1: Gradle Dependency Update

Replace the static fat AAR artifact with the Play services NavSDK artifact in
your app-level module `build.gradle` (or `build.gradle.kts`), rather than the
root project build file.

Set `<version>` to the latest release.

**Kotlin DSL (`build.gradle.kts`)** (for Groovy `build.gradle`, see
[references/project_setup.md](references/project_setup.md#gradle-groovy)):

```kotlin
dependencies {
    // REMOVE static fat library:
    // implementation("com.google.android.libraries.navigation:navigation:x.y.z")

    // ADD Navigation SDK in Google Play services:
    implementation("com.google.android.gms:play-services-navigation:<version>")
    // Note: play-services-base is transitively included via Gradle POM.
}
```

--------------------------------------------------------------------------------

#### Step 1.2: Update Package Import Statements

Update source file imports from `com.google.android.libraries.navigation.*` to
`com.google.android.gms.navigation.*`. Read
[references/package_mapping.md](references/package_mapping.md) for full mapping
details.

*   **Package Renaming:**
    -   `com.google.android.libraries.navigation.NavigationApi` ->
        `com.google.android.gms.navigation.NavigationApi`
    -   `com.google.android.libraries.navigation.NavigationView` ->
        `com.google.android.gms.navigation.NavigationView`
    -   `com.google.android.libraries.navigation.SupportNavigationFragment` ->
        `com.google.android.gms.navigation.NavigationFragment`
    -   `com.google.android.libraries.navigation.NavigationFragment` (the 8.x
        replacement for `SupportNavigationFragment`) ->
        `com.google.android.gms.navigation.NavigationFragment`
    -   `com.google.android.libraries.navigation.Waypoint` ->
        `com.google.android.gms.navigation.Waypoint`
    -   `com.google.android.libraries.navigation.layoutcustomization.*` ->
        `com.google.android.gms.navigation.layoutcustomization.*` (see the
        `layoutcustomization` notes in
        [references/package_mapping.md](references/package_mapping.md) for
        `LayoutParams.isHighPriority()`/`setHighPriority(boolean)` and
        `StyleValues` module-load timing caveats).

*   **Layout XML:** Class names in XML are not checked at compile time and only
    fail when the layout is inflated. Rename them too:

    -   `<fragment android:name="...">` / `<fragment class="...">` and
        `<androidx.fragment.app.FragmentContainerView android:name="...">`:
        `com.google.android.libraries.navigation.SupportNavigationFragment` or
        `...libraries.navigation.NavigationFragment` ->
        `com.google.android.gms.navigation.NavigationFragment`.
    -   View tags: `<com.google.android.libraries.navigation.NavigationView>` ->
        `<com.google.android.gms.navigation.NavigationView>`, and
        `<com.google.android.libraries.navigation.layoutcustomization.AutoHidingVerticalLayout>`
        ->
        `<com.google.android.gms.navigation.layoutcustomization.AutoHidingVerticalLayout>`.
    -   Search `res/layout*/` (and any `tools:` references) for
        `com.google.android.libraries.navigation` after the rename; there should
        be no matches.

*   **Package / Application ID changes:** To install the migrated app next to
    the original, change only `applicationId` (or `applicationIdSuffix`). If
    `namespace` or the manifest `package` changes, fully qualify relative
    component names; see
    [references/project_setup.md](references/project_setup.md#application-id).

--------------------------------------------------------------------------------

#### Step 1.3: API Exception Package Updates

Both the static NavSDK and the Play services NavSDK define concrete
`Api*Exception` classes (`ApiNullPointerException`, `ApiIllegalStateException`,
`ApiIllegalArgumentException`) for API precondition failures. These extend
standard Java runtime exceptions (`NullPointerException`,
`IllegalStateException`, `IllegalArgumentException`).

When migrating to the Play services NavSDK:

*   Update package imports from
    `com.google.android.libraries.navigation.apiexception.*` to
    `com.google.android.gms.navigation.apiexception.*`.
*   Existing catch blocks handling standard Java runtime exceptions (e.g. `catch
    (NullPointerException e)`) will continue to function without modification.
*   Cross-process Play services failures throw an unchecked `RuntimeException`
    (never import or name an internal class like `RuntimeRemoteException`; see
    [references/package_mapping.md](references/package_mapping.md)).

--------------------------------------------------------------------------------

#### Step 1.4: `RouteStatus` Enum to `@intDef int` Conversion

In the static NavSDK, `Navigator.RouteStatus` was defined as a Java `enum`. In
the **Play services NavSDK**, `RouteStatus` is an `@intDef` integer constant
(`int`).

*   **Variable Types:** Change any variables, fields, or method parameters
    storing route statuses from `RouteStatus` enum type to `int` (or
    `@Navigator.RouteStatus int`).
*   **Switch Statements:** Java `switch (status)` statements expecting enum
    constants will fail compilation. Convert `switch` statements matching
    `RouteStatus` to integer `if-else` checks or integer `switch` statements
    comparing against `Navigator.RouteStatus.OK`,
    `Navigator.RouteStatus.NO_ROUTE_FOUND`,
    `Navigator.RouteStatus.WAYPOINT_ERROR`, etc.

--------------------------------------------------------------------------------

#### Step 1.5: Manifest Permissions

The static NavSDK AAR declared the permissions navigation needs, and Gradle
merged them into your app's manifest. The `play-services-navigation` library
declares the same permissions, so with Gradle they are still merged and you
don't have to change anything.

Declaring them explicitly in `AndroidManifest.xml` is harmless and protects
builds that don't merge library manifests, where a missing location permission
makes the app close right after launch. The full permission list and how to
check the merged manifest are in
[references/project_setup.md](references/project_setup.md#manifest-permissions).

--------------------------------------------------------------------------------

#### Step 1.6: Remove Libraries That Bring Their Own Maps SDK

The Play services NavSDK already includes the Maps SDK API
(`com.google.android.gms.maps.*`, including `GoogleMap`, `MapView`,
`SupportMapFragment` and `model.*`), served by the Google Play services
navigation module. Libraries that depend on the standard Maps SDK artifact
(`com.google.android.gms:play-services-maps`) add a second copy of the same
classes, which causes duplicate-class build errors or, worse, an app where the
map is served by the wrong module.

*   **Places SDK for Android** (`com.google.android.libraries.places:places`,
    including `Autocomplete` / `AutocompleteSupportFragment`) depends on the
    standard Maps SDK. Remove it from the migrated app, or replace place
    selection with another input (for example, a Place ID or a fixed
    destination), until a Play services NavSDK-compatible setup is available.
*   **Maps Compose** (`com.google.maps.android:maps-compose`) and **Maps SDK
    Utility Library** (`com.google.maps.android:android-maps-utils`) also depend
    on the standard Maps SDK. Replace Maps Compose with an `AndroidView` that
    hosts a `MapView`, and replace utility helpers you use with local code.
*   Remove any direct `play-services-maps` dependency.

Run `./gradlew :app:dependencies` and confirm `play-services-maps` no longer
appears.

--------------------------------------------------------------------------------

### 📦 Phase 2: Upfront SDK Initialization (`NavigationSdkInitializer`)

Unlike the static SDK, the Play services NavSDK requires initializing the SDK
using `NavigationSdkInitializer` to stage the dynamic module and handle network
or storage negotiations **before calling or using any of the following entry
points**:

1.  **`NavigationApi.getNavigator(...)`**: Any overload acquiring a `Navigator`
    instance (whether passing `Application`, `Activity`, or `Context`).
2.  **`NavigationView`**: Instantiating or inflating `NavigationView` in layout
    XML files or programmatically.
3.  **`NavigationFragment`**: Instantiating, inflating, or attaching
    `NavigationFragment` (formerly `SupportNavigationFragment`).
4.  **Maps APIs (`GoogleMap`)**: Accessing embedded map capabilities via
    `.getMapAsync(...)` on `NavigationView` or `NavigationFragment`.

> [!IMPORTANT] Attempting to call `NavigationApi.getNavigator(...)`, instantiate
> `NavigationView`/`NavigationFragment`, or request `GoogleMap` before
> `NavigationSdkInitializer` completes initialization will fail because the GMS
> Core dynamic module is not staged.

Read [references/module_install_guide.md](references/module_install_guide.md)
for full details.

#### Layouts that declare the view or fragment in XML

Inflation counts as instantiation. If a layout declares `NavigationView`,
`NavigationFragment` or `SupportMapFragment` in XML, call `setContentView(...)`
(or inflate that layout) only after `onSuccess()` — not in `onCreate()` before
initialization finishes. Two common patterns:

*   **Gate in each screen:** in `onCreate()`, show a lightweight layout (or
    nothing), call `initialize(...)`, and inflate the navigation layout in
    `onSuccess()`. If `isInitialized()` is already `true`, inflate directly.
*   **Gate once in a launcher screen:** initialize in a splash or launcher
    activity and only start the navigation screens after `onSuccess()`.
    Initialization is per process, so this is not enough on its own: when
    Android kills the app in the background and later restores a navigation
    screen directly, that screen is created without passing through the
    launcher. Either check `isInitialized()` in those screens and initialize
    there too, or route the restored screen back through the launcher.

Adding the view or fragment from code after `onSuccess()` (instead of declaring
it in XML) avoids the problem entirely.

The callback type is `NavigationSdkInitializer.InitializationCallback`, which
has two methods: `onSuccess()` and `onFailure(@InitializationErrorCode int)`.
`InitializationErrorCode` values are `UNKNOWN` (1), `INSUFFICIENT_STORAGE` (2),
`METERED_NETWORK_RESTRICTED` (3), and `MODULE_NOT_AVAILABLE` (4); only
`INSUFFICIENT_STORAGE` and `METERED_NETWORK_RESTRICTED` are user-resolvable via
`getInitializationIntent(...)` (`MODULE_NOT_AVAILABLE` and `UNKNOWN` are not
user-resolvable—fall back gracefully when `MODULE_NOT_AVAILABLE` is returned).

Read section 3 of
[references/module_install_guide.md](references/module_install_guide.md) for
full Java and Kotlin code (`isInitialized()`, `initialize(...)`, and launching
the `getInitializationIntent(...)` `PendingIntent`) before writing it.

--------------------------------------------------------------------------------

### 📦 Phase 3: Navigator Listener & Initialization

Implement `NavigationApi.NavigatorListener` to receive the `Navigator` instance
or initialization errors. Note that the interface contract and callback methods
(`onNavigatorReady` and `onError`) remain identical to the static Navigation
SDK.

Call `NavigationApi.getNavigator(...)` from `onSuccess()` (or when
`isInitialized()` is `true`) and handle
`NavigationApi.ErrorCode.PLAY_SERVICES_MODULE_NOT_AVAILABLE` in `onError(...)`.
Java and Kotlin examples are in
[references/package_mapping.md](references/package_mapping.md#navigationapierrorcode-values).

> [!NOTE] `NavigationApi.ErrorCode` defines `NOT_AUTHORIZED`,
> `TERMS_NOT_ACCEPTED`, `NETWORK_ERROR`, `LOCATION_PERMISSION_MISSING`, and
> `PLAY_SERVICES_MODULE_NOT_AVAILABLE`. Module staging failures during
> `NavigationSdkInitializer.initialize(...)` are reported separately through
> `InitializationErrorCode`.

#### Step 3.2: `setDestination` / `setDestinations` Route Description Load Callback

The static NavSDK returned `ListenableResultFuture<RouteStatus>` from
`setDestination(...)` and `setDestinations(...)`. In the **Play services
NavSDK**, `ListenableResultFuture` is removed. Methods accept
`RouteDescriptionLoadCallback` directly as an explicit callback parameter.

Java and Kotlin before/after examples are in
[references/package_mapping.md](references/package_mapping.md#setdestination-and-setdestinations-listenableresultfuture---routedescriptionloadcallback).

#### Step 3.3: `Simulator.simulateLocationsAlongNewRoute` Callback Overloads

The static NavSDK `Simulator.simulateLocationsAlongNewRoute(...)` overloads
returned `ListenableResultFuture<RouteStatus>`. In the **Play services NavSDK**,
these overloads are removed. Use the overloads that take a trailing
`RouteDescriptionLoadCallback` and return `void`:

Simulation starts only when the callback receives `Navigator.RouteStatus.OK`.
The three overloads and a Java example are in
[references/package_mapping.md](references/package_mapping.md#simulator-simulatelocationsalongnewroute).

#### Step 3.4: `setAudioGuidance(int)` Removed — Use `setAudioGuidanceSettings(...)`

The static NavSDK configured audio through `Navigator.setAudioGuidance(int)`,
taking a bitwise combination of `Navigator.AudioGuidance` flags. **Neither the
method nor the `Navigator.AudioGuidance` flag constants exist in the Play
services NavSDK.** Replace every call with
`setAudioGuidanceSettings(AudioGuidanceSettings)`, which expresses the same
configuration as named, type-safe builder properties.

Map the old flags as follows:

Static NavSDK flag                        | Play services NavSDK equivalent when the flag is set       | Play services NavSDK equivalent when the flag is absent
:---------------------------------------- | :--------------------------------------------------------- | :------------------------------------------------------
`AudioGuidance.SILENT`                    | `.setGuidanceMode(GuidanceMode.SILENT)`                    | n/a (`SILENT` is the zero value)
`AudioGuidance.VOICE_ALERTS_ONLY`         | `.setGuidanceMode(GuidanceMode.VOICE_ALERTS_ONLY)`         | n/a
`AudioGuidance.VOICE_ALERTS_AND_GUIDANCE` | `.setGuidanceMode(GuidanceMode.VOICE_ALERTS_AND_GUIDANCE)` | n/a
`AudioGuidance.VIBRATION`                 | `.setVibrationEnabled(true)`                               | `.setVibrationEnabled(false)`
`AudioGuidance.BLUETOOTH_AUDIO`           | `.setBluetoothAudioEnabled(true)`                          | `.setBluetoothAudioEnabled(false)`

Because the old API packed these into one integer, a single call frequently maps
to several builder properties.

> [!WARNING] The two APIs have opposite defaults. The static flag API was
> **additive from zero** — an unset flag meant "off". `AudioGuidanceSettings
> .builder()` is **subtractive from everything-on**: it returns a builder
> pre-seeded with vibration enabled, `GuidanceMode.VOICE_ALERTS_AND_GUIDANCE`,
> Bluetooth audio enabled, and `VolumeLevel.NORMAL`. A faithful migration must
> therefore *explicitly disable* whatever the old bitmask omitted. For example,
> `AudioGuidance.SILENT` (no flags set) becomes
> `.setGuidanceMode(GuidanceMode.SILENT).setVibrationEnabled(false).setBluetoothAudioEnabled(false)`
> — `.setGuidanceMode(GuidanceMode.SILENT)` alone still vibrates and still
> routes to Bluetooth.

Before/after Java and Kotlin examples, the optional `setVolumeLevel(...)`, and
the compile errors left by leftover `Navigator.AudioGuidance` imports or
annotations are in
[references/package_mapping.md](references/package_mapping.md#setaudioguidance-int-flags---audioguidancesettings).

#### Step 3.5: Initialize `ForegroundServiceManager` Only After `Navigator` Is Ready

In the static NavSDK,
`NavigationApi.initForegroundServiceManagerMessageAndIntent(...)`,
`NavigationApi.initForegroundServiceManagerProvider(...)`, and
`NavigationApi.getForegroundServiceManager(...)` could be called before
`NavigationApi.getNavigator(...)` (for example, inside `Application.onCreate()`
or `Activity.onCreate()`) and would implicitly create a `Navigator` if needed.

In the **Play services NavSDK**, a `Navigator` **must** be obtained via
`NavigationApi.getNavigator(...)` before calling any of these three methods.
Calling them before `NavigatorListener.onNavigatorReady(Navigator)` has fired
throws `ApiIllegalStateException`.

Move any `initForegroundServiceManager*` or `getForegroundServiceManager` calls
so they execute inside (or after) `NavigatorListener.onNavigatorReady(...)`:

Java and Kotlin examples are in
[references/package_mapping.md](references/package_mapping.md#foregroundservicemanager-initialization-order).

#### Step 3.6: Remove Usages of Removed or Unsupported APIs

The following public static NavSDK APIs have no Play services NavSDK equivalent.
Code that references them fails compilation and must be removed or rewritten:

*   **Route tokens:** `Navigator.setDestinationsWithToken(...)` (both
    overloads), `RouteTokenExecutionDetails`, `RouteTokenResolvedParameters`,
    and `RouteDescription.getRouteTokenExecutionDetails()`. To navigate a
    pre-computed route, pass the token via
    `CustomRoutesOptions.builder().setRouteToken(token)` to
    `setDestinations(destinations, customRoutesOptions, callback)`.
*   **Navigation updates options:** `NavigationUpdatesOptions` and
    `Navigator.registerServiceForNavUpdates(String, String,
    NavigationUpdatesOptions)`.
*   **`NavigationView` constructors:** `NavigationView(Context, AttributeSet,
    GoogleMapOptions)` and `NavigationView(Context, AttributeSet, int,
    GoogleMapOptions)`. Use `NavigationView(Context, GoogleMapOptions)` for
    programmatic map options, or `NavigationView(Context, AttributeSet[, int])`
    for XML attributes.
*   **`StylingOptions` header text size / typeface methods:** See
    [references/package_mapping.md](references/package_mapping.md). Color
    options remain supported.
*   **`NavigationApi.getNavigatorNoToS(Application, NavigatorListener)`:**
    Replaced by `NavigationApi.getNavigator(activity, listener,
    TermsAndConditionsCheckOption.SKIPPED)` from a visible `Activity` (so driver
    awareness/terms dialogs can show); see
    [references/package_mapping.md](references/package_mapping.md).

#### Step 3.7: Handle a Missing Navigation Module in `NavigationView` / `NavigationFragment`

If the Google Play services navigation module isn't available when a
`NavigationView` or `NavigationFragment` is created (for example, because the
view was inflated before `NavigationSdkInitializer` reported `onSuccess()`), the
component shows an empty container and no error message. Register
`OnNavigationModuleNotAvailableListener` to detect this and show your own
fallback UI or retry initialization:

```java
navigationView.addOnNavigationModuleNotAvailableListener(
    () -> showNavigationUnavailable());
```

```kotlin
navigationFragment.addOnNavigationModuleNotAvailableListener {
    showNavigationUnavailable()
}
```

Call `addOnNavigationModuleNotAvailableListener(...)` and
`removeOnNavigationModuleNotAvailableListener(...)` on the main thread. The
callback also runs on the main thread; show a fallback UI (such as hiding the
empty view and displaying an error message) rather than only logging, so the
user isn't left with a blank screen.

If you retry `NavigationSdkInitializer.initialize(...)` from this callback, the
existing `NavigationView` or `NavigationFragment` stays empty even after
`onSuccess()`: it only connects to the module during its own lifecycle callbacks
(`onCreate`, `onStart`, `onResume`). In `onSuccess()`, recreate the view or
fragment (for example, inflate the layout again, replace the fragment, or call
`Activity.recreate()`) instead of expecting the existing one to recover.

--------------------------------------------------------------------------------

### 📦 Phase 4: Proguard / R8 Configuration

No manual Proguard configuration is required for standard Gradle builds. AGP
(Android Gradle Plugin) automatically merges consumer Proguard/R8 rules exported
by the `play-services-navigation` AAR artifact into your application build when
`minifyEnabled = true`.

--------------------------------------------------------------------------------

## 🔍 Migration Verification Checklist

-   [ ] **Dependencies:** Replaced static fat AAR with
    `play-services-navigation` in Gradle, and removed libraries that depend on
    `play-services-maps` (Places SDK, Maps Compose, Maps SDK Utility Library).
-   [ ] **Imports:** All source files updated to
    `com.google.android.gms.navigation.*`.
-   [ ] **Layout XML:** No `com.google.android.libraries.navigation` class names
    remain in layouts; relative manifest component names are fully qualified if
    `namespace` or `<manifest package="...">` changed.
-   [ ] **Permissions:** The location, notification and network permissions are
    present in the merged manifest (Step 1.5).
-   [ ] **SDK Initialization:** Added
    `NavigationSdkInitializer.getInstance().initialize(...)` with a
    `NavigationSdkInitializer.InitializationCallback` (`onSuccess` and
    `onFailure` only) before fetching `Navigator`, and before inflating any
    layout that declares `NavigationView`, `NavigationFragment` or
    `SupportMapFragment`.
-   [ ] **Resolution Intent Handling:** Handled `METERED_NETWORK_RESTRICTED` &
    `INSUFFICIENT_STORAGE` via `getInitializationIntent(...)` and
    `onInitializationIntentReady(...)`; non-user-resolvable codes
    (`MODULE_NOT_AVAILABLE` and `UNKNOWN`) fall back gracefully or are
    logged/reported.
-   [ ] **Route Status:** `RouteStatus` enum usages converted to `int`
    comparisons, and `setDestination(s)` / `simulateLocationsAlongNewRoute` use
    `RouteDescriptionLoadCallback`.
-   [ ] **Audio Guidance:** All `setAudioGuidance(int)` calls replaced with
    `setAudioGuidanceSettings(...)`, and all `Navigator.AudioGuidance` imports
    and annotations removed.
-   [ ] **ForegroundServiceManager Order:** Moved any
    `initForegroundServiceManagerMessageAndIntent(...)`,
    `initForegroundServiceManagerProvider(...)`, or
    `getForegroundServiceManager(...)` calls to run inside or after
    `NavigatorListener.onNavigatorReady(Navigator)`.
-   [ ] **Removed / Unsupported APIs:** No remaining references to the APIs
    listed in Step 3.6 (route tokens, `NavigationUpdatesOptions`, removed
    constructors, `StylingOptions` header methods, `getNavigatorNoToS`) or to
    `RuntimeRemoteException` (Step 1.3).
-   [ ] **Missing module handling:** Screens that host `NavigationView` or
    `NavigationFragment` register `OnNavigationModuleNotAvailableListener` and
    show a fallback instead of an empty container (Step 3.7).
-   [ ] **Build & Proguard:** App compiles cleanly in debug & release variants.
-   [ ] **On-device check:** On a device with Google Play services, the app
    launches, initializes and shows a map. To confirm the map and navigation are
    served by the Google Play services navigation module, look for this in
    logcat: `DynamiteModule: Selected remote version of
    com.google.android.gms.navigation_dynamite`. (The Maps SDK log line
    `maps renderer version(maps_core)` is only a version label and doesn't
    identify the module.)
