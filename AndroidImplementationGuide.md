# Janus SDK 
## Android Implementation Guide

### Installation

Add the JanusSDK Maven repository where your project declares its repositories. Projects created by Android Studio declare them in `settings.gradle.kts`, under `dependencyResolutionManagement`, and fail the build if a build file adds one:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://ethyca.github.io/janus-sdk-android")
        }
    }
}
```

Older projects that declare repositories in the root `build.gradle.kts` add it under `allprojects { repositories { ... } }` there instead.

#### Gradle (Kotlin DSL)

Add the JanusSDK dependency to your app's `build.gradle.kts` file:

```kotlin
dependencies {
    implementation("com.ethyca.janussdk:android:1.7.0")
}
```

If you are using a `libs.versions.toml` file, add the following entry:

```toml
[libraries]
janus-sdk = { module = "com.ethyca.janussdk:android", version = "1.7.0" }
```

Then in your `build.gradle.kts`:

```kotlin
dependencies {
    implementation(libs.janus.sdk)
}
```

#### Gradle (Groovy)

```groovy
dependencies {
    implementation 'com.ethyca.janussdk:android:1.7.0'
}
```

#### Code shrinking (R8 / ProGuard)

Release builds that shrink code with R8 need no extra rules: the SDK includes its own.

### Custom Logging

The Janus SDK supports custom logging implementations through the `JanusLogger` interface. This is useful for debugging, monitoring, and integrating with your app's existing logging infrastructure.

#### JanusLogger Interface

```kotlin
interface JanusLogger {
    fun log(
        message: String,
        level: LogLevel = LogLevel.INFO,
        metadata: Map<String, String>? = null,
        error: Throwable? = null
    )
}

enum class LogLevel {
    VERBOSE, DEBUG, INFO, WARNING, ERROR
}
```

For example:

```kotlin
class MyCustomJanusLogger : JanusLogger {
    override fun log(message: String, level: LogLevel, metadata: Map<String, String>?, error: Throwable?) {
        Log.println(Log.INFO, "Janus", "[$level] $message")
    }
}
```

#### Setting a Custom Logger

If you have implemented your own custom logger implementation, be sure to call setLogger() prior to initialize() in order to receive logs that occur during the initialization of the SDK.

```kotlin
// Set custom logger BEFORE initializing Janus
val myCustomLogger = MyCustomJanusLogger()
Janus.setLogger(myCustomLogger)

// Now initialize Janus - logs during initialization will use your custom logger
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")
    .propertyId("FDS-A0B1C2")
    .build()
    
Janus.initialize(this, config) { success, error ->
    // Handle initialization result
}
```

### Initialization

📌 Initialize the SDK in your Application class or first Activity

Before using Janus, initialize it with a reference to an Activity. Janus must be fully initialized before any of its functions are available for use. All code that interacts with Janus should wait for the callback from `initialize()` to execute.

> **IMPORTANT:** Janus requires an Activity reference (not just a Context) for initialization. This is the activity that will be used to show the privacy experience when needed.

The `initialize()` callback can run on a background thread. Switch to the main thread (for example with `runOnUiThread`) before you touch views from it.

In addition, most of the errors from initialization will come back on this callback as an error event (see `JanusError` in the main documentation). Errors should be handled gracefully (i.e., if the region could not be determined, presenting a region selector to the user) and `initialize()` should be called again with new configuration data.

### Error Handling

The SDK provides specific error types through the `JanusError` enum that help you understand what went wrong during initialization. Handling these errors appropriately is crucial for a good user experience. For example:

- If `noRegionProvided` occurs, show a region selector to the user and reinitialize
- For `networkError`, provide a retry option
- With `invalidConfiguration`, check your configuration values for correctness

Here's a complete example of initialization with proper error handling:

```kotlin
import android.app.Activity
import com.ethyca.janussdk.android.Janus
import com.ethyca.janussdk.android.JanusConfiguration
import com.ethyca.janussdk.android.JanusError

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        // Initialize Janus in your first activity
        initializeJanus(this)
    }
    
    private fun initializeJanus(activity: Activity) {
        // Configure Janus
        val config = JanusConfiguration.Builder()
            .apiHost("https://privacy-plus.yourhost.com")
            .privacyCenterHost("https://privacy-center.yourhost.com")
            .propertyId("FDS-A0B1C2")
            .ipLocation(true)
            .region("US-CA")
            .fidesEvents(true)
            .autoShowExperience(true)
            .consentFlagType(ConsentFlagType.BOOLEAN)
            .consentNonApplicableFlagMode(ConsentNonApplicableFlagMode.OMIT)
            .build()
        
        // Initialize Janus with the activity reference
        Janus.initialize(activity, config) { success, error ->
            if (success) {
                // ✅ Initialization complete, Janus is now ready to use
                // If shouldShowExperience is true, privacy experience will automatically show
            } else if (error is JanusError) {
                // Handle specific error types
                when (error) {
                    is JanusError.NoRegionProvided -> {
                        // Show region selector to user, then reinitialize with selected region
                        presentRegionSelector { selectedRegion ->
                            val newConfig = JanusConfiguration.Builder()
                                .apiHost(config.apiHost)
                                .privacyCenterHost(config.privacyCenterHost)
                                .propertyId(config.propertyId)
                                .ipLocation(false)
                                .region(selectedRegion)
                                .fidesEvents(config.fidesEvents)
                                .autoShowExperience(config.autoShowExperience)
                                .consentFlagType(config.consentFlagType)
                                .consentNonApplicableFlagMode(config.consentNonApplicableFlagMode)
                                .build()
                            Janus.initialize(activity, newConfig) { /* handle result */ }
                        }
                    }
                    is JanusError.NetworkError -> {
                        // Show network error and retry option
                        presentNetworkError(error.cause) {
                            Janus.initialize(activity, config) { /* handle result */ }
                        }
                    }
                    is JanusError.InvalidConfiguration -> {
                        // Log the error and check configuration values
                        Log.e("Janus", "Invalid configuration provided: $config")
                    }
                    is JanusError.ApiError -> {
                        // Handle API-specific errors
                        Log.e("Janus", "API error occurred: ${error.message}")
                    }
                    is JanusError.InvalidRegion -> {
                        // Handle invalid region code
                        Log.e("Janus", "Invalid region code provided: ${config.region}")
                    }
                    is JanusError.InvalidExperience -> {
                        // Handle missing or invalid experience data
                        Log.e("Janus", "Invalid or missing privacy experience data")
                    }
                    else -> {
                        // Generic error handling
                        Log.e("Janus", "An unexpected error occurred: ${error.message}")
                    }
                }
            }
        }
    }
    
    // Example UI helper methods (not part of JanusSDK)
    private fun presentRegionSelector(callback: (String) -> Unit) {
        // Your implementation to present a region selector UI
    }
    
    private fun presentNetworkError(error: Throwable?, retryCallback: () -> Unit) {
        // Your implementation to present a network error UI with retry
    }
}
```

> Note: The `presentRegionSelector` and `presentNetworkError` functions in the example above are placeholders for your app's UI components and are not part of the JanusSDK.

📌 Sample Configuration

```kotlin
// Configure Janus with required credentials and settings
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")             // 🌎 Consent API base URL: your Privacy Center URL (REQUIRED)
    .privacyCenterHost("https://privacy-center.yourhost.com") // 🏢 Privacy Center URL for the TCF experience (default: apiHost)
    .propertyId("FDS-A0B1C2")                                 // 🏢 Property identifier for this app
    .ipLocation(true)                                         // 📍 Use IP-based geolocation (default true)
    .region("US-CA")                                          // 🌎 Provide if geolocation is false or fails
    .fidesEvents(true)                                        // 🔄 Map JanusEvents to FidesJS events in WebViews (default true)
    .autoShowExperience(true)                                 // 🚀 Automatically show privacy experience after initialization (default true)
    .saveUserPreferencesToFides(true)                         // 💾 Save user preferences to Fides via privacy-preferences API (default true)
    .saveNoticesServedToFides(true)                           // 💾 Save notices served to Fides via notices-served API (default true)
    .consentFlagType(ConsentFlagType.BOOLEAN)                 // 🎯 Format for consent values (default boolean)
    .consentNonApplicableFlagMode(ConsentNonApplicableFlagMode.OMIT)  // 🔄 Handle non-applicable notices (default omit)
    .enableBannerMode(true)                                   // 🪧 Show banner_and_modal experiences as a compact banner first (default false)
    .enableAgeSignal(false)                                   // 🧒 Read the age bracket from Google Play Age Signals during init (default false)
    .ageBracket(null)                                         // 🧒 Age bracket your app already knows; wins over Play Age Signals (default null)
    .disabledNotices(null)                                    // 🔒 Notice keys to lock in the consent screens (default null)
    .build()

