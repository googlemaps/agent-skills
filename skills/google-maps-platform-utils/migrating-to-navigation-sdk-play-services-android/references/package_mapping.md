# Package & Class Mapping: Static NavSDK vs. Play services NavSDK

This reference maps classes, interfaces, and packages from the **Static
Navigation SDK** (`com.google.android.libraries.navigation`) to the **Navigation
SDK in Google Play services** (`com.google.android.gms.navigation`).

--------------------------------------------------------------------------------

## Package Mapping Summary

Static Navigation SDK (Fat AAR)                                 | Navigation SDK in Google Play services
:-------------------------------------------------------------- | :-------------------------------------
`com.google.android.libraries.navigation.*`                     | `com.google.android.gms.navigation.*`
`com.google.android.libraries.navigation.apiexception.*`        | `com.google.android.gms.navigation.apiexception.*`
`com.google.android.libraries.navigation.layoutcustomization.*` | `com.google.android.gms.navigation.layoutcustomization.*`

--------------------------------------------------------------------------------

## Primary API Entrypoints & Callbacks

*   **SDK Initializer**: static NavSDK has no equivalent (static AAR). Play
    services NavSDK:
    `com.google.android.gms.navigation.NavigationSdkInitializer`, the upfront
    module staging and status tracking initializer.
*   **Initialization Callback**: static NavSDK has no equivalent. Play services
    NavSDK: `NavigationSdkInitializer.InitializationCallback`, the callback
    interface for tracking preparation progress and errors.
*   **Intent Callback**: static NavSDK has no equivalent. Play services NavSDK:
    `NavigationSdkInitializer.InitializationIntentCallback`, the callback for
    retrieving the `PendingIntent` user resolution UI.
*   **API Entry Point**: `com.google.android.libraries.navigation.NavigationApi`
    becomes `com.google.android.gms.navigation.NavigationApi`, the entry point
    for acquiring `Navigator`.
*   **Ready/Error Callback**: `NavigationApi.NavigatorListener` in both, the
    callback interface for receiving `Navigator` ready/error events (identical
    contract).
*   **Terms Response Listener**: `NavigationApi.OnTermsResponseListener` in
    both; the signature remains identical.

### `NavigationApi.ErrorCode` Values

*   `NOT_AUTHORIZED` (`1`): API key is invalid or not authorized for Navigation
    API.
*   `TERMS_NOT_ACCEPTED` (`2`): User declined or has not yet accepted terms.
*   `NETWORK_ERROR` (`3`): Network error while acquiring the Navigator.
*   `LOCATION_PERMISSION_MISSING` (`4`): App lacks location permissions
    (`ACCESS_FINE_LOCATION`).
*   `PLAY_SERVICES_MODULE_NOT_AVAILABLE` (`5`): **[Play services NavSDK only]**
    Google Play services or the Navigation module is not available on device.

Module staging failures during `NavigationSdkInitializer.initialize(...)` are
reported separately via `NavigationSdkInitializer.InitializationErrorCode`.

Acquiring the `Navigator` after initialization:

**Java:**

```java
private void fetchNavigator(Activity activity) {
    NavigationApi.getNavigator(
        activity,
        new NavigationApi.NavigatorListener() {
            @Override
            public void onNavigatorReady(Navigator navigator) {
                // Navigator ready: Set destinations or start guidance
                onNavigatorInitialized(navigator);
            }

            @Override
            public void onError(@NavigationApi.ErrorCode int errorCode) {
                if (errorCode == NavigationApi.ErrorCode.PLAY_SERVICES_MODULE_NOT_AVAILABLE) {
                    // Navigation module or Google Play services is not available on device
                }
            }
        }
    );
}
```

**Kotlin:**

```kotlin
private fun fetchNavigator(activity: Activity) {
    NavigationApi.getNavigator(
        activity,
        object : NavigationApi.NavigatorListener {
            override fun onNavigatorReady(navigator: Navigator) {
                // Navigator ready: Set destinations or start guidance
                onNavigatorInitialized(navigator)
            }

            override fun onError(@NavigationApi.ErrorCode errorCode: Int) {
                if (errorCode == NavigationApi.ErrorCode.PLAY_SERVICES_MODULE_NOT_AVAILABLE) {
                    // Navigation module or Google Play services is not available on device
                }
            }
        }
    )
}
```

