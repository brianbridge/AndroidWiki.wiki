## 8.0
### Translucent Activity Orientation
Setting ```android:screenOrientation``` attribute to Activity which style ```android:windowIsTranslucent``` is true may cause the app crash.

#### Issue
```xml
<activity
  android:name=".MainActivity"
  android:screenOrientation="portrait"
  android:theme="@style/AppTheme.Translucent"/>

<style name="AppTheme.Translucent">
  <item name="android:windowIsTranslucent">true</item>
</style>
```

#### Solution
```xml
<activity
  android:name=".MainActivity"
  android:theme="@style/AppTheme.Translucent"/>
```
```java
@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  if (android.os.Build.VERSION.SDK_INT < Build.VERSION_CODES.O) {
    setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_PORTRAIT);
  }
}
```