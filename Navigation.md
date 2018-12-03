# Navigation Architecture Component
## Let's Jump Into It!
Navigation Architecture Component (下稱 NAC) 是 Android Jetpack 其中一員，主要是為了簡化傳統的切換版面的 Coding。以往我們會將 User 看到的版面稱為 Screen，Page 或者其他更奇特的稱呼。但在 NAC 中，我們統一稱為 Destination。

Destination 一般會使用 Fragments，但其實還可以使用以下幾個 Component：
* Activities
* Navigation graphs 或 subgraphs
* [Custom destination types](https://developer.android.com/topic/libraries/architecture/navigation/navigation-add-new)

NAC 有不少強大的功能，下面說重點：
* 簡潔處理 deep linking
* 保證 destination 之間傳送 data 的 type safety 
* Navigation routes 可以在 Android Studio 3.2+ 圖像化

## 來說一下 Android Developers 提到的「Principles」
* **Fixed start destination**<br>
其實就是在說 App 只能有一個 starting point，類似 splash screen。Register page 就不是 start destination了，因為下次開 App 會變成 login page。
<br><br>
* **Navigation state should be represented via a stack of destinations**<br>
Navigation stack 是 First in last out 的原理。
<br><br>
* **The Up button never exits your app**<br>
Action bar 左向的 up button 只會去到最初的 starting destination 然後消失
<br><br>
* **Up and Back are identical within your app's task**<br>
其實不太明白是什麼意思。大概可能是在說 up 跟 back 的 action 只會影響所在的 task (注意是 task 不是 app)。
<br><br>
* **Deep linking and navigating to a destination should yield the same stack**<br>
同樣是在說 navigation stack 是 First in last out 的原理。不論 deep link 帶 user 到那，從那裡來，回去的時間就回去上一個 destination。不過如果是 form 的時候，不應該讓 user 回上一頁，Android Developers 沒說明應該怎樣處理，估計是回上一個 destination 時立即再回上一個？<br>
另外做 deep linking 時應該將之前的 navigation stack 清空

## 實驗開始！
事實上 Android Developers 已經有一個 [Codelab](https://codelabs.developers.google.com/codelabs/android-navigation) 帶大家熟習 NAC。所以下面只是我的學習筆記，要詳盡的請去看 [Codelab](https://codelabs.developers.google.com/codelabs/android-navigation) 或 documents。
### 踏入新世界的第一步
要享受 NAC 帶動的快感，當然要啟用 Navigation Editor。Perference > Experimental > Enable Navigator Editor。

這個時候你需要先認識三個 component：
* **Navigation Graph** - 就是 App 版面路線，新的一種 XML resourse。
* **NavHostFragment** - 用來顯示 destination
* **NavController** - 用來控制 NavHostFragment 切換版面

你可能已經發現，NavHostFragment 非常像我們一般在 Activities 中使用的 Fragments，而 NavController 就是Activities。
不過這文章不會深入研究底層是什麼，一來沒必要，二來我們更應該先專心學識如何應用他們。

### Navigation Editor
基本上就是 Android 版的 Story Board，不過在開發上的相容性高很多。除了圖像編輯外，還可以用文字編輯，模式切換跟 Layout Editor 一樣。

#### 選取 destination 時可設定的項目<br>
![](https://codelabs.developers.google.com/codelabs/android-navigation/img/4a12227179a0c8cb.png)<br>
圖片來源：Codelabs - Android Navigation<br>

#### 選取 action 即導線時可設定的項目<br>
![](https://codelabs.developers.google.com/codelabs/android-navigation/img/33f82b6a6033ef77.png)<br>
圖片來源：Codelabs - Android Navigation<br>

### 建立新的 destination
兩個方法建立。圖像或文字編輯。
```xml
<fragment
    android:id="@+id/settings_dest"
    android:name="com.example.android.codelabs.navigation.SettingsFragment"
    android:label="@string/settings"
    tools:layout="@layout/settings_fragment" />
```
![](https://codelabs.developers.google.com/codelabs/android-navigation/img/3288abad80e4534f.png)<br>
圖片來源：Codelabs - Android Navigation<br>

### 建立用來裝 NavHostFragment 的 Activity
看到 ```<fragment>``` 中的 attrs，大概已經理解到 NavHostFragment 的設定。<br>
<br>
```android:name``` 指名它是 NavHostFragment。<br>
```app:navGraph``` 選擇路線圖。<br>
```app:defaultNavHost``` 設定是否 default host，true 的話會將 back button 綁到這個 host。<br>

```xml
<LinearLayout
    .../>
    <fragment
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:id="@+id/nav_host_fragment"
        android:name="androidx.navigation.fragment.NavHostFragment"
        app:navGraph="@navigation/mobile_navigation"
        app:defaultNavHost="true"
        />
</LinearLayout>
```

### 取得重要的 NavController
要做任何 navigation 的動作時，必須使用 NavController。根據上面的例子，由於使用 NavHostFragment，那當然從 Fragment 上取出 NavController。
```kotlin
val host: NavHostFragment = supportFragmentManager.findFragmentById(R.id.my_nav_host_fragment) as NavHostFragment? ?: return
val navController = host.navController
```
如果不是用 Fragment 做 host 的話，還有下面兩個地方可以取得 NavController。
```kotlin
View.findNavController()
Activity.findNavController(viewId: Int)
```

### 用 NavController 做版面切換
```kotlin
// maunally navigate
NavController.navigate(R.id.next_dest)

// create an OnClickListener via Navigation.createNavigateOnClickListener(@IdRes destId: int, bundle: Bundle)
button?.setOnClickListener(
    Navigation.createNavigateOnClickListener(R.id.next_dest, null)
)
```

### 轉頁動畫
跟以往一樣，建立一堆 anim resource。<br>
![](https://codelabs.developers.google.com/codelabs/android-navigation/img/7ee74e2d1b304273.png)<br>
圖片來源：Codelabs - Android Navigation<br>

使用 NavOptions 設定動畫
```kotlin
val options = navOptions {
    anim {
        enter = R.anim.slide_in_right
        exit = R.anim.slide_out_left
        popEnter = R.anim.slide_in_left
        popExit = R.anim.slide_out_right
    }
}
button?.setOnClickListener {
    findNavController().navigate(R.id.next_dest, null, options)
}
```
### 使用 Actions 做 navigate
![](https://codelabs.developers.google.com/codelabs/android-navigation/img/82f00bfa471bd0ff.png)<br>
圖片來源：Codelabs - Android Navigation<br>

先再一句總結，盡量用 Actions 做 navigate。原因在於 Actions 是預先在 Navigate Graph 設定好，在 Navigate Editor 中可以把 business flow 看得一清二楚。另外 Actions 也提供了很多 navigate 上用到的 logic，例如使用 ```app:popUpTo``` attr 去設定該 Action 會一直 pop back-stack 直到指名的 destination。

Navigate Graph 是這樣子
```xml
<fragment
    android:id="@+id/home_dest"
    android:name="com.example.android.codelabs.navigation.HomeFragment"/>

<fragment
    android:id="@+id/flow_step_one_dest"
    android:name="com.example.android.codelabs.navigation.FlowStepFragment">

    <action
        android:id="@+id/next_action"
        app:destination="@+id/flow_step_two_dest
        app:enterAnim="@anim/slide_in_right"
        app:exitAnim="@anim/slide_out_left"
        app:popEnterAnim="@anim/slide_in_left"
        app:popExitAnim="@anim/slide_out_right">
    </action>
</fragment>

<fragment
    android:id="@+id/flow_step_two_dest"
    android:name="com.example.android.codelabs.navigation.FlowStepFragment">
    <action
        android:id="@+id/next_action"
        app:popUpTo="@+id/home_dest">
    </action>
</fragment>
```

轉頁的 code
```kotlin
button?.setOnClickListener(Navigation.createNavigateOnClickListener(R.id.next_action, null))
```

### 用 Safe Args pass data
Safe Args 是一個 plugin，修復一直無辦法確保 args 中 data type 的問題。其原理就是根據 Navigate Graph 中 destination 的設定去 generate Args class。

#### Plugin 當然要先 import!
app/build.gradle
```groovy
apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
apply plugin: 'androidx.navigation.safeargs'

android { 
   //...
}
```

#### 在 destination 中加入預設的 args
```xml
<fragment
    android:id="@+id/flow_step_one_dest"
    android:name="com.example.android.codelabs.navigation.FlowStepFragment"
    tools:layout="@layout/flow_step_one_fragment">
    <argument
        android:name="flowStepNumber"
        app:argType="integer"
        android:defaultValue="1"/>

    <action...>
    </action>
</fragment>
```

#### 在 code 中使用
```kotlin
// sender
button?.setOnClickListener{
    val action = HomeFragmentDirections.nextAction()
    action.setFlowStepNumber(1)
    findNavController().navigate(action)
}

// receiver
val safeArgs = FlowStepFragmentArgs.fromBundle(arguments)
val flowStepNumber = safeArgs.flowStepNumber
```

### 用 Menus，Drawers 或 Bottom Navigation 做 navigate
這裡所有的 navigation 都是靠 NavigationUI 來實現。

#### Menus
機制就是靠相同的 menu item id 跟 destination id 來配對
```xml
<!-- destination xml -->
<fragment
    android:id="@+id/settings_dest"
    android:name="com.example.android.codelabs.navigation.FlowStepFragment"/>

<!-- menu xml -->
<item
    android:id="@+id/settings_dest"
    android:icon="@drawable/ic_settings"
    android:menuCategory="secondary"
    android:title="@string/settings" />
```

```kotlin
override fun onOptionsItemSelected(item: MenuItem): Boolean {
    return item.onNavDestinationSelected(findNavController(R.id.my_nav_host_fragment))
            || super.onOptionsItemSelected(item)
}
```

#### Bottom Navigation
跟 Menus 的方法同理 (因為同樣是用 menu xml，所以我估計用 custom menu item view 就要用手動方式 call navigate())。
```xml
<!-- layout xml-->
<com.google.android.material.bottomnavigation.BottomNavigationView
    android:id="@+id/bottom_nav_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:menu="@menu/bottom_nav_menu" />

<!-- menu xml -->
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@id/home_dest"
        android:icon="@drawable/ic_home"
        android:title="@string/home" />
    <item
        android:id="@id/deeplink_dest"
        android:icon="@drawable/ic_android"
        android:title="@string/deeplink" />
</menu>
```
```kotlin
private fun setupBottomNavMenu(navController: NavController) {
    val bottomNav = findViewById<BottomNavigationView>(R.id.bottom_nav_view)
    bottomNav?.setupWithNavController(navController)
}
```

#### Navigation Drawer
還是利用 menu xml 做配對。老實說，在真正的 production 上，大多都要用上 custom view，感覺有點雞肋。

##### 建立 menu item
```xml
<item
    android:id="@+id/settings_dest"
    android:icon="@drawable/ic_settings"
    android:title="@string/settings" />
```

##### 連結 NavigationView 跟 NavController。
```kotlin
private fun setupNavigationMenu(navController: NavController) {
    val sideNavView = findViewById<NavigationView>(R.id.nav_view)
    sideNavView?.setupWithNavController(navController)
}
```

##### 連結 ActionBar 跟 NavController 後：
* 將 destination 的 label 顯示為 ActionBar title 
* 除最初的 destination ，顯示 up button
* 在最初的 destination 顯示 drawer icon 
```kotlin
private fun setupActionBar(navController: NavController) {
    drawerLayout = findViewById(R.id.drawer_layout)
    setupActionBarWithNavController(navController, drawerLayout)
}
```

##### 支援 Navigate Up
讓 NavigationUI 選擇顯示 drawer navigation 或 bottom navigation，基本上取決於 window 的高度。高度不足時，bottom navigation 會令 content 顯示得更少，NavigationUI 便會隱藏 bottom navigation 並顯示 drawer icon。
```kotlin
override fun onSupportNavigateUp(): Boolean {
    return NavigationUI.navigateUp(drawerLayout,
            findNavController( R.id.my_nav_host_fragment))
}
```

### 重頭戲 deep linking
做過 deep linking 的人都知道那種痛苦。透過 NAC 的幫助，我們可以直接指名 destination，NAV 就會帶著 data 經過 Navigation Graph 上的路線去到該頁面。

#### 從 notification / widget 等
```kotlin
val args = Bundle()
args.putString("myarg", "From Widget");
val pendingIntent = NavDeepLinkBuilder(context)
        .setGraph(R.navigation.mobile_navigation)
        .setDestination(R.id.deeplink_dest)
        .setArguments(args)
        .createPendingIntent()
```

#### 從 code logic
```kotlin
val args = Bundle()
args.putString("myarg", "From Splash");
val taskStackBuilder = navController.createDeepLink()
        .setGraph(R.navigation.mobile_navigation)
        .setDestination(R.id.deeplink_dest)
        .setArguments(args)
        .createTaskStackBuilder()
```

### 透過 Applinks 直接開始指定 destination
在 Navigation Graph 中加入 ```<deepLink>``` tag 並設定 ```app:uri``` attr 來 listen 指定的 pattern。

mobile_navigation.xml
```xml
<fragment
    android:id="@+id/deeplink_dest"
    android:name="com.example.android.codelabs.navigation.DeepLinkFragment"
    android:label="@string/deeplink"
    tools:layout="@layout/deeplink_fragment">

    <argument
        android:name="myarg"
        android:defaultValue="Android!"/>

    <deepLink app:uri="www.example.com/{myarg}" />
</fragment>
```

然後在 Manifest 指定用該 Navigation Graph 來處理 deep link。
```xml
<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>

    <nav-graph android:value="@navigation/mobile_navigation" />
</activity>
```