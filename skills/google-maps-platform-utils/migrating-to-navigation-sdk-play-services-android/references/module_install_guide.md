# Navigation SDK Initialization & Staging Guide (`NavigationSdkInitializer`)

In the **Navigation SDK in Google Play services**, upfront module staging,
network negotiation, and navigation module preparation are managed via
`NavigationSdkInitializer`.

Client applications **MUST** initialize the SDK using `NavigationSdkInitializer`
before invoking or using any of the following navigation entry points:

1.  **`NavigationApi.getNavigator(...)`**: Any overload acquiring a `Navigator`
    instance (e.g., `getNavigator(Application, listener)`,
    `getNavigator(Activity, listener)`, `getNavigator(Context, listener)`).
2.  **`NavigationView`**: Instantiating, inflating, or showing `NavigationView`
    in XML layouts or code.
3.  **`NavigationFragment`**: Instantiating, inflating, or attaching
    `NavigationFragment` (formerly `SupportNavigationFragment`).
4.  **Maps APIs (`GoogleMap`)**: Calling `.getMapAsync(...)` on `NavigationView`
    or `NavigationFragment` to access embedded map capabilities.

> [!CAUTION] Attempting to call `NavigationApi.getNavigator(...)`, inflate
> `NavigationView`/`NavigationFragment`, or request `GoogleMap` prior to
> `NavigationSdkInitializer` completing initialization fails because the Google
> Play services navigation module isn't ready yet.

--------------------------------------------------------------------------------

The Play services NavSDK architecture offers key benefits:

*   **Decoupled Engine Updates:** The turn-by-turn navigation engine is
    delivered and updated via Google Play services automatically without
    requiring client app store updates.
*   **Smaller App Footprint:** Client applications bundle a lightweight SDK
    artifact instead of a statically linked fat library.

## 1. Overview of `NavigationSdkInitializer`

`NavigationSdkInitializer` is a singleton manager
(`NavigationSdkInitializer.getInstance()`) that abstracts on-demand module
staging, initialization status tracking, and resolution intents for metered
networks or low storage.

### Key Benefits

*   **Simplified API Surface:** Replaces manual low-level module install
    boilerplate with an opinionated `initialize()` callback flow.
*   **Built-in Resolution Handling:** Provides `getInitializationIntent()` to
    handle metered network consents or insufficient storage dialogs
    automatically via Google Play services.

--------------------------------------------------------------------------------

## 2. Implementation Workflow

1.  Retrieve the singleton instance: `NavigationSdkInitializer.getInstance()`.
2.  Call `initialize(context, callback)` with a
    `NavigationSdkInitializer.InitializationCallback`.
3.  Handle callback states (the interface has two methods):
    *   `onSuccess()`: SDK is fully prepared. Proceed to call
        `NavigationApi.getNavigator(...)`.
    *   `onFailure(errorCode)`: Check error code (`METERED_NETWORK_RESTRICTED`,
        `INSUFFICIENT_STORAGE`, `MODULE_NOT_AVAILABLE`, `UNKNOWN`).
4.  On failure with user-resolvable error codes (`METERED_NETWORK_RESTRICTED` or
    `INSUFFICIENT_STORAGE`), request an initialization intent via
    `getInitializationIntent(context, callback)` and launch the returned
    `PendingIntent`. For non-user-resolvable error codes (`MODULE_NOT_AVAILABLE`
    or `UNKNOWN`), do not call `getInitializationIntent(...)`; fall back
    gracefully (or log and report the error).
5.  When the resolution activity returns (`onActivityResult` with your request
    code, or an `ActivityResultContracts.StartIntentSenderForResult` callback),
    call `initialize(...)` again once, without requesting another resolution
    intent. Don't assume the module is ready just because the resolution UI
    closed, and if the retry still fails, show a fallback instead of prompting
    again (otherwise a user who cancels sees the dialog in a loop).

--------------------------------------------------------------------------------

## 3. Code Examples

### Java

