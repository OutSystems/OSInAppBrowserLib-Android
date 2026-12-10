# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.1]

### Fixes

- Use a library-scoped `FileProvider` authority (`${applicationId}.osinappbrowser.fileprovider`) and XML resource (`osinappbrowser_file_paths`), so it no longer collides with the host app's standard `${applicationId}.fileprovider` / `@xml/file_paths`. The collision left the library's provider with no authority, crashing with `Provider must have a non-empty authority` ([#71](https://github.com/OutSystems/OSInAppBrowserLib-Android/issues/71), [ionic-team/capacitor-os-inappbrowser#124](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/124)).

## [3.0.0]

### Fixes

- Stop declaring `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` in the library manifest, and only request the location permissions that the host app declared ([RMET-5643](https://outsystemsrd.atlassian.net/browse/RMET-5643)).

## [2.1.2]

### Fixes

- Use a library-scoped `FileProvider` authority (`${applicationId}.osinappbrowser.fileprovider`) and XML resource (`osinappbrowser_file_paths`), so it no longer collides with the host app's standard `${applicationId}.fileprovider` / `@xml/file_paths`. The collision left the library's provider with no authority, crashing with `Provider must have a non-empty authority` ([#71](https://github.com/OutSystems/OSInAppBrowserLib-Android/issues/71), [ionic-team/capacitor-os-inappbrowser#124](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/124)).

## [2.1.1]

### Chores

- Update dependencies and build tooling (AGP 8.13.0, androidx libraries, coroutines 1.9.0, gson, test libraries).

### BREAKING CHANGES

- Location access for pages loaded in the WebView no longer works by default. Apps that need it must declare `ACCESS_COARSE_LOCATION` and/or `ACCESS_FINE_LOCATION` in their own manifest. If neither is declared, geolocation requests from pages are denied.

## [2.1.0]

### Features

- Add `successUrlPatterns` WebView option: a list of regex patterns checked against each finished page load, closing the browser natively as soon as one matches, independent of whether the host app's WebView is able to react to the completion event ([RMET-5394](https://outsystemsrd.atlassian.net/browse/RMET-5394)).

### Fixes

- Keep the main app process active while the WebView is in the foreground, by binding it to the WebView's process. Without this, Android can freeze the main process during a browser session, so browser events stop being processed and the app never reacts to the page finishing ([RMET-5394](https://outsystemsrd.atlassian.net/browse/RMET-5394)).
- Fire `browserClosed` only when the Custom Tab actually terminates, using `ActivityResultLauncher` instead of inferring closure from `TAB_HIDDEN`. Prevents the event from firing prematurely when the tab is minimized to Picture-in-Picture or the app is backgrounded. This fix applies to Android 14 and higher, on older versions the previous behavior is preserved because the `ActivityResult` callback is not reliably delivered when the tab is dismissed from Picture-in-Picture.

## [2.0.3]

### Fixes

- Preserve all `accept` MIME types and extensions from the WebView file chooser instead of collapsing them into a single guessed category, so inputs like `accept="image/*,application/pdf,application/msword"` correctly offer every accepted type in the picker instead of silently dropping non-image/video types. Also fixes a bug where combining `<input capture>` with a documents-only `accept` list would silently cancel the file chooser instead of opening it ([RMET-5438](https://outsystemsrd.atlassian.net/browse/RMET-5438) + [RPM-7140](https://outsystemsrd.atlassian.net/browse/RPM-7140)).

## [2.0.2]

### Fixes

- Send the `BrowserFinished` event from `onDestroy`, so it is no longer lost when the WebView is closed while the app is in the background. Previously the event was only sent from `onStop`, which Android skips when `finish()` is called on an already stopped activity, leaving the browser closed without notifying the app and blocking any new browser from opening until app restart ([RMET-5394](https://outsystemsrd.atlassian.net/browse/RMET-5394)).

## [2.0.1]

### Fixes

- Explicitly grant `FLAG_GRANT_READ_URI_PERMISSION` and `FLAG_GRANT_WRITE_URI_PERMISSION` when launching the photo/video capture intents from the WebView file chooser, required for Android 18's implicit URI grant restriction ([RMET-5241](https://outsystemsrd.atlassian.net/browse/RMET-5241)).

## [2.0.0]

### Fixes

- Isolate WebView local storage and cookies from the main app by default on Android 28+ [RMET-4918](https://outsystemsrd.atlassian.net/browse/RMET-4918)

### BREAKING CHANGES

- WebView storage is now isolated by default on Android 28+. Apps that need to share the main app WebView's `localStorage` or cookies must set `isIsolated` to `false`.

## [1.6.2]

### Fixes

- Replace HEAD / GET request for checking if file is PDF, with WebKit's [DownloadListener](https://developer.android.com/reference/android/webkit/DownloadListener). This makes sure that for non-PDF urls, no extra request is done [RMET-5141](https://outsystemsrd.atlassian.net/browse/RMET-5141) / [RPM-6744](https://outsystemsrd.atlassian.net/browse/RPM-6744)

## [1.6.1]

### Fixes

- Do not show error when web page has a resource that is unresolvable [RMET-4937](https://outsystemsrd.atlassian.net/browse/RMET-4937)

## [1.6.0]

### Features

- Allow for photo and video capturing, and filter for media type for file uploads (`onShowFileChooser`) [RMET-4466](https://outsystemsrd.atlassian.net/browse/RMET-4466)

## [1.5.0]

### Features

- Add support for PDF files in the WebView via PDF.js [RMET-2053](https://outsystemsrd.atlassian.net/browse/RMET-2053)

## [1.4.1]

### Features

- Added support for predictive back navigation for Android 13+ (https://outsystemsrd.atlassian.net/browse/RMET-4335)

### Fixes

- Migrate back button navigation on `OSIABWebViewActivity` to support apps targeting Android 16 (https://outsystemsrd.atlassian.net/browse/RMET-4335)

## [1.4.0]

### Features

- Add support for passing custom headers to `WebView` (only for the openInWebView option). [RMET-4287](https://outsystemsrd.atlassian.net/browse/RMET-4287).

### Chores

- Migrate publishing from OSSRH to Central Portal (https://outsystemsrd.atlassian.net/browse/RMET-4217)

## 1.3.0

### Features

- Add `onBrowserPageNavigationCompleted` event callback to WebView (https://outsystemsrd.atlassian.net/browse/RMET-4121)

### Chores

- Update `publish-android` workflow to publish library under io.ionic.libs (https://outsystemsrd.atlassian.net/browse/RMET-3982)

## 1.2.1

- Remove unnecessary permissions from AndroidManifest (https://outsystemsrd.atlassian.net/browse/RMET-3987)

## 1.2.0

- Bump Kotlin and Gradle versions (https://outsystemsrd.atlassian.net/browse/RMET-3887)

## 1.1.0

### Features
- Handle Edge-to-Edge on all Android versions.

## 1.0.2

### Fixes
- Fix issue where the custom tabs browser wasn't being closed when navigating back to the app (https://outsystemsrd.atlassian.net/browse/RMET-3684)
- Fix race condition that caused the `BrowserFinished` event to not be fired in some instances with the system browser.

## 1.0.1

### Fixes
- Fix issue where some URLs weren't being open in Custom Tabs and the External Browser (https://outsystemsrd.atlassian.net/browse/RMET-3680)

## 1.0.0

### Fixes
- Fix position of elements in bottom toolbar when `isLeftRight` is true in `OpenInWebView` (https://outsystemsrd.atlassian.net/browse/RMET-3560)

### Features
- Add `Close` feature for WebView and System Browser (https://outsystemsrd.atlassian.net/browse/RMET-3428).
- Add permissions requests and opening file chooser to `OpenInWebView` feature (https://outsystemsrd.atlassian.net/browse/RMET-3534).
- Add error and loading screens for `OpenInWebView` feature (https://outsystemsrd.atlassian.net/browse/RMET-3492).
- Add browser events to `OpenInSystemBrowser` feature (https://outsystemsrd.atlassian.net/browse/RMET-3431).
- Add `OpenInSystemBrowser` (https://outsystemsrd.atlassian.net/browse/RMET-3424).
- Add UI customizations to`OpenInWebView` (https://outsystemsrd.atlassian.net/browse/RMET-3490).
- Add `OpenInWebView` with current features and default
  UI (https://outsystemsrd.atlassian.net/browse/RMET-3426).
- Add browser events to `OpenInWebView` feature (https://outsystemsrd.atlassian.net/browse/RMET-3432).
- Add `OpenInExternalBrowser` (https://outsystemsrd.atlassian.net/browse/RMET-3422).

### Chores
- Add content to `README` (https://outsystemsrd.atlassian.net/browse/RMET-3473).