// Initialize with an Activity reference
Janus.initialize(yourActivity, config) { success, error ->
    // Handle initialization result
}
```

`apiHost` is the base URL of the consent API Janus calls: it fetches the experience, saves preferences and records notices served under its `/api/v1/` path. Use your Privacy Center URL, which serves that API without authentication; an API host that requires authentication makes initialization fail with a 401 or 403. `privacyCenterHost` is where Janus loads the TCF experience from, the Privacy Center's `/embedded-consent.html` page. When it's empty, Janus loads it from `apiHost` instead, so with `apiHost` set to your Privacy Center URL you can leave `privacyCenterHost` out. Set it when `apiHost` points at another host: a TCF host that doesn't serve the Privacy Center page makes the experience close with `load_failed`.

### Display Privacy Notice

📌 Subscribe to Consent Events

```kotlin
val listenerId = Janus.addConsentEventListener { event ->
    // ✅ Handle consent event by event.type
    // additional properties may be available on event.detail
}

// ✅ Remove the event listener when no longer needed
Janus.removeConsentEventListener(listenerId)
```

`experienceClosed` carries `closeMethod`. A TCF experience that never becomes usable closes with `load_failed` (the page failed to load, or loaded without fides.js; the page comes from `privacyCenterHost`, or from `apiHost` when `privacyCenterHost` is empty, and that host must serve the Privacy Center) or `load_timeout` (nothing settled the load within 30 seconds), and the SDK logs the URL at error level.

📌 Show the Privacy Notice

```kotlin
// Example of conditionally showing a button based on hasExperience
// In a Fragment or Activity:
if (Janus.hasExperience) {
    privacyButton.visibility = View.VISIBLE
    privacyButton.setOnClickListener {
        Janus.showExperience(this) // 'this' is your Activity
    }
} else {
    privacyButton.visibility = View.GONE
}

// The showExperience method already checks hasExperience internally,
// so you don't need to check it again before calling the method:
fun showPrivacySettings() {
    Janus.showExperience(this) // 'this' should be your Activity
}
```

### Check Consent Status

```kotlin
// Get a single consent value
val analyticsConsent = Janus.consent["analytics"] ?: false

// Get all the user's consent choices
val consent = Janus.consent

// The IAB GPP keys Janus writes in a US notice experience with GPP enabled
val gppValues = Janus.iabGPPValues

// Get Fides string in format TC_STRING,AC_STRING,GPP_STRING,NC_STRING
// TC_STRING: IAB TCF string, AC_STRING: Google Additional Consent, 
// GPP_STRING: IAB GPP string, NC_STRING: Base64 Notice Consent preferences
val fidesString = Janus.fidesString
```

In a US notice experience with GPP enabled, the GPP part of `fidesString` and the `IABGPP_*` keys are written just after the choices are stored: usually within a few milliseconds, and up to about a second for the first encode after launch. See [Global Privacy Platform (GPP)](#global-privacy-platform-gpp).

### Programmatic Consent Updates

Use `setConsent()` to write consent values directly to the SDK from native code — without showing the privacy experience UI. This is intended for two scenarios:

1. **Bidirectional WebView sync** — your app hosts a FidesJS page in a custom `WebView` and needs to push web-originated consent into native storage via a JS bridge.
2. **Legacy consent migration** — users already consented through an older flow; carry their choice into the SDK so they aren't re-prompted. They aren't prompted again only when `values` holds a value for every notice in the experience, notice-only ones included: while any notice has no stored value, `shouldShowExperience` stays true and the experience shows once more, with the carried-over choices preselected. Call `setConsent()` after `initialize` completes and before the experience shows, with `autoShowExperience` turned off. `setConsent()` only saves to Fides when an experience is loaded, so a call made before then stores consent on the device and never sends it to Fides. Pass the external provider consent method so Fides records the consent as carried over.

```kotlin
// Minimal call — local persist only, no server sync
Janus.setConsent(values = mapOf("analytics" to true, "marketing" to false))

// With a fides string (e.g. from a FidesJS FidesUpdated event)
Janus.setConsent(
    values = mapOf("analytics" to true),
    fidesString = "CPz4OMAP...",
    consentMethod = ConsentMethod.FIDES_JS_UPDATE
)

// With server sync — requires an experience to be loaded
// Silently no-ops the network call if no experience is available
Janus.setConsent(
    values = mapOf("analytics" to true),
    consentMethod = ConsentMethod.SAVE,
    saveToFides = true
)

// Migrating consent recorded before Janus. Call after initialize completes: the Fides save needs a loaded experience
// The method lets Fides tell it apart from a choice made in the experience
Janus.setConsent(
    values = mapOf("data_sales_and_sharing" to false),
    consentMethod = ConsentMethod.EXTERNAL_PROVIDER,
    saveToFides = true
)
```

A `JanusEvent` (`EXPERIENCE_SELECTION_UPDATED`) is fired to all registered listeners after consent is written, identical to the event fired when a user submits the privacy experience UI.

`setConsent()` returns once the choices are stored. In a US notice experience with GPP enabled, the `IABGPP_*` keys follow shortly after, announced by `GPP_KEYS_UPDATED`: when `setConsent()` returns they are absent (Janus removes them when the choices change), or already the new ones if the write finished first. Read them on `GPP_KEYS_UPDATED`. `setConsent()` never decodes a GPP string: to set the choices from one, use [`applyConsentString`](#apply-a-consent-string-from-another-source).

`clearConsent()` resets all stored consent values and optionally clears metadata timestamps:

```kotlin
Janus.clearConsent()                       // clear values, keep timestamps
Janus.clearConsent(clearMetadata = true)   // clear everything
```

### External User ID

Use `setExternalId()` to attach your application's own user identifier (e.g. an Auth0 `sub` or database UUID) to every consent and notices-served request the SDK sends to Fides. Fides stores this on the `BrowserIdentity` of each request, letting it link consent records to a known user — which enables DSR (data subject request) correlation and consent merging across a user's devices.

Call it after the user logs in. Pass `null` to clear the identifier on logout. The value is held in memory for the lifetime of the SDK and applied to all *subsequent* API calls; it does not retroactively update records already sent.

```kotlin
// After login — associate consent with your app's user ID
Janus.setExternalId("auth0|abc123")

