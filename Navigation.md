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
現階段完全不理解這是指什麼
<br><br>
* **Up and Back are identical within your app's task**<br>
現階段完全不理解這是指什麼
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

#### 選取 arrow 即導線時可設定的項目<br>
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