```java
package com.example.navapp;

import android.app.Activity;
import android.app.PendingIntent;
import android.content.Context;
import android.util.Log;
import androidx.annotation.NonNull;
import com.google.android.gms.navigation.NavigationApi;
import com.google.android.gms.navigation.NavigationSdkInitializer;
import com.google.android.gms.navigation.NavigationSdkInitializer.InitializationCallback;
import com.google.android.gms.navigation.NavigationSdkInitializer.InitializationErrorCode;
import com.google.android.gms.navigation.NavigationSdkInitializer.InitializationIntentCallback;
import com.google.android.gms.navigation.Navigator;

public class NavigationInitializer {
  private static final String TAG = "NavInitializer";

  public interface OnNavigationReadyListener {
    void onReady(Navigator navigator);
    void onFailure(String reason);
  }

  public static void prepareAndInitialize(
      @NonNull Activity activity,
      @NonNull OnNavigationReadyListener listener) {

    NavigationSdkInitializer initializer = NavigationSdkInitializer.getInstance();

    if (initializer.isInitialized()) {
      fetchNavigator(activity, listener);
      return;
    }

    initializer.initialize(
        activity.getApplicationContext(),
        new InitializationCallback() {
          @Override
          public void onSuccess() {
            Log.d(TAG, "SDK successfully prepared. Fetching Navigator...");
            fetchNavigator(activity, listener);
          }

          @Override
          public void onFailure(@InitializationErrorCode int errorCode) {
            Log.e(TAG, "SDK initialization failed with error code: " + errorCode);
            if (errorCode == InitializationErrorCode.METERED_NETWORK_RESTRICTED
                || errorCode == InitializationErrorCode.INSUFFICIENT_STORAGE) {
              promptUserResolution(activity, initializer, listener);
            } else {
              listener.onFailure("Initialization failed with error code: " + errorCode);
            }
          }
        });
  }

  private static void promptUserResolution(
      Activity activity,
      NavigationSdkInitializer initializer,
      OnNavigationReadyListener listener) {

    initializer.getInitializationIntent(
        activity.getApplicationContext(),
        new InitializationIntentCallback() {
          @Override
          public void onInitializationIntentReady(PendingIntent pendingIntent) {
            try {
              activity.startIntentSenderForResult(
                  pendingIntent.getIntentSender(),
                  /* requestCode= */ 9001,
                  /* fillInIntent= */ null,
                  /* flagsMask= */ 0,
                  /* flagsValues= */ 0,
                  /* extraFlags= */ 0);
            } catch (Exception e) {
              Log.e(TAG, "Failed to launch initialization intent", e);
              listener.onFailure("Failed to launch resolution UI");
            }
          }

          @Override
          public void onIntentRetrievalFailed() {
            listener.onFailure("Failed to retrieve initialization intent from Google Play services.");
          }
        });
  }

  private static void fetchNavigator(
      Activity activity,
      OnNavigationReadyListener listener) {

    NavigationApi.getNavigator(
        activity,
        new NavigationApi.NavigatorListener() {
          @Override
          public void onNavigatorReady(Navigator navigator) {
            listener.onReady(navigator);
          }

          @Override
          public void onError(@NavigationApi.ErrorCode int errorCode) {
            listener.onFailure("Navigator error code: " + errorCode);
          }
        });
  }
}
```

--------------------------------------------------------------------------------

Retry once after the resolution UI returns (request code `9001` above). Don't
call `getInitializationIntent(...)` again from this path, so a user who cancels
isn't prompted in a loop:

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
  super.onActivityResult(requestCode, resultCode, data);
  if (requestCode != 9001) {
    return;
  }
  // The user may have freed storage or canceled; check again instead of assuming success.
  NavigationSdkInitializer.getInstance().initialize(
      getApplicationContext(),
      new InitializationCallback() {
        @Override
        public void onSuccess() {
          startNavigation(); // For example, call NavigationApi.getNavigator(...).
        }

        @Override
        public void onFailure(@InitializationErrorCode int errorCode) {
          showNavigationUnavailable(errorCode); // Don't prompt again here.
        }
      });
}
```

### Kotlin

```kotlin
package com.example.navapp

import android.app.Activity
import android.app.PendingIntent
import android.content.Context
import android.util.Log
import com.google.android.gms.navigation.NavigationApi
import com.google.android.gms.navigation.NavigationSdkInitializer
import com.google.android.gms.navigation.NavigationSdkInitializer.InitializationCallback
import com.google.android.gms.navigation.NavigationSdkInitializer.InitializationErrorCode
import com.google.android.gms.navigation.NavigationSdkInitializer.InitializationIntentCallback
import com.google.android.gms.navigation.Navigator