// On logout — stop associating consent with the user
Janus.setExternalId(null)
```

### Sync Consent on Login

With `consentSync` on, Janus keeps a signed-in person's notice choices the same across their devices and the web, the same way FidesJS does with `fides_consent_sync`. It is off by default, and with it off Janus behaves as before.

```kotlin
val config = JanusConfiguration(
    apiHost = "https://privacy.example.com",
    propertyId = "FDS-EXAMPLE",
    consentSync = true
)
```

When the person signs in, pass their ID and, if your backend has one, the `fides_string` it read for them from Fides' `current-privacy-preferences`:

```kotlin
Janus.setExternalId("user-123", fidesString = stringFromYourBackend)
```

The first call that links the device to that ID does two things. First, it sends the choices made on this device before sign-in, with the time they were made, so Fides keeps the newest choice for each notice. Second, it applies the choices in the string on this device only. Where the device and the string disagree, the opt-out wins, because the string carries no times. The age-signal gates still apply, so a string can opt a protected minor out but never in.

Later calls with the same ID ignore the string, so a string read before a recent save can't undo it. Call `setExternalId` again on each launch, because the ID is held in memory. If no experience is loaded yet, for example because `initialize` hasn't finished, the link runs once one loads.

On sign-out, call `clearIdentity()`. It clears the stored consent and gives the device a new device ID, so the next person starts fresh. Signing in as a different person does the same before linking. Managed web views that are open start again too, with no consent and a new device ID. Janus also overwrites the `fides_consent` cookie for the TCF screen's host with a fresh one. Android can't list cookies, so a cookie at another host stays until a managed web view loads it; Janus then resets that page instead of taking in the previous person's consent. With sync on, `setExternalId(null)` also calls `clearIdentity()` when an ID is linked, and does nothing otherwise, so it is safe to call on every launch.

If your app shows FidesJS in web views of its own and seeds them with Janus's device ID, also give the page `Janus.linkedExternalId` as its `external_id`. It is null when sync is off or nothing is linked.

```kotlin
Janus.clearIdentity()
```

### Lock a Notice

Lock a notice when your app decides its value, for example for an account type that must stay opted out of data sales. The person sees the toggle greyed out, and every button, Accept All and Reject All included, leaves the notice as it is.

**Opt the person out, then lock the notice.** Locking alone doesn't opt anyone out: it only freezes the current value, so a notice that is on by default would be locked on.

After `initialize` completes, and before you show the consent screen:

```kotlin
// 1. Link the account, if you use one
Janus.setExternalId("user-123", fidesString = stringFromYourBackend)

// 2. Opt the person out, unless they already are
if (Janus.consent["data_sales_and_sharing"] != false) {
    Janus.setConsent(
        values = mapOf("data_sales_and_sharing" to false),
        consentMethod = ConsentMethod.EXTERNAL_PROVIDER,
        saveToFides = true
    )
}

// 3. Lock the notice
Janus.setDisabledNotices(listOf("data_sales_and_sharing"))
```

**Two rules**

1. **Keep this order.** Linking a different account clears the opt-out and the lock, so link first.
2. **Do it on every launch and after every sign-in.** The lock isn't saved, and signing out or clearing consent removes it.

**Good to know**

- **To unlock,** pass an empty list. Each call replaces the previous list, and an open banner or modal updates at once.
- **What the lock covers:** the Janus banner and modal. It doesn't cover the TCF screen, web pages or your own consent screens.
- **Web views you manage yourself:** set `window.fides_overrides.fides_disabled_notices` to `Janus.disabledNotices` joined with commas, or to `","` when it's empty (FidesJS ignores an empty value). On `disabledNoticesUpdated`, set it again and call `Fides.init()`.
- **What can still change a locked notice:** your app, by calling `setConsent`, and synced choices when you link an account. The age signal can still turn one off.
- **`disabledNotices` in the configuration also sets the list,** but you still need to opt the person out. Linking a different account before `initialize` finishes clears it.
- **If you set `consentFlagType` to `CONSENT_MECHANISM`,** compare with `"opt_out"` instead of `false` in step 2.

### Region Detection and Access

JanusSDK provides methods to work directly with region detection and access the current region:

```kotlin
// Get the user's region by IP geolocation
Janus.getLocationByIPAddress { success, locationData, error ->
    if (success && locationData != null) {
        // Use the full location data
        val isoRegion = locationData.location // Format: "US-CA"
        val country = locationData.country    // Format: "US"
        val subRegion = locationData.region   // Format: "CA"
        val ipAddress = locationData.ip       // Format: "192.168.1.1"
        
        // Update UI with region information
        updateRegionUI(isoRegion)
    } else if (error != null) {
        // Handle specific errors
        when (error) {
            is JanusError.NetworkError -> showNetworkError()
            is JanusError.IPLocationFailed -> showLocationDetectionFailed()
            else -> showGenericError()
        }
    }
}

// Access the current region being used by the SDK (after initialization)
val currentRegion = Janus.region
regionTextView.text = "Current Region: $currentRegion"
```

The `getLocationByIPAddress` method is particularly useful when:
- You want to show region information to users before showing a privacy experience
- You need to implement custom region selection UI based on detected region
- You want to give users the option to correct their detected region

The `region` property returns the region code that the SDK is currently using, which may come from:
- The region specified in the configuration during initialization
- The region detected via IP geolocation
- Empty string if no region has been determined yet

### WebView Integration

```kotlin
// Get an auto-syncing WebView instance
val webView = Janus.createConsentWebView(context)

// Load the WebView with an application that includes FidesJS
webView.loadUrl("https://your-fides-enabled-url.com")

// IMPORTANT: Release the WebView when you're done with it to prevent memory leaks
// This is typically done in onDestroy or when the view is being destroyed
override fun onDestroy() {
    super.onDestroy()
    Janus.releaseConsentWebView(webView)
}
```

⚠️ **Important:** Always call `releaseConsentWebView()` when you're done with a WebView to prevent memory leaks. WebView's JavaScript interfaces require explicit cleanup, and failing to release the WebView properly can lead to resource issues.

FidesJS on the page needs a modern WebView: it uses `crypto.randomUUID` and `Object.hasOwn`, which need Chrome 93 or later. Emulator images without Google Play, and devices that haven't updated Android System WebView, can run an older one, where FidesJS fails at start-up and the page gets no consent. This is separate from the GPP engine's own floor, described under [Global Privacy Platform (GPP)](#global-privacy-platform-gpp).

⚠️ **WebViewClient Warning:**
If you need to implement your own WebViewClient on a WebView created by Janus, you must ensure that the onPageFinished() method from the original client is still called.
Janus injects critical JavaScript after each page load — overriding the WebViewClient without preserving this behavior will break consent synchronization.
✅ To safely implement a custom client, use the following pattern:

```kotlin
val webView = Janus.createConsentWebView(context)

// Store a reference to the original Janus WebViewClient before replacing it
val originalWebViewClient = webView.webViewClient

