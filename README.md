# Janus SDK Overview

The Janus SDK provides a comprehensive solution for implementing privacy-first consent management in your mobile applications. Built on Fides' privacy engineering principles, our SDK helps you:

- Serve appropriate privacy notices based on user location
- Collect and manage user consent preferences
- Enforce consent across your mobile application
- Synchronize consent state with your backend systems

## Available SDKs & Requirements

- **iOS SDK** (15.0+)
- **Android SDK** (API 21+)
- **Flutter SDK** (Flutter 3.3.0+, Dart 3.7.2+, iOS 15.0+, Android API 21+)
- **React Native SDK** (React Native 0.81+ with the New Architecture, iOS 15.1+, Android API 24+)
- **Fides Privacy Center** (2.59.1+)

> **Breaking change:** the minimum iOS version for the iOS and Flutter SDKs is now **15.0**. Xcode 27 no longer builds for iOS 13 or 14; apps targeting those versions should stay on iOS SDK 1.0.27 / Flutter SDK 0.1.25.
>
> The same iOS release removes the `JanusConfiguration` initializer that had no `theme:` parameter; the remaining initializer defaults `theme` to `.default`, so existing calls compile unchanged, but it is a public symbol removal for anyone linking the framework without recompiling.

## Key Features

- Location and property-aware notice serving
- Support for banner experience
- Configurable consent types (opt-in, opt-out, notice-only)
- Support for granular purpose-based consent
- Compliance with major privacy regulations (GDPR, CCPA, etc.)
- Consent preference persistence
- Real-time consent state checking
- WebView consent synchronization
- IAB GPP string and `IABGPP_*` keys for US notice experiences with GPP enabled, for ad SDKs that read them
- Integrations synchronization through FidesJS (GTM, Shopify, etc.)

## Getting Started