### API Exceptions (`com.google.android.gms.navigation.apiexception.*`)

Both static NavSDK and Play services NavSDK provide concrete `Api*Exception`
subclasses that extend standard Java runtime exceptions for API precondition
failures. When a call into Google Play services fails across the process
boundary, the Play services NavSDK also throws an unchecked `RuntimeException`
whose concrete class is not part of the public API. Don't import or name that
class (for example, `RuntimeRemoteException`); catch `RuntimeException` only
where the app can recover.

The static and Play services NavSDK exception classes share the same simple
names; only the package differs
(`com.google.android.libraries.navigation.apiexception.*` vs.
`com.google.android.gms.navigation.apiexception.*`):

*   `ApiNullPointerException` (extends `java.lang.NullPointerException`):
    passing `null` to required parameters (e.g., `setDestination(null, ...)` or
    `Simulator.setUserLocation(null)`).
*   `ApiIllegalStateException` (extends `java.lang.IllegalStateException`):
    invalid state calls (e.g. calling `initForegroundServiceManager*` or
    `getForegroundServiceManager` before `getNavigator`, or setting
    `navigationPointToken` with `position` on `Waypoint.Builder`).
*   `ApiIllegalArgumentException` (extends
    `java.lang.IllegalArgumentException`): out-of-bounds argument values (e.g.
    non-positive `speedMultiplier` on `SimulationOptions`).

--------------------------------------------------------------------------------

#### `setDestination` and `setDestinations` (`ListenableResultFuture` -> `RouteDescriptionLoadCallback`)

*   **Static NavSDK**: Returns `ListenableResultFuture<RouteStatus>`. Listeners
    are attached to the returned future via `setOnResultListener(...)`.

    ```java
    // Java
    ListenableResultFuture<Navigator.RouteStatus> future = navigator.setDestination(waypoint);
    future.setOnResultListener(new ListenableResultFuture.OnResultListener<Navigator.RouteStatus>() {
        @Override
        public void onResult(Navigator.RouteStatus status) {
            if (status == Navigator.RouteStatus.OK) {
                navigator.startGuidance();
            }
        }
    });
    ```

*   **Play services NavSDK**: `ListenableResultFuture` is removed. Methods
    accept `RouteDescriptionLoadCallback` directly as an explicit parameter
    callback:

    ```java
    // Java
    navigator.setDestination(waypoint, new RouteDescriptionLoadCallback() {
        @Override
        public void onRouteDescription(RouteDescription routeDescription) {
            if (routeDescription.getRouteStatus() == Navigator.RouteStatus.OK) {
                navigator.startGuidance();
            }
        }
    });
    ```

    ```kotlin
    // Kotlin
    navigator.setDestination(waypoint, RouteDescriptionLoadCallback { routeDescription ->
        if (routeDescription.routeStatus == Navigator.RouteStatus.OK) {
            navigator.startGuidance()
        }
    })
    ```

#### `Simulator.simulateLocationsAlongNewRoute`

The overloads returning `ListenableResultFuture<RouteStatus>` are removed. Use
the overloads that take a trailing `RouteDescriptionLoadCallback` and return
`void`:

*   `simulateLocationsAlongNewRoute(List<Waypoint>,
    RouteDescriptionLoadCallback)`
*   `simulateLocationsAlongNewRoute(List<Waypoint>, RoutingOptions,
    RouteDescriptionLoadCallback)`
*   `simulateLocationsAlongNewRoute(List<Waypoint>, RoutingOptions,
    SimulationOptions, RouteDescriptionLoadCallback)`

Simulation starts just before the callback receives `Navigator.RouteStatus.OK`;
for any other status nothing is simulated.

```java
navigator.getSimulator().simulateLocationsAlongNewRoute(
    waypoints,
    routeDescription -> {
        if (routeDescription.getRouteStatus() != Navigator.RouteStatus.OK) {
            handleRouteError(routeDescription.getRouteStatus());
        }
    });
```

#### `setAudioGuidance` (`int` flags -> `AudioGuidanceSettings`)