// Set your custom WebViewClient that delegates to the original one
webView.webViewClient = object : WebViewClient() {
    override fun onPageFinished(view: WebView?, url: String?) {
        // Call the original Janus WebViewClient for this event
        originalWebViewClient.onPageFinished(view, url)
    }
}
```

#### Bidirectional Consent Sync & Loop Prevention

Janus WebViews are **bidirectional**: consent changes flow both ways between native storage and any FidesJS-powered page.

- **Native → Web**: When consent changes in native code (via the privacy experience, `clearConsent()`, or `setConsent()`), Janus injects an `UpdateConsent` message into all managed WebViews so FidesJS reflects the new state.
- **Web → Native**: When a user interacts with a FidesJS UI inside a managed WebView, the JS bridge (`window.JanusSDKBridge`) forwards the consent values back to native storage and fires a `JanusEvent` to all registered listeners.

**How loops are prevented:**

1. **Source exclusion** — When a consent update originates *from* a WebView, Janus propagates the change to all *other* managed WebViews but skips the source WebView. Programmatic calls (e.g. `setConsent()`) have no source WebView and propagate to all. The exception is a save the minor age signal turned back: Janus then sends its values to every managed WebView, the source included, and the bridge ignores the `FidesUpdated` events these Janus-sourced updates cause.
2. **FidesJS idempotency** — FidesJS does not re-dispatch a `FidesUpdated` event when the incoming consent values are identical to the current state. This prevents an echo from triggering a second round-trip back to native.

These two layers work together so that a WebView-initiated consent change does not bounce indefinitely between FidesJS and native code.

### Jetpack Compose Integration

If your app uses Jetpack Compose, you can use the WebView integration as follows:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.viewinterop.AndroidView

@Composable
fun ConsentWebView(url: String) {
    val context = LocalContext.current
    val webView = remember { Janus.createConsentWebView(context) }
    
    DisposableEffect(key1 = webView) {
        webView.loadUrl(url)
        
        onDispose {
            // Clean up when the composable is disposed
            Janus.releaseConsentWebView(webView)
        }
    }
    
    AndroidView(
        factory = { webView },
        update = { /* Updates can be handled here if needed */ }
    )
}
```

### Full Example

Here's a complete example showing how to integrate JanusSDK in a typical Android activity:

```kotlin
class MainActivity : AppCompatActivity() {
    private var listenerId: String? = null
    private var consentWebView: WebView? = null
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        // Initialize Janus with this activity
        val config = JanusConfiguration.Builder()
            .apiHost("https://privacy-plus.yourhost.com")
            .privacyCenterHost("https://privacy-center.yourhost.com")
            .propertyId("FDS-A0B1C2")
            .ipLocation(true)
            .consentFlagType(ConsentFlagType.BOOLEAN)
            .consentNonApplicableFlagMode(ConsentNonApplicableFlagMode.OMIT)
            .build()
            
        Janus.initialize(this, config) { success, error ->
            // The callback can run on a background thread: touch views on the main thread
            runOnUiThread {
                if (success) {
                    // Set up UI based on consent status
                    updateConsentUI()

                    // Set up privacy button
                    findViewById<Button>(R.id.privacy_button).apply {
                        visibility = if (Janus.hasExperience) View.VISIBLE else View.GONE
                        setOnClickListener {
                            Janus.showExperience(this@MainActivity)
                        }
                    }

                    // Listen for consent events
                    listenerId = Janus.addConsentEventListener { event ->
                        when (event.eventType) {
                            JanusEventType.EXPERIENCE_SELECTION_UPDATED -> {
                                // Update UI when consent changes
                                updateConsentUI()
                            }
                            // Handle other events...
                            else -> Unit
                        }
                    }

                    // Set up a WebView that syncs with consent
                    setupConsentWebView()
                } else {
                    // Handle initialization error
                    Toast.makeText(this, "Error: ${error?.message}", Toast.LENGTH_LONG).show()
                }
            }
        }
    }
    
    private fun updateConsentUI() {
        // Example: Update UI based on specific consent values
        findViewById<TextView>(R.id.analytics_status).text = 
            "Analytics consent: ${Janus.consent["analytics"] ?: false}"
    }
    
    private fun setupConsentWebView() {
        consentWebView = Janus.createConsentWebView(this).apply {
            // Configure WebView settings if needed
            settings.javaScriptEnabled = true
            
            // Load a URL that includes FidesJS
            loadUrl("https://your-fides-enabled-url.com")
        }
        
        // Add WebView to your layout
        val webViewContainer = findViewById<FrameLayout>(R.id.webview_container)
        webViewContainer.addView(consentWebView)
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // Clean up resources
        listenerId?.let { Janus.removeConsentEventListener(it) }
        consentWebView?.let { Janus.releaseConsentWebView(it) }
    }
}
```

### Controlling Privacy Experience Display

By default, Janus will automatically show the privacy experience after successful initialization if `shouldShowExperience` returns true. You can control this behavior with the `autoShowExperience` configuration parameter.

#### Option 1: Automatic display (default)

```kotlin
// With autoShowExperience set to true (default), Janus will automatically
// show the privacy experience after initialization if shouldShowExperience is true
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")
    // Other parameters...
    .autoShowExperience(true) // Default behavior
    .build()
```

#### Option 2: Manual control

```kotlin
// Disable automatic display by setting autoShowExperience to false
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")
    // Other parameters...
    .autoShowExperience(false) // Prevent automatic display
    .consentFlagType(ConsentFlagType.BOOLEAN)
    .consentNonApplicableFlagMode(ConsentNonApplicableFlagMode.OMIT)
    .build()

// Initialize Janus without showing the privacy experience immediately
Janus.initialize(activity, config) { success, error ->
    if (success) {
        // You can now decide when to show the experience
        
        // Check if the experience should be shown (based on consent status, etc.)
        if (Janus.shouldShowExperience) {
            // Show at the appropriate time in your app flow
            Handler(Looper.getMainLooper()).postDelayed({
                Janus.showExperience(activity)
            }, 2000) // 2-second delay example
        }
    }
}
```

### Banner Mode

By default, Janus shows every non-TCF experience as a full-screen modal. Call `.enableBannerMode(true)` on the builder (or set `enableBannerMode = true` in the DSL) to show `banner_and_modal` experiences as a compact banner first, matching the layered banner on the web. The banner offers Reject All, Accept All, and a Manage preferences button that opens the full modal.

```kotlin
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")
    .propertyId("FDS-A0B1C2")
    .enableBannerMode(true)
    .build()
```

When banner mode is on:

1. **The banner appears only while consent is still needed**, i.e. when `shouldShowExperience` is true. Once the user has made a choice, `showExperience` opens the full modal directly, so a "Privacy settings" link in your app skips the banner. Dismissing the banner (close button or back) saves each notice's default as implied consent (consent method `dismiss`) when the user has no saved consent yet. Implied consent doesn't count as a choice, so the banner resurfaces on the next `showExperience`, as it does on the web.
2. **Text and labels come from the experience config.** The banner uses `banner_title` and `banner_description`, falling back to `title` and `description`, and the button labels from the same translation.
3. **`layer1_button_options` picks the buttons.** `acknowledge`, or an experience whose notices are all notice-only, shows a single Acknowledge button. `opt_in_opt_out` and `gpc_conditional` show Reject All and Accept All (apps have no GPC signal).
4. **Notices served are recorded with `serving_component: banner`**, and the modal opened from the banner records `modal`.
5. **Back and close dismiss only when the experience is dismissable.** A non-dismissable banner stays until the user makes a choice.

Other component types, including `modal` and TCF experiences, are unaffected by this flag.

### Minor Age Signal

