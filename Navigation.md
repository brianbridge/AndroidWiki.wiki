# Navigation Architecture Component
## Let's Jump Into It!
Navigation Architecture Component (下稱 NAC) 是 Android Jetpack 其中一員，主要是為了簡化傳統的切換頁面的 Coding。以往我們會將 User 看到的頁面稱為 Screen，Page 或者其他更奇特的稱呼。但在 NAC 中，我們統一稱為 Destination。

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
不過其實 Android Developers 已經有一個非常好的教學，為何不用呢？(除非你不識看英文)