object NavigationInitializer {
  private const val TAG = "NavInitializer"

  interface OnNavigationReadyListener {
    fun onReady(navigator: Navigator)
    fun onFailure(reason: String)
  }

  fun prepareAndInitialize(
      activity: Activity,
      listener: OnNavigationReadyListener
  ) {
    val initializer = NavigationSdkInitializer.getInstance()

    if (initializer.isInitialized) {
      fetchNavigator(activity, listener)
      return
    }

    initializer.initialize(
        activity.applicationContext,
        object : InitializationCallback {
          override fun onSuccess() {
            Log.d(TAG, "SDK successfully prepared. Fetching Navigator...")
            fetchNavigator(activity, listener)
          }

          override fun onFailure(@InitializationErrorCode errorCode: Int) {
            Log.e(TAG, "SDK initialization failed with error code: $errorCode")
            if (errorCode == InitializationErrorCode.METERED_NETWORK_RESTRICTED ||
                errorCode == InitializationErrorCode.INSUFFICIENT_STORAGE) {
              promptUserResolution(activity, initializer, listener)
            } else {
              listener.onFailure("Initialization failed with error code: $errorCode")
            }
          }
        }
    )
  }

  private fun promptUserResolution(
      activity: Activity,
      initializer: NavigationSdkInitializer,
      listener: OnNavigationReadyListener
  ) {
    initializer.getInitializationIntent(
        activity.applicationContext,
        object : InitializationIntentCallback {
          override fun onInitializationIntentReady(pendingIntent: PendingIntent) {
            try {
              activity.startIntentSenderForResult(
                  pendingIntent.intentSender,
                  /* requestCode = */ 9001,
                  /* fillInIntent = */ null,
                  /* flagsMask = */ 0,
                  /* flagsValues = */ 0,
                  /* extraFlags = */ 0
              )
            } catch (e: Exception) {
              Log.e(TAG, "Failed to launch initialization intent", e)
              listener.onFailure("Failed to launch resolution UI")
            }
          }

          override fun onIntentRetrievalFailed() {
            listener.onFailure("Failed to retrieve initialization intent from Google Play services.")
          }
        }
    )
  }

  private fun fetchNavigator(
      activity: Activity,
      listener: OnNavigationReadyListener
  ) {
    NavigationApi.getNavigator(
        activity,
        object : NavigationApi.NavigatorListener {
          override fun onNavigatorReady(navigator: Navigator) {
            listener.onReady(navigator)
          }

          override fun onError(@NavigationApi.ErrorCode errorCode: Int) {
            listener.onFailure("Navigator error code: $errorCode")
          }
        }
    )
  }
}
```

Retry once after the resolution UI returns (request code `9001` above), without
requesting another resolution intent:

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
  super.onActivityResult(requestCode, resultCode, data)
  if (requestCode != 9001) return
  // The user may have freed storage or canceled; check again instead of assuming success.
  NavigationSdkInitializer.getInstance().initialize(
      applicationContext,
      object : InitializationCallback {
        override fun onSuccess() {
          startNavigation() // For example, call NavigationApi.getNavigator(...).
        }

        override fun onFailure(@InitializationErrorCode errorCode: Int) {
          showNavigationUnavailable(errorCode) // Don't prompt again here.
        }
      }
  )
}
```

--------------------------------------------------------------------------------

## 4. Initialization Error Codes

Error Code Constant                                  | Value | Cause / Description                                                                        | Action
:--------------------------------------------------- | :---- | :----------------------------------------------------------------------------------------- | :-----
`InitializationErrorCode.UNKNOWN`                    | `1`   | Unexpected initialization error.                                                           | Log & report error (not user-resolvable).
`InitializationErrorCode.INSUFFICIENT_STORAGE`       | `2`   | Device lacks free storage for the module.                                                  | Call `getInitializationIntent()` to launch storage dialog.
`InitializationErrorCode.METERED_NETWORK_RESTRICTED` | `3`   | Download paused due to metered/cellular data settings.                                     | Call `getInitializationIntent()` to launch data consent dialog.
`InitializationErrorCode.MODULE_NOT_AVAILABLE`       | `4`   | Google Play services Navigation module is not offered, permitted, or found on this device. | Not user-resolvable; fall back gracefully and optionally retry in a later session.
