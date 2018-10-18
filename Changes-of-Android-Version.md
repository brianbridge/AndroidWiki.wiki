Here is the summaries of the Android Version Changes since Android 4.4 (KitKat)
## Android 4.4 (KitKat API 19)
[Official Document](https://developer.android.com/about/versions/android-4.4)

Highlighted Behavior Changes:
* Access external storage required permission
* If you call methods on WebView, you need to use [runOnUiThread()](https://developer.android.com/reference/android/app/Activity#runOnUiThread(java.lang.Runnable)) to switch back to UI thread
* Added [shouldOverrideUrlLoading()](https://developer.android.com/reference/android/webkit/WebViewClient#shouldOverrideUrlLoading(android.webkit.WebView,%20java.lang.String)) to WebViewClient for custom URL handling