*   **Static NavSDK**: `Navigator.setAudioGuidance(int)` accepts a bitwise
    combination of `Navigator.AudioGuidance` flags.

    ```java
    // Java
    navigator.setAudioGuidance(
        Navigator.AudioGuidance.VOICE_ALERTS_AND_GUIDANCE
            | Navigator.AudioGuidance.BLUETOOTH_AUDIO);
    ```

*   **Play services NavSDK**: `setAudioGuidance(int)` and the
    `Navigator.AudioGuidance` constants are both removed. Use
    `setAudioGuidanceSettings(AudioGuidanceSettings)`:

    ```java
    // Java
    navigator.setAudioGuidanceSettings(
        AudioGuidanceSettings.builder()
            .setGuidanceMode(AudioGuidanceSettings.GuidanceMode.VOICE_ALERTS_AND_GUIDANCE)
            .setBluetoothAudioEnabled(true)
            .setVibrationEnabled(false)
            .build());
    ```

    Static NavSDK flag                        | Play services NavSDK equivalent when the flag is set       | Play services NavSDK equivalent when the flag is absent
    :---------------------------------------- | :--------------------------------------------------------- | :------------------------------------------------------
    `AudioGuidance.SILENT`                    | `.setGuidanceMode(GuidanceMode.SILENT)`                    | n/a (`SILENT` is the zero value)
    `AudioGuidance.VOICE_ALERTS_ONLY`         | `.setGuidanceMode(GuidanceMode.VOICE_ALERTS_ONLY)`         | n/a
    `AudioGuidance.VOICE_ALERTS_AND_GUIDANCE` | `.setGuidanceMode(GuidanceMode.VOICE_ALERTS_AND_GUIDANCE)` | n/a
    `AudioGuidance.VIBRATION`                 | `.setVibrationEnabled(true)`                               | `.setVibrationEnabled(false)`
    `AudioGuidance.BLUETOOTH_AUDIO`           | `.setBluetoothAudioEnabled(true)`                          | `.setBluetoothAudioEnabled(false)`

    Because the old API packed these into one integer, a single call often maps
    to several builder properties.

    The defaults are inverted between the two APIs. The flag bitmask was
    additive from zero, but `AudioGuidanceSettings.builder()` returns a builder
    that already has vibration enabled, `GuidanceMode.VOICE_ALERTS_AND_GUIDANCE`
    selected, Bluetooth audio enabled, and `VolumeLevel.NORMAL` set. Any flag
    the old value omitted must be turned off explicitly — omitting
    `setVibrationEnabled(false)` above would silently enable vibration that the
    original call did not request.

    `AudioGuidanceSettings` also adds `setVolumeLevel(VolumeLevel)` (`LOW`,
    `NORMAL`, `HIGH`), which the flag-based API could not express. It is
    optional; `builder()` already seeds `NORMAL`, matching the previous
    behavior.

    **Kotlin:**

    ```kotlin
    navigator.setAudioGuidanceSettings(
        AudioGuidanceSettings.builder()
            .setGuidanceMode(AudioGuidanceSettings.GuidanceMode.VOICE_ALERTS_AND_GUIDANCE)
            .setBluetoothAudioEnabled(true)
            .setVibrationEnabled(false)
            .build()
    )
    ```

    > [!IMPORTANT] Also remove any
    > `import com.google.android.gms.navigation.Navigator.AudioGuidance;`
    > statements and any `@Navigator.AudioGuidance int` parameter annotations
    > carried over from the static SDK. The annotation no longer exists, so
    > these fail compilation even where no call site remains.
    > `AudioGuidanceSettings` must not be `null`; passing `null` throws
    > `ApiNullPointerException`.

#### `ForegroundServiceManager` Initialization Order

*   **Static NavSDK**:
    `NavigationApi.initForegroundServiceManagerMessageAndIntent(...)`,
    `NavigationApi.initForegroundServiceManagerProvider(...)`, and
    `NavigationApi.getForegroundServiceManager(...)` can be called before
    `NavigationApi.getNavigator(...)` and implicitly create a `Navigator` if one
    does not yet exist.