- [iOS Implementation Guide](https://github.com/ethyca/janus-sdk-ios/blob/main/iOSImplementationGuide.md)
- [Android Implementation Guide](https://github.com/ethyca/janus-sdk-android/blob/main/AndroidImplementationGuide.md)
- [Flutter Implementation Guide](https://github.com/ethyca/janus-sdk-flutter/blob/main/FlutterImplementationGuide.md)
- [React Native Implementation Guide](https://github.com/ethyca/janus-sdk-react-native/blob/main/ReactNativeImplementationGuide.md)

## Best Practices

1. **Initialization**
   - Initialize the SDK at app launch
   - Handle initialization errors appropriately
   - Ensure that the callback from `initialize()` has executed with a "success" condition before attempting to use Janus

2. **Privacy Experience**
   - Initialization will automatically show any applicable privacy experience, but your application should include privacy settings that allow this to be recalled with `showExperience()`
   - Check `hasExperience` is true before showing any buttons or UI components that call `showExperience()`

3. **Error Handling**
   - Implement proper error handling for network issues
   - Provide fallback user experiences when needed

4. **Region Handling**
   - Region codes are mapped to experiences in Fides by ISO-3166-2. The region provided to the `initialize()` call should adhere to this standard.
   - Set `ipLocation` to true to use IP-based location detection, which avoids device permission requests.
   - If using `ipLocation`, initialize first with defaults, and provide `region` on a secondary initialization if ip location fails (see `JanusError.noRegionProvided` below)
   - **Upcoming:**
     - If `gpsGeolocation` is set to true, JanusSDK will automatically attempt to use GPS-based geolocation from the device to determine the region. If this permission is not allowed and no region was provided, JanusSDK will return `JanusError.noRegionProvided`.
     - On-device GPS geolocation subdivisions may not adhere to ISO-3166-2. JanusSDK will translate these into ISO-3166-2 for regions with applicable legal constraints.
     - If automatic regional detection is not available, provide a manual region override capability and call `initialize()` again after that has completed.

5. **WebView Management**
   - Always call `releaseConsentWebView()` when you're done with a WebView created using `createConsentWebView()`
   - Failure to release WebViews properly can cause memory leaks, as script message handlers need explicit cleanup
   - A good pattern is to call `releaseConsentWebView()` in your view controller's `deinit` method or whenever the WebView is no longer needed
   - For single-page applications, retain the WebView for the app's lifetime; for multi-page applications, release and recreate as needed

## Methods Available Before Initialization

Most SDK methods require initialization to complete successfully before they can be called. However, the following methods can be called **before** the `initialize()` callback completes:

| Method | Description |
|--------|-------------|
| `setLogger(logger)` | Sets a custom logger implementation. Should be called before `initialize()` to capture logs during initialization. |
| `getLocationByIPAddress(callback)` | Performs IP-based location detection. Can be used to determine the user's region before calling `initialize()`, allowing you to provide a `region` parameter if needed. |
| `iabGPPValues` (`getIABGPPValues()` in Flutter and React Native) | Doesn't throw. On Android it returns an empty map (`{}`) until `initialize()` has been called. On iOS it returns the `IABGPP_*` keys already on the device, including keys another consent tool wrote. |
| `applyConsentString(fidesString, completion)` | Doesn't throw, but applies nothing: it reports `invalid` until an experience is loaded. Call it after the `initialize()` callback reports success. |

All other methods require initialization to complete first. Calling them before the `initialize()` callback executes with a "success" condition will throw a `JanusError.notInitialized` exception.

## Core Components

### JanusSDK

The main entry point for integrating consent management capabilities is the JanusSDK object.

**Key Methods/Properties:**
- `initialize(config, callback)`: Configures the SDK and provides platform-specific callbacks for when Janus is initialized or a `JanusError`. After inititialization, any privacy experience that matches the region and property ID will automatically be shown.
- `currentExperience`: Gets the current privacy experience.
- `isTCFExperience`: A boolean indicating whether the current privacy experience is a TCF (Transparency and Consent Framework) experience.
- `hasExperience`: True when there is an experience available for the current region and propertyId.
- `shouldShowExperience`: A boolean indicating whether the privacy experience should be shown to the user. Returns true if a valid experience exists and the users consent is not present or not valid.
- `showExperience()`: Display the consent management interface to the user if `hasExperience` is true.
- `getLocationByIPAddress(callback)`: Performs IP-based location detection and provides the resulting location data through the callback. **This method can be called before initialization** to determine the user's region prior to calling `initialize()`.
- `region`: Returns the region code currently being used by the SDK after initialization.
- `listenerId = addConsentEventListener(listener)`: Attaches to events emitted during key user interactions.
- `removeConsentEventListener(listenerId)`: Removes an event listener.
- `createConsentWebView()`: Creates a platform-specific webview that synchronizes consent state with your mobile application as well as bidirectional support of Events with FidesJS.
- `releaseConsentWebView(webView)`: Properly releases a WebView created with `createConsentWebView()` to prevent memory leaks. Always call this when you're done with a WebView.
- `consent`: Provides the current state of the user's current consent preferences.
- `consentMetadata`: An object containing metadata about the consent, including:
  - `createdAt`: A timestamp indicating when the consent was created.
  - `updatedAt`: A timestamp indicating when the consent was last updated.
  - `consentMethod`: A string indicating how the consent was provided (e.g., "save", "dismiss").
  - `consentChangedAt`: With `consentSync` on, when the person last made a choice themselves (accept, reject, save or acknowledge).

  The native SDKs return `createdAt` and `updatedAt` as dates (`Date` on iOS, `java.util.Date` on Android), and React Native as `Date` objects. The Flutter plugin passes them on differently per platform: `int` milliseconds since the Unix epoch on Android, and ISO 8601 strings on iOS. See "Check Consent Status" in the Flutter guide.
- `fides_string`: The user's current consent string(s) in the format `TC_STRING,AC_STRING,GPP_STRING,NC_STRING` where TC_STRING is the IAB TCF string, AC_STRING is Google's Additional Consent string, GPP_STRING is the IAB GPP string, and NC_STRING is a Base64 encoded string of Notice Consent preferences.
- `iabGPPValues` (`getIABGPPValues()` in Flutter and React Native): The `IABGPP_*` keys on the device. In a US notice experience with GPP enabled, Janus writes them just after each change of choices (usually within a few milliseconds, and up to about a second for the first encode after launch), and at launch for a user who has already chosen when the keys on the device are out of date. While the banner is due again because the experience has notices the user hasn't answered, the previous keys stay until the user answers. Read them on the `gppKeysUpdated` event, not straight after a save, and once after `initialize()` completes.
- `applyConsentString(fidesString, completion)`: Decodes the GPP part of a consent string from another source, such as another consent tool's `IABGPP_HDR_GppString`, and applies it to the notice choices of the current notice experience. It reports `applied` (with the notices a consent lock kept from their decoded value), `unchanged`, `discarded` (a choice was saved or consent cleared while the string was decoded, or the consent engine failed; dismissing the banner doesn't count, since implied consent is not a choice) or `invalid` (the string can't be applied), plus `unknown` in Flutter and React Native for an outcome the wrapper doesn't know (read `consent` to see what is stored, and don't call again with the same string). Applied choices are sent to Fides unless `saveUserPreferencesToFides` is off. It is the only call that decodes a string: `setConsent` never does.
- `clearConsent(clearMetadata)`: Clears all consent data. The optional `clearMetadata` parameter (default: false) determines whether to also clear consent metadata.
- `setConsent(values, fidesString, consentMethod, saveToFides)`: Programmatically writes consent values to native storage without showing the privacy experience UI. Fires an `experienceSelectionUpdated` event to all registered listeners. Use this for bidirectional WebView sync (pushing FidesJS consent back to native) or legacy consent migration. The optional `saveToFides` parameter (default: false) attempts a server sync if an experience is currently loaded.
- `setExternalId(id)`: Sets an app-defined external user identifier (e.g. an Auth0 `sub` or database UUID) that is included in the `BrowserIdentity` of all subsequent consent and notices-served API calls. This lets Fides link consent records to a known user, enabling DSR (data subject request) correlation and consent merging across a user's devices. Call after login; pass `null`/`nil` to clear it on logout. Applies only to subsequent calls — it does not retroactively update records already sent.
- `setExternalId(id, fidesString)`: With `consentSync` on in the configuration, the first call that links the device to an ID sends the choices made on it before sign-in, with the time they were made, and applies the person's choices from `fidesString` (read by your backend from Fides) on the device only. Where the two disagree, the opt-out wins. Later calls with the same ID ignore the string. Call it on each launch, because the ID is held in memory. See "Sync Consent on Login" in the iOS and Android guides.
- `clearIdentity()`: Call at sign-out. It clears the stored consent and the external ID and gives the device a new device ID, so the next person starts fresh. With `consentSync` on, `setExternalId(null)` does the same when an ID is linked, and does nothing otherwise, so it is safe to call on every launch.
- `linkedExternalId`: The external ID the device's consent is linked to, or `null`/`nil` when `consentSync` is off or nothing is linked. For apps that seed their own FidesJS web views with Janus's device ID.
- `setLogger(logger)`: Sets a custom logger implementation for debugging and monitoring SDK operations. Accepts any object that implements the JanusLogger interface (see below). **This method should be called before initialization** to capture logs during the init process.

**Janus Logger Interface:**
A protocol/interface for implementing custom logging functionality. Custom loggers must implement:
- `log(level, message, metadata, error)`: Main logging method that receives:
  - `level`: Log level (verbose, debug, info, warn, error)
  - `message`: The log message string
  - `metadata`: Optional key-value pairs for additional context (constrained to `[String: String]`)
  - `error`: Optional error object for error-level logs (Throwable on Android, Error on iOS)

**Janus Configuration Options:**
- `apiHost`:  🌎 Consent API base URL (REQUIRED). Janus fetches the experience, saves preferences and records notices served under its `/api/v1/` path. Use your Privacy Center URL, which serves that API without authentication
- `privacyCenterHost`: 🏢 Privacy Center URL that Janus loads the TCF experience from (its `/embedded-consent.html` page). When it is empty Janus uses `apiHost`, so it's only needed when `apiHost` isn't the Privacy Center. A host that doesn't serve that page makes the TCF experience close with `load_failed`
- `propertyId`:  🏢 Property identifier for this app (i.e. "FDS-A0B1C2") - optional, defaults to empty. Set it only when your experiences are scoped to a property; the ID, such as `FDS-A0B1C2`, is on the **Properties** page in the Admin UI
- `ipLocation`: 📍 Use IP-based location detection - defaults to true
- `region`: ISO-3166-2 region code - defaults to empty. When set, Janus uses this region and skips IP location detection, whatever `ipLocation` says. With `ipLocation` off, it is the region Janus uses, and leaving it empty fails with `noRegionProvided`
- `fidesEvents`: Whether or not to map JanusEvents to FidesJS events in managed Consent WebViews - defaults to true
- `autoShowExperience`: 🚀 Automatically show privacy experience after initialization if shouldShowExperience is true - defaults to true
- `saveUserPreferencesToFides`: 💾 Save user preferences to Fides via privacy-preferences API - defaults to true
- `saveNoticesServedToFides`: 💾 Save notices served to Fides via notices-served API - defaults to true
- `consentFlagType`: 🎯 The format for consent values returned by external interfaces - defaults to boolean (options: "boolean", "consentMechanism")
- `consentNonApplicableFlagMode`: 🔄 Controls how non-applicable privacy notices are handled in consent objects - defaults to omit (options: "omit", "include")
- `enableATT` (`enableAtt` in Flutter): 📲 Request Apple ATT permission before showing the privacy experience - defaults to false (iOS only)
- `enableBannerMode`: 🪧 Show `banner_and_modal` experiences as a compact banner before the full modal - defaults to false

> **Note:** For full TCF support, the JanusSDK requires a minimum version of 2.59.1 for the Fides privacy-center image

### Integrations Support

Integrations such as Shopify, GTM, and BlueConic are managed through webviews. Events are fired from Janus to Fides in any open webviews created by `createConsentWebView`, allowing integrations to work intrinsically as configured by FidesJS in the webview.

`fidesEvents` must be set to true for JanusEvents to fire integrations in managed Consent WebViews, however, FidesJS events *will* propagate between managed Consent WebViews regardless of this setting.

## Bidirectional Event Binding

When using a WebView created with `createConsentWebView()`, the JanusSDK establishes a bidirectional event binding between your native app and the FidesJS running in the WebView:

1. **Events from JanusSDK to FidesJS:**
   - When consent values are updated in the native app, the changes are automatically propagated to FidesJS in the WebView.
   - FidesJS in the WebView receives these events and updates its own state accordingly, triggering any FidesJS event listeners in the web content.
   - This ensures that web content in your WebViews always reflects the current consent state managed by JanusSDK.

2. **Events from FidesJS to JanusSDK:**
   - When a user interacts with FidesJS UI components in the WebView (accepting cookies, changing preferences, etc.), FidesJS dispatches events.
   - The JanusSDK listens for these FidesJS events and converts them to corresponding JanusEvents.
   - These JanusEvents are then dispatched to all registered event listeners in your native app through `Janus.addConsentEventListener()`.
   - When consent values are updated in FidesJS, JanusSDK automatically captures these changes and updates its internal consent storage.

This bidirectional binding ensures that consent state remains synchronized between your native app and any WebViews, regardless of where the user manages their consent preferences.

## Events

### JanusSDK Event Lifecycle

The following events are dispatched by JanusSDK as part of its native lifecycle, independent of any WebView interaction:

| JanusSDK Lifecycle          | JanusEvent Type               | Description                                                    |
|-----------------------------|-------------------------------|----------------------------------------------------------------|
| `showExperience()`          | `experienceShown`             | The native consent experience is displayed                     |
| Native UI interaction       | `experienceInteraction`       | User interacts with elements in the native consent UI          |
| Native experience closed    | `experienceClosed`            | The native consent experience is dismissed                     |
| Native consent updating     | `experienceSelectionUpdating` | User's consent selection is being processed                    |
| Native consent updated      | `experienceSelectionUpdated`  | User's consent has been saved and applied (also fired by `setConsent()`) |
| WebView consent updated     | `consentUpdatedFromWebView`   | Consent selection has been updated in a WebView and saved      |
| GPP keys written            | `gppKeysUpdated`              | Janus wrote the `IABGPP_*` keys, after the update event of the change they encode. Not fired by `clearConsent()` |

#### Event Details

- `experienceInteraction`: Contains a `<string,bool>` key-value pair indicating the element clicked and its toggle state.
- `experienceClosed`: Contains a string identifying how the experience was dismissed. On iOS, a TCF overlay that was shown because consent was needed closes when a host `setConsent()` update supplies that consent, and reports `consent_updated`; an overlay the user opened to change their choices stays open. A user-initiated TCF close reports `tcf_closed`. A TCF experience that never becomes usable reports `load_failed` (the page failed to load, or loaded without fides.js; the page comes from `privacyCenterHost`, or from `apiHost` when `privacyCenterHost` is empty, and that host must serve the Privacy Center) or `load_timeout` (nothing settled the load within 30 seconds); the SDK also logs the URL at error level.
- `experienceSelectionUpdating`: Contains the user's intended consent collection.
- `consentUpdatedFromWebView`: Contains the updated consent values from the WebView.
- `gppKeysUpdated`: Carries no detail. Read `iabGPPValues` (`getIABGPPValues()` in Flutter and React Native) or the fides string when it fires. It fires each time Janus writes keys (after a change of choices, an applied string, or a rewrite at launch), possibly with the same string as before, and follows `experienceSelectionUpdated`, or `consentUpdatedFromWebView` for a choice saved in a WebView. It doesn't fire on `clearConsent()`, so refresh or reconfigure your ad SDKs yourself after clearing, nor at a launch where the keys are already current. Register the listener before `initialize` and read the keys once after `initialize` completes: that read may be empty, or may still hold the keys from before a change at launch; when Janus rewrites them, the new keys arrive with the event.

## Global Privacy Platform (GPP)

In a US notice experience with GPP enabled in Fides, Janus writes the IAB GPP string and the `IABGPP_*` keys (`IABGPP_HDR_Version`, `IABGPP_HDR_Sections`, `IABGPP_HDR_GppString`, `IABGPP_GppSID` and one `IABGPP_<id>_String` per section) to `UserDefaults.standard` on iOS and the default SharedPreferences on Android, so ad SDKs that read the IAB in-app keys get the user's US choices. Janus builds the string on the device with the same code FidesJS uses on the web. There is no SDK switch: the experience's GPP settings decide. In a TCF experience with **Enable TC string** on, the keys hold GPP section 2, built from the stored TC string as FidesJS builds it.

- **Choices first, keys after.** A save stores the choices and removes the old keys at once; the new keys follow shortly after (usually within a few milliseconds, and up to about a second for the first encode after launch), announced by `gppKeysUpdated`. Refresh ads on that event. Register the listener before `initialize`, and read the keys once after `initialize` completes.
- **Default keys before a choice.** At launch, for a user who hasn't chosen, Janus writes the keys FidesJS publishes before a choice when the experience has GPP on and either every top-level notice defaults to opted in or the experience's component is a modal, headless or consent form. Nothing is stored as a choice and the banner still shows. Janus writes no default keys while another consent tool's `IABGPP_*` keys are on the device, which it leaves alone until the user's first choice in Janus, or while `IABUSPrivacy_String` records an opt-out of sale. To carry an earlier choice over, pass the old `IABGPP_HDR_GppString` to `applyConsentString` once, after `initialize`.
- **Web views build their own string.** The consent strings Janus gives pages have no GPP part, in a TCF experience too, and the TC, AC and notice parts are kept. Each page's FidesJS builds its own GPP string: from the notice choices, and in a TCF experience from the TC part.

Each implementation guide has a "Global Privacy Platform (GPP)" section with the platform's code, the outcomes of `applyConsentString`, the migration recipe and troubleshooting.

### Events Propagated From FidesJS to JanusSDK

When a user interacts with FidesJS in a WebView created with `createConsentWebView()`, the following FidesJS events are mapped to JanusEvents and dispatched by JanusSDK:

| FidesJS Event        | Mapped to JanusEvent Type          | Description                                                   |
|----------------------|------------------------------------|---------------------------------------------------------------|
| `FidesInitializing`  | `webviewFidesInitializing`         | FidesJS is beginning to initialize in the WebView             |
| `FidesInitialized`   | `webviewFidesInitialized`          | FidesJS has completed initialization in the WebView           |
| `FidesUIShown`       | `webviewFidesUIShown`              | A FidesJS UI component (banner, modal) is displayed           |
| `FidesUIChanged`     | `webviewFidesUIChanged`            | User changes preferences in the FidesJS UI                    |
| `FidesModalClosed`   | `webviewFidesModalClosed`          | FidesJS modal is closed                                       |
| `FidesUpdating`      | `webviewFidesUpdating`             | FidesJS begins updating user's consent preferences            |
| `FidesUpdated`       | `webviewFidesUpdated`              | FidesJS has updated and saved user's consent preferences      |

### Events Propagated From JanusSDK to FidesJS

If `fidesEvents` is set to true in the configuration (defaults to true), when events are dispatched by the JanusSDK in the native app, they fire these corresponding FidesJS events in active WebViews created with `createConsentWebView()`:

| JanusEvent Type              | Mapped to FidesJS Event    |
|------------------------------|----------------------------|
| `experienceShown`            | `FidesUIShown`             |
| `experienceInteraction`      | `FidesUIChanged`           |
| `experienceClosed`           | `FidesModalClosed`         |
| `experienceSelectionUpdating`| `FidesUpdating`            |
| `experienceSelectionUpdated` | `FidesUpdated`             |

Events propagated from JanusSDK to FidesJS include a `source` attribute with the value `"JanusSDK"`. This allows web components to identify the origin of events and prevent potential event loops. If you have custom event handling logic in your web components, you can check for this attribute to distinguish between events naturally occurring in FidesJS and those propagated from the native JanusSDK.

For example, in JavaScript:
```javascript
window.addEventListener("FidesUpdated", (event) => {
  if (event.detail && event.detail.source === "JanusSDK") {
    // Event was propagated from the native JanusSDK
  } else {
    // Event originated from FidesJS in the WebView
  }
});
```

This ensures that consent state and UI interactions remain synchronized between the native app and any web content in WebViews.

## Error Handling

The SDK provides detailed error types via `JanusError`:
- `invalidConfiguration`: Invalid SDK configuration provided during initialization on the callback
- `notInitialized`: Thrown as an exception if a method is called before the initialize callback completes (except for `setLogger()` and `getLocationByIPAddress()`, which can be called before initialization—see "Methods Available Before Initialization" above)
- `networkError`: Provided during initialization on the callback, or thrown as an exception during API operations
- `authenticationFailed`: Provided during initialization on the callback if API credentials are invalid
- `apiError`: Provided during initialization on the callback, or thrown as an exception when the API returns an error
- `invalidRegion`: Provided during initialization on the callback if an unsupported region code is provided
- `invalidExperience`: Provided during initialization on the callback if experience data is invalid or missing
- `noRegionProvided`: Provided during initialization on the callback if no region is provided and IP location detection fails or is disabled

These errors are returned through the initialization callback's error parameter, which should be checked and handled appropriately.