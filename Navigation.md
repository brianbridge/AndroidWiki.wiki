# Navigation Architecture Component
Navigation Architecture Component (下稱 NAC) 是 Android Jetpack 其中一員，主要是為了簡化傳統的切換頁面的 Coding。以往我們會將 User 看到的頁面稱為 Screen, Page 或者其他更奇特的稱呼。但在 NAC 中，我們統一稱為 Destination。

Destination 一般會使用 Fragments，但其實還可以使用以下幾個 Component：
* Activities
* Navigation graphs 或 subgraphs
* [Custom destination types](https://developer.android.com/topic/libraries/architecture/navigation/navigation-add-new)

NAC 有不少強大的功能，下面說重點：
* 簡潔處理 deep linking
* Type safe 傳送 data
* Navigation routes 可以在 Android Studio 3.2+ 圖像化