*   **Play services NavSDK**: A `Navigator` **must** be obtained via
    `NavigationApi.getNavigator(...)` before calling any of these three methods.
    Calling them before `NavigatorListener.onNavigatorReady(Navigator)` fires
    throws `ApiIllegalStateException`. Move any `ForegroundServiceManager`
    initialization calls into (or after) `onNavigatorReady(Navigator)`.

    **Java** (calls moved into `onNavigatorReady`):

    ```java
    // BEFORE (static NavSDK - called in Application.onCreate or Activity.onCreate before getNavigator):
    // NavigationApi.initForegroundServiceManagerMessageAndIntent(
    //     application, notificationId, defaultMessage, resumeIntent);
    // NavigationApi.getNavigator(activity, navigatorListener);

    // AFTER (Play services NavSDK - called after Navigator is ready):
    NavigationApi.getNavigator(
        activity,
        new NavigationApi.NavigatorListener() {
            @Override
            public void onNavigatorReady(Navigator navigator) {
                NavigationApi.initForegroundServiceManagerMessageAndIntent(
                    activity.getApplication(), notificationId, defaultMessage, resumeIntent);
                onNavigatorInitialized(navigator);
            }

            @Override
            public void onError(@NavigationApi.ErrorCode int errorCode) {
                handleNavigatorError(errorCode);
            }
        });
    ```

    **Kotlin** (calls moved into `onNavigatorReady`):

    ```kotlin
    NavigationApi.getNavigator(
        activity,
        object : NavigationApi.NavigatorListener {
            override fun onNavigatorReady(navigator: Navigator) {
                NavigationApi.initForegroundServiceManagerMessageAndIntent(
                    activity.application,
                    notificationId,
                    defaultMessage,
                    resumeIntent
                )
                onNavigatorInitialized(navigator)
            }

            override fun onError(@NavigationApi.ErrorCode errorCode: Int) {
                handleNavigatorError(errorCode)
            }
        }
    )
    ```

--------------------------------------------------------------------------------

## UI Components & Fragments

Component               | Static NavSDK Class                                                 | Play services NavSDK Class                             | Notes
:---------------------- | :------------------------------------------------------------------ | :----------------------------------------------------- | :----
**Navigation View**     | `com.google.android.libraries.navigation.NavigationView`            | `com.google.android.gms.navigation.NavigationView`     | Standard view container for turn-by-turn navigation map.
**Navigation Fragment** | `com.google.android.libraries.navigation.SupportNavigationFragment` | `com.google.android.gms.navigation.NavigationFragment` | Fragment wrapper hosting `NavigationView`.
**Navigation Fragment** | `com.google.android.libraries.navigation.NavigationFragment`        | `com.google.android.gms.navigation.NavigationFragment` | 8.x replacement for `SupportNavigationFragment`; same rename.

Rename these class names in layout XML too (`<fragment android:name>` / `class`,
`FragmentContainerView android:name`, and view tags); XML references only fail
when the layout is inflated.

If the navigation module isn't available when `NavigationView` or
`NavigationFragment` is created, it shows an empty container; see Step 3.7 in
[SKILL.md](../SKILL.md) to register `OnNavigationModuleNotAvailableListener`.

### Layout Customization (`layoutcustomization`)

The Play services NavSDK provides the same `layoutcustomization` types as the
static NavSDK under `com.google.android.gms.navigation.layoutcustomization`,
with two differences alongside the package rename:

*   `NavigationLayoutDelegate`, set with `setLayoutDelegate(...)` on
    `NavigationView` or `NavigationFragment`.
*   `AutoHidingVerticalLayout` and `AutoHidingVerticalLayout.LayoutParams` (in
    the Play services NavSDK, `LayoutParams.isHighPriority` is `private`;
    replace direct field reads/writes in Java with `isHighPriority()` and
    `setHighPriority(boolean)`, and rename any
    `<com.google.android.libraries.navigation.layoutcustomization.AutoHidingVerticalLayout>`
    XML tags).
*   `StyleValues` (unlike the static NavSDK's compile-time constants, Play
    services NavSDK `StyleValues.*()` methods throw `ApiIllegalStateException`
    if called before the Navigation module has been loaded by `NavigationView`,
    `NavigationFragment`, or `NavigationApi.getNavigator(...)`—even after
    `NavigationSdkInitializer.onSuccess()`; call them inside
    `NavigationLayoutDelegate` callbacks such as `onEnterNavigationReady(...)`,
    not in `Activity.onCreate()` or a delegate constructor).