App store age laws (California's AB 1043 from 2027, plus Texas, Utah, and Louisiana) send each app an age bracket for its user. Once an app has that signal, the CCPA treats it as knowing the user's age, so it must not sell or share a minor's data for targeted ads without opt-in. Janus can apply this for you: when the user is under 16, it opts every targeted-ads notice out before it shows an experience or reports consent.

**Requires Fides 3.3.0 or later.** With an older Fides server, Janus still applies the age signal on the device, but Fides saves its opt-outs without the `age_signal` and `parental_consent` reasons, and the FidesJS in your WebViews doesn't apply the bracket itself (Janus still turns back any opt-in those pages try to save).

Janus treats a notice as a targeted-ads notice when it has the GPC flag (`has_gpc_flag`) and is not notice-only. You choose these notices through your existing notice configuration.

#### Where the bracket comes from

There are two sources:

1. **Google Play Age Signals.** Set `enableAgeSignal(true)`, and Janus asks Play for the user's age range during `initialize`, before its first auto-show. Play may show its age-sharing prompt. Janus waits up to 5 seconds, or, while Play's prompt is on screen, until the user answers it (at most 1 minute). If Play fails, times out, the user declines to share, or the library is missing, the bracket is `unknown` and initialization completes normally. If Play's answer arrives later, Janus still applies it for this launch. If the Activity you pass to `initialize` is finishing, Janus asks from the next resumed Activity instead, and a failed request is retried once from the next resumed Activity.
2. **Your app.** If you already know the user's age range, pass `ageBracket` at init, or call `Janus.setAgeSignal()` when it arrives later. A bracket from your app wins over the Play result, except `UNKNOWN`, which defers to Play. When your app passes a known bracket before `initialize`, Janus doesn't ask Play at all, so the user never sees a prompt whose answer would be ignored. If your app later calls `setAgeSignal(AgeBracket.UNKNOWN)` with `enableAgeSignal` on, Janus asks Play then, from the current resumed Activity, and applies the answer live.

The Play library is an optional dependency, so apps that don't enable the age signal don't pull it in. To use `enableAgeSignal`, add it yourself (it requires `minSdk` 23):

```kotlin
dependencies {
    implementation("com.google.android.play:age-signals:0.0.4")
}
```

```kotlin
// Source 1: Janus reads Play Age Signals during initialize
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")
    .propertyId("FDS-A0B1C2")
    .enableAgeSignal(true)
    .build()

// Source 2: your app already has the bracket
val config = JanusConfiguration.Builder()
    .apiHost("https://privacy-plus.yourhost.com")
    .propertyId("FDS-A0B1C2")
    .ageBracket(AgeBracket.AGE_13_TO_15)
    .build()

// Or, for a bracket that arrives after initialize
Janus.setAgeSignal(AgeBracket.AGE_13_TO_15)
```

A bracket passed through `setAgeSignal()` after `initialize` can arrive after an experience has already shown. To close that gap, set `autoShowExperience(false)` and call `showExperience()` once you have called `setAgeSignal()`.

Janus maps Play's age range to a bracket with gates at 13 and 16. If you set custom age ranges in the Play Console, a range that spans a gate maps to the youngest bracket it covers.

#### What each bracket does

| Bracket | Auto opt-out | Toggle in the Janus UI | Accept All | Opting back in |
|---|---|---|---|---|
| `UNDER_13` | Yes | Locked off (a parent's opt-in can still be turned off) | Skips these notices | Your app records parental consent |
| `AGE_13_TO_15` | Yes | Unlocked | Skips these notices | The user flips the individual toggle |
| `AGE_16_TO_17`, `ADULT`, `UNKNOWN` | No | Normal | Normal | n/a |

1. **The opt-out applies once per notice.** The first time a minor bracket meets a notice, Janus turns it off even if it was on, and remembers the notice key on the device. After that, Janus leaves the notice alone, so a 13 to 15 year old's opt-back-in survives relaunch. If the notice later has no stored value at all, Janus turns it off again.
2. **The signal only ever turns consent off.** When the bracket changes to a non-minor value (for example, the user turns 16), notices unlock and keep their current values.
3. **Opt-outs are saved to Fides** with consent method `age_signal` when `saveUserPreferencesToFides` is on. An older Fides server that doesn't know `age_signal` or `parental_consent` rejects the save with a 422, so Janus retries it once without a consent method.
4. **The bracket never leaves the device.** Janus keeps it in memory only. It never stores it, never sends it to Fides, and never writes it to a log.

#### Parental consent for users under 13

An under-13 notice can only be turned on through your app, after your app has verified the parent's consent. Janus clamps every other path, including `setConsent()` with any other method, Accept All, and WebView messages. In a WebView, only the user's own choices in the FidesJS modal (saving it, or a single notice's toggle) can opt a 13 to 15 year old in; Accept All, a dismissed banner, a `fides_string`, the page's own `Fides.updateConsent` call, migrated consent, and GPC cannot, even with an older FidesJS that doesn't know the age signal, while that user's individual choices in the FidesJS modal still save. A parent's opt-in survives later saves, and the child can still turn the notice off.

```kotlin
Janus.setConsent(
    values = mapOf("data_sales_and_sharing" to true),
    consentMethod = ConsentMethod.PARENTAL_CONSENT,
    saveToFides = true
)
```

#### WebViews

Janus passes the bracket to FidesJS as the `fides_age_signal` option in every WebView it manages, including the TCF experience and WebViews created with `createConsentWebView()`. It updates the option live when the bracket changes, and it re-applies the option whenever FidesJS initializes, so the page's own `fides_overrides` cannot replace it.

The bracket reaches FidesJS through `window.fides_overrides`, so any script on the page you load can read it. Don't load third-party scripts, such as ad or analytics tags, that read `fides_overrides` on pages you show in Janus WebViews. Janus keeps the bracket out of embedded frames, but it can't hide it from the page itself.

To set the option before the page's scripts run, add `androidx.webkit` to your app. Janus treats it as an optional dependency:

```kotlin
dependencies {
    implementation("androidx.webkit:webkit:1.12.1")
}
```

Without it, or on a WebView too old for document-start scripts, Janus sets the option when the page finishes loading and re-initializes FidesJS if FidesJS may have read a different value.

A page's FidesJS saves its own consent to Fides, under the page's own `fides_user_device_id`. When Janus turns back an opt-in from a WebView (for example, one saved by an older FidesJS, or before the page knew the bracket), it also saves that correction to Fides with consent method `age_signal`, under the page's device ID, so the record the page wrote is overwritten. It is sent only when `saveUserPreferencesToFides` is on, from its own retry queue, which never replaces a pending save of your app's own consent. If the page saves again and keeps a notice on that Janus allows (a 13 to 15 year old's own choice), a correction for that notice that hasn't been sent yet is dropped.

#### Your own WebViews

If you show FidesJS in a WebView Janus doesn't manage, pass it the bracket yourself: set `fides_age_signal` in `window.fides_overrides` to `Janus.webViewAgeSignal?.value` before FidesJS loads, and re-initialize FidesJS with the new value on `ageSignalUpdated`. `webViewAgeSignal` is the bracket Janus gives its own WebViews, or `null` while the age signal is off. The event carries no bracket, so forwarding Janus events to analytics doesn't share it.

```kotlin
val listenerId = Janus.addConsentEventListener { event ->
    if (event.eventType == JanusEventType.AGE_SIGNAL_UPDATED) {
        val signal = Janus.webViewAgeSignal?.value  // null: age signal off
        // Pass `signal` to your page as fides_overrides.fides_age_signal
    }
}
```

When the user presses Back while the TCF experience is saving, Janus waits up to 5 seconds for FidesJS to finish the save before closing, so its correction always reaches Fides after the save it corrects.

### TCF Experience Detection

The Janus SDK provides a property to check if the current privacy experience is a TCF (Transparency and Consent Framework) experience:

```kotlin
// Check if the current experience is a TCF experience
val isTCF = Janus.isTCFExperience

if (isTCF) {
    // Handle TCF-specific logic
    Log.d("Janus", "This is a TCF experience")
} else {
    // Handle non-TCF experience
    Log.d("Janus", "This is a standard privacy experience")
}
```

### IAB TCF Keys

In a TCF experience, Janus writes the `IABTCF_*` keys to the app's default SharedPreferences (`<packageName>_preferences`) from the stored TC string, with `IABTCF_gdprApplies` 1. Outside a TCF experience it keeps the TC string and the other `IABTCF_*` keys and sets `IABTCF_gdprApplies` to 0, so ad SDKs stop applying the TC string. Janus sets the value for the experience it loads at every launch and every `initialize`, not only when the user saves:

| Experience for the region | `IABTCF_gdprApplies` |
|---|---|
| TCF | 1, with every `IABTCF_*` key rewritten from the stored TC string |
| Notice (banner and modal, modal, or consent form) | 0, with the TC string and the other keys kept |
| None: the fetch succeeds and the region has no experience, or only an overlay or Privacy Center experience | 0, with the TC string and the other keys kept |
| Headless | Unchanged, so your app's own consent UI can write the keys |
| The fetch fails (offline, or an error) | Unchanged |

- **Only once Janus has TCF state.** Janus writes 0 only once it has written `IABTCF_*` keys or holds a TC string. A user who was never in a TCF experience gets no `IABTCF_*` keys.
- **CMP keys with 0.** When Janus writes 0 and no `IABTCF_CmpSdkID` is stored, it also writes `IABTCF_CmpSdkID` and `IABTCF_CmpSdkVersion`.
- **Back in a TCF experience,** `IABTCF_gdprApplies` is 1 again with the same TC string, and the move back doesn't show the TCF experience again.
- **`clearConsent()`** removes every `IABTCF_*` key.

### Global Privacy Platform (GPP)

In a US notice experience with GPP enabled, Janus writes the IAB Global Privacy Platform (GPP) string and the `IABGPP_*` keys to the app's default SharedPreferences (`<packageName>_preferences`), so ad SDKs that read the IAB in-app keys get the user's US privacy choices. Janus builds the string on the device with the same code FidesJS uses on the web, with no network call.

#### Requirements

- **`com.ethyca.janussdk:android` 1.5.0 or later.**
- **What 1.6.0 adds.** The default keys before a choice, the header-only keys when no section applies, a section with no notice mapped to it, and GPP section 2 in a TCF experience need `com.ethyca.janussdk:android` 1.6.0 or later. Before that, Janus writes keys only after a choice, writes none when there is nothing to encode or in a TCF experience, and also encodes child notices; from 1.6.0 it encodes top-level notices only, as FidesJS does.
- **A notice experience with GPP enabled.** In the Admin UI, turn GPP on under **Settings** → **Consent framework** and map your US privacy notices to GPP fields, as you would for FidesJS. See [Configuring the Global Privacy Platform](https://www.ethyca.com/docs/consent/guides/configure-gpp-consent). There is nothing to turn on in the SDK: Janus writes the keys whenever the experience has GPP enabled.
- **A system WebView that can run the GPP engine.** Janus runs the engine in a hidden WebView that it creates the first time it needs it, after `initialize`. Every device on Android 7.0 (API 24) or later qualifies. On Android 5.0 and 6.0 (API 21 to 23), the engine runs only once the device's Android System WebView has been updated from the Play Store. Where the WebView can't run it, Janus logs a warning and writes no GPP keys, and everything else works as before.
- **TCF experiences.** Janus writes the `IABTCF_*` keys as before. When GPP is on and **Enable TC string** is on in the GPP settings, Janus also writes GPP section 2, built from the stored TC string as FidesJS builds it: `IABGPP_HDR_Sections` and `IABGPP_GppSID` are `2`, and `IABGPP_2_String` holds the section. These keys follow every `IABTCF_*` write, and `GPP_KEYS_UPDATED` fires once they are written. There are none before a TC string is stored, and Janus removes them on `clearConsent()` and when the stored consent expires. With **Enable TC string** off, Janus writes no `IABGPP_*` keys in a TCF experience.

#### What Janus writes

| Key | Value |
|---|---|
| `IABGPP_HDR_Version` | The GPP header version, such as `1` |
| `IABGPP_HDR_Sections` | The section IDs in the string, joined with `_`, such as `7` or `7_8`, and empty when no section applies |
| `IABGPP_HDR_GppString` | The full GPP string |
| `IABGPP_GppSID` | The section IDs that apply to this user, joined with `_`, or `-1` when no section applies |
| `IABGPP_<id>_String` | One key per section, holding that section's string, such as `IABGPP_7_String` |

Every value is a `String`. `Janus.fidesString` carries the same GPP string in its third part, so in a US experience without TCF it reads `,,<GPP string>`.

Beside the keys, Janus keeps bookkeeping entries of its own in the same default SharedPreferences file that record what it last wrote: `com.ethyca.janus.gpp_string_written`, `com.ethyca.janus.gpp_written_for`, and `com.ethyca.janus.gpp_refill_due` while a write is pending. Don't edit or remove them.

Janus writes the keys:

1. **After each change of choices**, once it has encoded them: a save in the Janus UI, `setConsent()`, `applyConsentString()`, a choice saved in a managed WebView, and an opt-out applied by the minor age signal.
2. **At launch, for a user who has already chosen**, once the experience is fetched, when the keys on the device are out of date: another SDK changed them, the app was killed before Janus wrote them, or the experience's GPP settings or the user's region changed.
3. **At launch, for a user who has not chosen yet**, when the experience gets the default keys: the keys FidesJS publishes before a choice, and Janus fires `GPP_KEYS_UPDATED`.

An experience gets the default keys when it has GPP on and either every top-level notice defaults to opted in or the experience's component is a modal, headless or consent form. A top-level notice that defaults to acknowledge doesn't count as opted in, and child notices aren't checked. The keys encode each notice's default, or the value a dismissed banner stored for it. Nothing is stored as a choice and the banner still shows. Janus writes no default keys while another consent tool's `IABGPP_*` keys are on the device, or while a version 1 `IABUSPrivacy_String` in the same storage records an opt-out of sale (its third character is `Y`). In any other case, the first keys appear when the user first saves. While the banner is due again because the experience has notices the user hasn't answered, the previous keys stay in place until the user answers.

Two things follow from the default keys:

1. **Keys on the device don't mean the user has chosen.** To tell whether they have, use `Janus.consentMetadata` or `shouldShowExperience`, not the presence of `IABGPP_*` keys. Expect `GPP_KEYS_UPDATED` at launch for a user who hasn't chosen.
2. **A minor's opt-outs follow the age signal.** When the age bracket arrives after `initialize` (through `setAgeSignal`), the default keys written at launch don't reflect it until then. If an SDK that reads the `IABGPP_*` keys starts before the bracket arrives, start it after `setAgeSignal` instead.

Janus removes the keys:

- **When choices change**, until the new ones are written, so the keys never describe a choice the user no longer holds.
- **When GPP is off in the experience.**
- **When you call `clearConsent()`**, when the stored consent expires after a year, and when the current experience is a TCF experience with **Enable TC string** off.
- **At a later launch where the default keys no longer apply**, for a user who has not chosen yet: Janus removes the keys it wrote.

With GPP on, Janus writes keys even when there is nothing to signal, as FidesJS does. When no GPP section applies to the user's region, the keys hold the header-only string `DBAA`: `IABGPP_HDR_GppString` is `DBAA`, `IABGPP_HDR_Sections` is empty, `IABGPP_GppSID` is `-1`, and there is no `IABGPP_<id>_String` key. When a section applies but no notice is mapped to it for the region, Janus writes that section with every notice field at its default, and the MSPA fields and the GPC subsection set. With GPP off, Janus writes no keys.

Janus never reads an `IABGPP_*` key as consent, whoever wrote it. Keys that another consent tool left on the device stay in place until the user's first choice in Janus replaces them, and outside a change of choices Janus only removes keys it wrote itself. When keys Janus wrote no longer match the string it stored (another SDK overwrote them, or the app was killed before Janus finished writing them), Janus removes them at the next launch and writes them again from the stored choices.

#### Read the keys

```kotlin
// The IABGPP_* keys on the device, empty when there are none
val gppValues: Map<String, Any> = Janus.iabGPPValues
val gppString = gppValues["IABGPP_HDR_GppString"] as? String
```

`iabGPPValues` reports every `IABGPP_*` key in the default SharedPreferences, including keys another tool wrote. It is empty until `initialize` has been called. Ad SDKs read the same keys directly, so you only need it to inspect the keys or to pass them on yourself.

#### Wait for `GPP_KEYS_UPDATED`

Janus stores the choices first and writes the GPP keys just after, once the engine answers on the main thread: usually within a few milliseconds, and up to about a second for the first encode after launch, which starts the engine's hidden WebView. When `setConsent()` returns, and when the `EXPERIENCE_SELECTION_UPDATED` event fires, the choices are stored and the GPP keys, and the GPP part of `Janus.fidesString`, are absent (Janus removes them when the choices change), or already the new ones if the write finished first. Read the keys, and refresh or reconfigure ads, on `GPP_KEYS_UPDATED`.

Register the listener before `initialize`, and read the keys once after `initialize` completes:

```kotlin
import com.ethyca.janussdk.android.events.JanusEventType

// 1. Register the listener before initialize, so it also hears the keys Janus writes at launch
val listenerId = Janus.addConsentEventListener { event ->
    when (event.eventType) {
        JanusEventType.EXPERIENCE_SELECTION_UPDATED -> {
            // The choices are stored. The GPP keys may not be written yet: don't read them here.
        }
        JanusEventType.GPP_KEYS_UPDATED -> {
            // The IABGPP_* keys now match the user's choices
            val gppString = Janus.iabGPPValues["IABGPP_HDR_GppString"] as? String
            Log.d("Janus", "GPP string: ${gppString ?: "none"}")
            // Reload or reconfigure your ad SDKs here
        }
        else -> Unit
    }
}

// 2. Read the keys once initialize completes
Janus.initialize(activity, config) { success, _ ->
    if (!success) return@initialize
    val gppString = Janus.iabGPPValues["IABGPP_HDR_GppString"] as? String
    Log.d("Janus", "GPP string at launch: ${gppString ?: "none"}")
}
```

You need both at launch. When the stored keys are already current, Janus doesn't write them and no event fires, so the read after `initialize` is how you get them. When they are out of date at launch, the read after `initialize` may be empty, or may still hold the keys from before the change; when Janus rewrites them, the new keys arrive with `GPP_KEYS_UPDATED`. They are already gone when another SDK changed them or the app was killed before they were written, and they are still the previous ones when the experience's GPP settings or the user's region changed.

What to know about the event:

- **It carries no detail.** Read `Janus.iabGPPValues` or `Janus.fidesString` when it fires.
- **It fires on the main thread**, after the update event of the change it encodes: `EXPERIENCE_SELECTION_UPDATED`, or `CONSENT_UPDATED_FROM_WEBVIEW` for a choice saved in a managed WebView.
- **It fires each time Janus writes keys**: after a change of choices, an applied consent string, or a rewrite at launch. The new string can equal the previous one.
- **It doesn't fire when the keys are removed**, or at a launch where the stored keys were already current. In particular, `clearConsent()` removes the keys without the event: refresh or reconfigure your ad SDKs yourself after clearing.

#### Apply a consent string from another source

`applyConsentString(fidesString, completion)` takes a consent string with a GPP part, such as a signed-in user's choice saved on your server or the `IABGPP_HDR_GppString` another consent tool left, decodes it against the current experience, and sets the notice choices from it. It is the only call that decodes a string: `setConsent()` never does, and in a notice experience it doesn't store the GPP part of a string you pass it.

```kotlin
import com.ethyca.janussdk.android.ApplyConsentStringResult

// A consent string (TC,AC,GPP) or a GPP string alone. This sample is a placeholder
// US National (section 7) string: it applies only to an experience that maps that section
Janus.applyConsentString("DBABLA~BEAQAAAAAABY.QA") { result ->
    when (result) {
        // Stored. clampedNoticeKeys lists the notices that weren't stored as decoded
        is ApplyConsentStringResult.Applied ->
            Log.d("Janus", "Applied; not stored as decoded: ${result.clampedNoticeKeys}")
        ApplyConsentStringResult.Unchanged ->
            Log.d("Janus", "The string matches the stored choices")
        ApplyConsentStringResult.Discarded ->
            Log.d("Janus", "Not applied: a choice was saved or consent cleared while the string was decoded, or the engine failed")
        ApplyConsentStringResult.Invalid ->
            Log.d("Janus", "Not applied: no GPP part this experience can read")
    }
}
```

The string must carry a section that the current experience maps: the sample above returns `Invalid` in an experience for a state section such as US-UT. To get a test string for your experience, save a choice in the Janus UI on another install and read its `IABGPP_HDR_GppString`.

| Result | Meaning |
|---|---|
| `Applied(clampedNoticeKeys)` | The decoded choices were stored with the `external_provider` consent method and sent to Fides (unless `saveUserPreferencesToFides` is off), and `EXPERIENCE_SELECTION_UPDATED` fired. Janus then writes its own GPP keys from the new choices and fires `GPP_KEYS_UPDATED`. `clampedNoticeKeys` names the notices stored differently from the string: an opt-in that the minor age signal kept off, or a notice-only notice, which stays on. |
| `Unchanged` | The decoded choices, after consent locks such as the minor age signal, equal the stored ones, so nothing was stored and no event fired. |
| `Discarded` | Nothing was stored: a choice was saved (by the user, or by a WebView, including a GPC save), consent was cleared or the experience changed while the string was being decoded, or the consent engine failed or was unavailable. A dismissed banner doesn't discard it: the decoded choices replace the implied consent the dismissal stored. |
| `Invalid` | Nothing was stored: the string has no GPP part, is malformed, or sets no notice this experience maps; Janus isn't initialized or no experience is loaded (call it after `initialize` completes); or the current experience is a TCF experience. |

How it works:

- **Only mapped notices change.** Each notice the experience maps to a GPP field is set from the string. Other notices keep their stored values. Fields that no notice in this experience maps are not carried over, because Janus writes its own string from the resulting choices.
- **The string wins over stored consent.** There is no timestamp comparison. Pass only a string from a source your app trusts, never one taken from a link, and call it once rather than at every launch, since each call overrides what the user has chosen since.
- **The string is decoded asynchronously.** Consent changes after the call returns, and the completion runs on the main thread.

#### WebViews

Pages in managed WebViews (`createConsentWebView()`) build their own GPP string with FidesJS. Janus gives them the notice choices, and every consent string it gives a page, in a TCF experience too, has its GPP part removed, so a push from Janus never replaces the page's own string. Load FidesJS with `gpp=true` on pages that need the GPP API. A choice saved in a page reaches Janus as notice choices, and Janus then writes its own keys from them.

The page's string and the app's are built by the same code from the same choices. They differ in one case only:

- **Global Privacy Control.** The app has no GPC signal, so Janus always encodes it as off. A page whose browser sends GPC builds a different string.

In a TCF experience, the TCF screen also opens with the stored string without its GPP part, and the page builds its own GPP string from the TC part. When the user saves, Janus stores the string the TCF page builds, GPP part included.

The engine's own WebView is never shown, never added to your layout and never receives consent pushes. It loads nothing from the network, and it shares your app's WebView data directory and process-wide WebView settings. Janus creates it only in your app's main process and only after `initialize`, so set a WebView data directory suffix before then if your app uses one. If your app turns on `WebView.setWebContentsDebuggingEnabled(true)`, the engine's inputs (the user's choices and region) can be inspected like your other WebViews. Janus never turns it on.

#### Migrate from another consent tool

The `IABGPP_*` keys your previous consent tool wrote stay on the device until the user's first choice in Janus, and Janus writes no default keys while they are there, so they keep signalling that user's earlier choice. To carry the choice into Janus itself, so that the experience shows it and later saves keep it, apply the old string once, for users who haven't chosen in Janus yet:

```kotlin
private fun initializeJanus() {
    val defaultPrefs = getSharedPreferences("${packageName}_preferences", Context.MODE_PRIVATE)
    val appPrefs = getSharedPreferences("example_app", Context.MODE_PRIVATE)  // your app's own file

    // 1. Before initialize, read the string the previous tool left
    val previousGPPString = if (appPrefs.getBoolean("gppMigrated", false)) {
        null
    } else {
        defaultPrefs.getString("IABGPP_HDR_GppString", null)
    }

    // 2. Initialize without showing the experience, so it can show the carried-over choice
    val config = JanusConfiguration(
        apiHost = "https://privacy.example.com",
        propertyId = "FDS-A0B1C2",
        autoShowExperience = false
    )

    Janus.initialize(this, config) { success, _ ->
        if (!success) return@initialize
        // 3. Skip a user who has already chosen in Janus, whose choice the old string would override,
        // and a string Janus wrote itself, the defaults it writes before a choice
        val metadata = Janus.consentMetadata
        val hasChosenInJanus = metadata.updatedAt != null && !metadata.consentMethod.isImplied
        val writtenByJanus = previousGPPString == Janus.fidesString.split(",").getOrNull(2)
        if (previousGPPString == null || hasChosenInJanus || writtenByJanus) {
            appPrefs.edit().putBoolean("gppMigrated", true).apply()
            // The initialize callback can run on a background thread: show UI from the main thread
            runOnUiThread { showExperienceIfNeeded() }
            return@initialize
        }
        // 4. Apply it once, whatever the result: a later call would override the user's newer choices
        Janus.applyConsentString(previousGPPString) {
            // applyConsentString completes on the main thread
            appPrefs.edit().putBoolean("gppMigrated", true).apply()
            showExperienceIfNeeded()
        }
    }
}

private fun showExperienceIfNeeded() {
    if (Janus.shouldShowExperience) {
        Janus.showExperience(this)
    }
}
```

The two checks after `initialize` keep the string from overriding what Janus already holds:

1. **A choice the user made in Janus.** Janus wrote no `IABGPP_*` keys before 1.5.0, so an app that moved to Janus earlier can still hold the previous tool's keys for users who have since chosen in Janus, and `applyConsentString` lets the string win over stored consent. Only the implied consent a dismissed banner stores doesn't count as a choice.
2. **Janus's own keys.** From 1.6.0, Janus writes default keys at launch for a user who hasn't chosen. A string equal to the GPP part of Janus's own fides string came from Janus, not from the previous tool, and applying it would record those defaults as the user's choice.

The sample sets the flag either way. In INCLUDE mode (`consentNonApplicableFlagMode`), the notice-only consent Janus stores during `initialize` carries a timestamp and the `acknowledge` method, so the first check counts it as a choice and the migration is skipped: the user keeps the previous tool's keys until their first save in Janus. A minor's age-signal opt-outs stay in place: `applyConsentString` doesn't turn on a notice the age signal keeps off.

These functions belong in your `Activity`. Only the fields this experience maps to notices are carried over. Once the string is applied, Janus writes its own keys from the resulting choices, replacing the previous tool's.

After `Applied`, `shouldShowExperience` usually stays true: the notices the string doesn't map, notice-only ones included, have no stored choice yet. So the user sees the experience once, with the carried-over choices preselected, and saving it records them.

#### Privacy notes

- Every SDK in your app can read the `IABGPP_*` keys, not only ad SDKs, and those SDKs may send the string on with their requests.
- The Global Privacy Control flag is always off in the app's string.
- The GPP string is not sent to Fides. Fides stores the notice preferences, and the string is a local encoding of them.
- No GPP field is set from the minor age signal's bracket. A minor's string differs from an adult's only through the notices the age signal opted out, which an adult could opt out of too.

#### Troubleshooting

| What you see | Why, and what to do |
|---|---|
| `iabGPPValues` is empty right after `setConsent()` or in an `EXPERIENCE_SELECTION_UPDATED` listener | Janus removes the keys when the choices change and writes the new ones just after. Read them on `GPP_KEYS_UPDATED`. |
| `iabGPPValues` is empty, or still holds the previous keys, right after `initialize` completes, for a user who has already chosen | Janus is rewriting the keys at launch. They are empty when another SDK changed them or the app was killed before they were written. When the experience's GPP settings or the user's region changed, the keys from before the change stay until the new ones are written. Either way the new keys arrive with `GPP_KEYS_UPDATED` shortly after, so register the listener before `initialize`. While a banner waits on notices the user hasn't answered, the previous keys stay until the user answers. |
| `iabGPPValues` is empty before `initialize` | It reports nothing until `initialize` has been called. To read another tool's keys earlier, read the default SharedPreferences yourself, as in [Migrate from another consent tool](#migrate-from-another-consent-tool). |
| `IABGPP_GppSID` is `-1` and `IABGPP_HDR_GppString` is `DBAA` | No GPP section applies to the user's region. Check `Janus.region`. |
| Every notice field in the section is 0 (not applicable) after the user saves | No notice is mapped to a GPP field for the user's region. Check the notice mappings in the Admin UI. |
| No `IABGPP_*` keys after the user saves | The experience is a TCF experience with **Enable TC string** off, or GPP is off in it. Check the experience's GPP settings in the Admin UI. Also check the log for the warnings below. |
| No keys on a fresh install | A fresh install gets no keys until the user first saves in three cases: the experience doesn't get the default keys (it is a TCF experience, GPP is off in it, or a top-level notice doesn't default to opted in and the experience's component isn't a modal, headless or consent form), another consent tool's `IABGPP_*` keys are on the device, or `IABUSPrivacy_String` records an opt-out of sale. Otherwise the default keys arrive with `GPP_KEYS_UPDATED` shortly after `initialize` completes, so register the listener before `initialize`. |
| `GPP_KEYS_UPDATED` doesn't fire at launch | The keys already matched the stored choices, or the default keys written at a previous launch, so Janus didn't write them. Read `iabGPPValues` after `initialize` completes. |
| `GPP_KEYS_UPDATED` doesn't fire after `clearConsent()` | Clearing removes the keys without the event. Refresh or reconfigure your ad SDKs yourself after clearing. |
| Keys from your previous consent tool are still there | Janus leaves other tools' keys alone until the user's first choice in Janus. See [Migrate from another consent tool](#migrate-from-another-consent-tool). |
| A warning `Consent string engine unavailable: <reason>` | The engine can't run in this process, and Janus writes no GPP keys until the app restarts. The choices are stored and sent as usual. The reasons are: the call came from a process other than the app's main process; the WebView couldn't load or self-test the engine (common on Android 5.0 and 6.0 with a WebView that was never updated: update Android System WebView from the Play Store); the WebView stopped answering three times; or `JSON library incompatible`, when your build resolves a Gson older than the one Janus depends on (remove any `force` or strict version that pins `com.google.code.gson:gson` below it). |
| A warning starting `GPP refill failed:` | One encode failed or didn't answer in time. On a slow device, the engine's first start just after the device boots can take longer than Janus waits. The keys stay absent, and Janus writes them at the next change of choices or the next launch. |
| `applyConsentString` returns `Invalid` | It ran before `initialize` completed, the experience is a TCF experience, or the string has no GPP part this experience maps. A GPP string starts with `DB` and uses only letters, digits, `-`, `_`, `~` and `.`. |

Each log line names the reason and never carries consent values. Set a `JanusLogger` before `initialize` to see them.
