Here is the summaries of the Android Version Changes since Android 4.4 (KitKat)
## Android Pie
### Versions: 9.0 API 28 ([Official Document](https://developer.android.com/about/versions/pie/android-9.0))
#### Highlights
* Indoor positioning with Wi-Fi RTT
* Display cutout support (get real visible area from edge-to-edge device, e.g. M head phone)
* Notification support image
* Notification channel settings simplifies
* Multi-camera APIs
* ImageDecoder for drawables and bitmaps (better image loading)
* AnimatedImageDrawable for .gif & .webp
* Neural Networks API updates
* Android Protected Confirmation (Want to ensure user accepted statements? Go for this)
* Unified biometric authentication dialog (Official biometric prompt dialog)
* Hardware security module (need further investigation)
* Several Important and useful scurity feature

## Android Oreo
### Versions: 8.1 API 27 ([Official Document](https://developer.android.com/about/versions/oreo/android-8.1))
#### Highlights
* Neural Networks API
* Autofill framework updates
* Added two error codes to Fingerprint system
* [Cryptography updates](https://developer.android.com/about/versions/oreo/android-8.1#crypto)

### Versions: 8.0 API 26 ([Official Document](https://developer.android.com/about/versions/oreo/android-8.0))
#### Highlights
* Picture-in-Picture mode online
* Notification System Updates(most important! channel property is now mandatory)
* Autofill framework
* Downloadable fonts & xml fonts
* Autosizing TextView
* [Adaptive icons](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive) (different launch icon depends on OEM)
* Wide gamut images support (In other words, display photo more beautiful)
* [WebView APIs update](https://developer.android.com/guide/webapps/managing-webview) (Advance WebView Config)

## Android Nougat
### Versions: 7.1 API 25 ([Official Document](https://developer.android.com/about/versions/nougat/android-7.1))
#### Highlights
* [App Shortcuts](https://developer.android.com/about/versions/nougat/android-7.1#shortcuts)
* Round Icon Resources
* Can fire ACTION_MANAGE_STORAGE Intent to ask user free space for your app
* Demo User Hint (you can do stuff only in demo env)

### Versions: 7.0 API 24 ([Official Document](https://developer.android.com/about/versions/nougat/android-7.0))
#### Highlights
* [Multi-window Support](https://developer.android.com/about/versions/nougat/android-7.0#multi-window_support)
* [Notification System Updates](https://developer.android.com/guide/topics/ui/notifiers/notifications)
* Recommended to use SurfaceView instead of TextureView due to the battery saving performance
* Custom [Tile](https://developer.android.com/reference/android/service/quicksettings/Tile) for your app in Quick Settings Panel
* Mutli-locale system
* Chrome v51 or above start support to render WebView
* Javascript injection should execute after the web page has started to load now
* [Network Security Config](https://developer.android.com/about/versions/nougat/android-7.0#network_security_config)
* APK Signature Scheme v2
* [Scoped Directory Access](https://developer.android.com/about/versions/nougat/android-7.0#scoped_directory_access)
* [Sustained Performance API](https://developer.android.com/about/versions/nougat/android-7.0#sustained_performance_api) (For long run app)
* VR Support
* [Virtual Files](https://developer.android.com/about/versions/nougat/android-7.0#virtual_files)
* Set default focus view on create by android:focusedByDefault
* New StrictMode detectors (advance debug helper)
* [Native cache data](https://developer.android.com/about/versions/oreo/android-8.0)
* Content provider paging (advantage to load large number of local files)
* JobScheduler improvements (important for new [background execution limits](https://developer.android.com/about/versions/oreo/android-8.0-changes) mechanism)
* Support apart of Java8

## Android Marshmallow
### Versions: 6.0 API 23 ([Official Document](https://developer.android.com/about/versions/marshmallow))
#### Highlights
* [Runtime Permissions](https://developer.android.com/about/versions/marshmallow/android-6.0-changes#behavior-runtime-permissions)
* Moving away from OpenSSL to BoringSSL
* [Updated to access to hardware identifier](https://developer.android.com/about/versions/marshmallow/android-6.0-changes#behavior-hardware-id)
* [Text Selection](https://developer.android.com/about/versions/marshmallow/android-6.0-changes#behavior-text-selection)
* Android Keystore System Updated
* USB are now set to charge-only mode by default
* [Android for Work Changes](https://developer.android.com/about/versions/marshmallow/android-6.0-changes#behavior-afw) (Some kind of Managed Profile)
* Doze, battery saving mechanism

## Android Lollipop
### Versions: 5.0 API 21, 5.1 API 22 ([Official Document](https://developer.android.com/about/versions/lollipop))
#### Highlights
* [Notification system update](https://developer.android.com/about/versions/android-5.0-changes#BehaviorNotifications)
* 64-Bit support in the Android NDK
* [Service Binding](https://developer.android.com/about/versions/android-5.0-changes#BindService)
* App independent permission system online
* Lockscreen widget support removed
* Support for managed profiles

#### Support for managed profiles
Check intent accessibility before you use it
```java
Intent intent = new Intent(AlarmClock.ACTION_SET_TIMER);
if (intent.resolveActivity(getPackageManager()) != null) {
  // ok to access through managed profile
} else {
  // exception case
}
```
Use FileProvider to resolve file instead of using file: path

Get file
```java
File file = new File(uri);
```
Share file
```java
Uri uri = FileProvider.getUriForFile(getContext(),
        "com.github.pingkiuho.fileprovider", fileToShare);
```

## Android KitKat
### Versions: 4.4 API 19 ([Official Document](https://developer.android.com/about/versions/android-4.4))
#### Highlights
* Access external storage required permission
* If you call methods on WebView, you need to use [runOnUiThread()](https://developer.android.com/reference/android/app/Activity#runOnUiThread(java.lang.Runnable)) to switch back to UI thread
* Added [shouldOverrideUrlLoading()](https://developer.android.com/reference/android/webkit/WebViewClient#shouldOverrideUrlLoading(android.webkit.WebView,%20java.lang.String)) to WebViewClient for custom URL handling