*   `NavigationUiParent`, `NavigationUiButton`, `UiState`,
    `NavigationReadyUiState`, and `ActiveGuidanceUiState`.

--------------------------------------------------------------------------------

## Navigation Engine & Providers

Domain                   | Static NavSDK Class                                                     | Play services NavSDK Class                                        | Notes
:----------------------- | :---------------------------------------------------------------------- | :---------------------------------------------------------------- | :----
**Navigator Engine**     | `com.google.android.libraries.navigation.Navigator`                     | `com.google.android.gms.navigation.Navigator`                     | Main navigation controller.
**Location Provider**    | `com.google.android.libraries.navigation.RoadSnappedLocationProvider`   | `com.google.android.gms.navigation.RoadSnappedLocationProvider`   | Provider for snapped location updates.
**Waypoint**             | `com.google.android.libraries.navigation.Waypoint`                      | `com.google.android.gms.navigation.Waypoint`                      | Destination or intermediate stopover point.
**Simulator**            | `com.google.android.libraries.navigation.Simulator`                     | `com.google.android.gms.navigation.Simulator`                     | Location simulation controller for testing.
**Transaction Recorder** | `com.google.android.libraries.navigation.NavigationTransactionRecorder` | `com.google.android.gms.navigation.NavigationTransactionRecorder` | Mobility transaction recorder. `TransactionException` is `com.google.android.gms.navigation.NavigationTransactionRecorder.TransactionException`.
**Route Status**         | `Navigator.RouteStatus` (Java `enum`)                                   | `@Navigator.RouteStatus int` (`@intDef` integer)                  | Status is an `int`. Convert enum `switch` statements to integer comparisons.
**Audio Guidance**       | `Navigator.setAudioGuidance(int)` with `Navigator.AudioGuidance` flags  | `Navigator.setAudioGuidanceSettings(AudioGuidanceSettings)`       | Method and flag constants removed. See the mapping table above.

--------------------------------------------------------------------------------

## Removed and Not Supported APIs

### Removed (a Play services NavSDK replacement exists)

*   **`Navigator.setAudioGuidance(int)`** and the **`Navigator.AudioGuidance`**
    flag constants: replaced by
    `setAudioGuidanceSettings(AudioGuidanceSettings)`.
*   **`Simulator.simulateLocationsAlongNewRoute(...)` returning
    `ListenableResultFuture`** (3 overloads): replaced by the overloads taking a
    trailing `RouteDescriptionLoadCallback`.
*   **`NavigationView(Context, AttributeSet, GoogleMapOptions)`** and
    **`NavigationView(Context, AttributeSet, int, GoogleMapOptions)`**: use
    `NavigationView(Context, GoogleMapOptions)` or `NavigationView(Context,
    AttributeSet[, int])`.

### Not supported yet

Static NavSDK exposed internal or experimental classes and styling options that
are not part of the public Play services NavSDK API
(`com.google.android.gms.navigation.*`) yet. Calls to these APIs will not work
currently:

*   **`DirectionsListView`**: Not supported yet in the public Play services
    NavSDK.
*   **Turn-by-turn data forwarding** and the **agentic tools API**: coming in a
    future release; see
    [Coming in a future release](#coming-in-a-future-release) below.
*   **Route token navigation**: `Navigator.setDestinationsWithToken(...)`,
    `RouteTokenExecutionDetails`, `RouteTokenResolvedParameters`, and
    `RouteDescription.getRouteTokenExecutionDetails()`. Use
    `CustomRoutesOptions.builder().setRouteToken(...)` with
    `setDestinations(...)` instead.
*   **`NavigationViewForAuto`**: coming in a future release; see
    [Coming in a future release](#coming-in-a-future-release) below.
*   **`NavigationApi.getNavigatorNoToS(Application, NavigatorListener)`**: Not
    available in the Play services NavSDK. Use
    `NavigationApi.getNavigator(activity, listener,
    TermsAndConditionsCheckOption.SKIPPED)`. If your project is allowed to skip
    the terms and conditions, only the required driver awareness dialog is
    shown; otherwise the full terms dialog is shown on the `Activity` you pass.
*   **`StylingOptions` Typeface & Text Size Customizations**: The following
    methods from static NavSDK are not supported in the Play services NavSDK:
    *   `headerInstructionsTypefacePath` / `getHeaderInstructionsTypefacePath`
    *   `headerInstructionsFirstRowTextSize` /
        `getHeaderInstructionsFirstRowTextSize`
    *   `headerInstructionsSecondRowTextSize` /
        `getHeaderInstructionsSecondRowTextSize`
    *   `headerNextStepTypefacePath` / `getHeaderNextStepTypefacePath`
    *   `headerNextStepTextSize` / `getHeaderNextStepTextSize`
    *   `headerDistanceTypefacePath` / `getHeaderDistanceTypefacePath`
    *   `headerDistanceValueTextSize` / `getHeaderDistanceValueTextSize`
    *   `headerDistanceUnitsTextSize` / `getHeaderDistanceUnitsTextSize`

Color customization options on `StylingOptions` (e.g. `*Color`) remain
supported.

*   **`followMyLocation(@CameraPerspective int, FollowMyLocationOptions)` /
    `FollowMyLocationOptions`**: Custom follow-my-location options (such as zoom
    level) are not supported in the public Play services NavSDK. Use
    `GoogleMap.followMyLocation(int)` instead.

--------------------------------------------------------------------------------

## Kotlin Nullability

The Play services NavSDK annotates parameters and return values as
`@NonNull`/`@Nullable`, whereas the standalone SDK exposed platform types. Kotlin
code that compiled before can fail after the rename:

*   **Listener methods:** `addArrivalListener`, `removeArrivalListener`,
    `addRouteChangedListener` and similar methods take non-null listeners.
    Passing a nullable field fails with `Argument type mismatch`. Use
    `arrivalListener?.let { navigator.addArrivalListener(it) }`, or keep
    listeners in non-null `val`s.
*   **`NavigationLayoutDelegate` overrides:** declare parameters as non-null
    (`newState: NavigationReadyUiState`, not `NavigationReadyUiState?`).
    Otherwise the compiler reports that the method `overrides nothing`.

--------------------------------------------------------------------------------

## Coming in a Future Release

These standalone NavSDK features aren't in the Play services NavSDK yet, but
support is planned for a future release. New APIs ship in the
`play-services-navigation` client library (see the
[Google Play services release notes](https://developers.google.com/android/guides/releases)),
and the navigation module that implements them is updated through Google Play
services (see the
[Google System Services release notes](https://support.google.com/product-documentation/answer/14343500)).
A feature is available once your app uses a client library version that
includes the API and the device has a module version that supports it.

*   **Turn-by-turn data forwarding:** every
    `Navigator.registerServiceForNavUpdates(...)` overload (including
    `(String, String, int)` and `(String, String, NavigationUpdatesOptions)`),
    `unregisterServiceForNavUpdates()`, `NavigationUpdatesOptions`, and the
    `com.google.android.libraries.mapsplatform.turnbyturn` package
    (`TurnByTurnManager`, `NavInfo`, `StepInfo`, `Maneuver`).
*   **Agentic tools API:** `com.google.android.libraries.navigation.agentic.*`
    (`ToolExecutor`, `ToolName`, `ToolResult`, `ToolExecutionCallback`,
    `ToolErrorCode`, `ToolExecutionException`, `ToolDescriptor`).
*   **Android Auto:** `NavigationViewForAuto`.

If the app uses one of these, don't rename its imports (the classes don't exist
under `com.google.android.gms.navigation`) and don't delete the feature without
asking. Explain the gap to the developer and let them choose:

1.  **Wait:** if the feature is essential (for example, a companion display
    that depends on forwarded `NavInfo`, or a voice assistant built on
    `ToolExecutor`), keep the app on the standalone NavSDK for now and migrate
    when support lands.
2.  **Migrate with the feature turned off:** keep the feature's code behind a
    small interface, a feature flag, or a build variant so it's easy to restore.
    In the Play services build, hide its UI entry points, and leave out services
    and manifest entries that only the feature needs (for example the service
    that receives forwarded navigation updates). Tell users the feature is
    temporarily unavailable rather than failing silently.

Note the choice and any disabled features in the migration summary so they're
restored once support ships.
