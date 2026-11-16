---
title: Android上真正的Firefox分支有哪些？
date: 2026-11-16 12:42:07
tags: Firefox Browser
cover: https://imgur.com/gallery/moving-from-chrome-to-firefox-J2G1Xrw
---
Android 上 Firefox 各分支的差異：反 Google 使用者有哪些選擇？

![Firefox](https://imgur.com/UDPPxzX)
Android 主流瀏覽器有九成基於 Chromium／Chrome 開發，真正使用 Firefox／Gecko 體系的市佔率只有個位數。本文整理幾個主要、仍有跟著 Firefox 上游更新的 Android Firefox 分支，包括 Firefox、Firefox Focus、Fennec F-Droid 與 IronFox，並討論想盡量避開 Google 生態的人可以怎麼選。

先說明範圍：iOS 上的 Firefox 並非真正的 Gecko，而是 Safari 套殼；Reynard Browser 的做法也尚未被採用，因此本文不討論 iOS。Android 上 Firefox 的分支還有很多，例如 IceRaven、WaterFox、WebLibre 等；本文只聚焦在上述四個較主要、且有持續跟隨上游的專案。

四個分支的定位

Firefox 是 Mozilla 自己維護的官方版本，開源，主要透過 Google Play 分發。它可以登入 Mozilla 帳號同步、安裝擴充套件來擋廣告，並提供本機離線 AI 翻譯功能。不過官方版包含 Google 服務元件，預設會啟用使用行為統計，並依賴 Google 的推送服務（GCM／FCM）傳送通知。Android 版 Firefox 的代號是 Fenix。它過去曾在 GitHub 發布 Release，後來遷移到 Mozilla 自家 Git；官方 APK 的下載網址埋得相當隱晦，常要進到 Mozilla 的归档／FTP 目錄才看得到。Mozilla 另外有開發「TryFox」，可從內部 CI Build 下載 APK。

Firefox Focus 是 Mozilla 官方維護的精簡版瀏覽器。它預設會攔截廣告與追蹤器，但效果不如 uBlock Origin。除此之外功能相當有限：不能登入 Mozilla 帳號同步，也不能安裝擴充套件。適合臨時、輕量或不想累積瀏覽資料的使用情境。

Fennec F-Droid 是能通過 F-Droid 上架標準的版本，非 Mozilla 官方維護。它依照 Firefox 上游原始碼建置，但移除 Google 元件；由於 Firefox 商標有授權限制，因此將名稱替換為 Fennec。它仍然可以登入 Mozilla 帳號同步，也可以安裝擴充套件。因為沒有 Google 推送服務，通知可能不及時，需改用 UnifiedPush。整體而言，它沒有額外的特殊強化功能，可視為「去 Google 化、仍保持 Firefox 原有功能」的版本。

IronFox 是重視隱私保護的版本。先前的 Mull 已停止維護，IronFox 繼承其理念，定位有點像 Android 上的 LibreWolf。它非 Mozilla 官方維護，依照 Firefox 上游原始碼建置並移除 Google 元件；通知同樣可能不及時，需改用 UnifiedPush。它仍可登入 Mozilla 帳號同步與安裝擴充套件。若要透過 F-Droid 安裝，需先加入 IronFox 的套件庫。IronFox 預設停用所有 Firefox 資料收集模式，並把隱私保護開到最強：禁止第三方 Cookie、內建 uBlock Origin、強制使用亮色主題與英語以降低網站建立指紋追蹤的機會、禁止網站偵測位置、禁止網站偵測手機安裝了哪些 App。它提供 about:config 頁面，可關閉 JIT 和 WebAssembly 來增強安全性；預設也會在關閉瀏覽器後自動清除資料。不過，這麼強的隱私保護會導致不少網站無法正常使用。若需要更極致的隱私保護，可以考慮同樣基於 Firefox 體系的 Tor Browser，但限制也會更多。

反 Google 使用者可以怎麼選？

如果重點是「移除 Google 元件、但仍保留 Firefox 的同步與擴充套件能力」，Fennec F-Droid 和 IronFox 是比較直接的選擇。兩者都不含 Google 元件，也都需要以 UnifiedPush 替代 Google 推送；差別在於 Fennec 比較接近原版 Firefox 的功能體驗，IronFox 則預設把隱私與反指紋保護開到很強，代價是網站相容性較差。

如果只是想要一個輕量、預設攔截追蹤器、不累積太多資料的瀏覽器，Firefox Focus 可以用，但它不能同步、不能裝擴充套件，功能太陽春，較適合作為臨時瀏覽用途，而非主力。

如果願意接受更極端的隱私取捨，Tor Browser 是比 IronFox 更進一步的選擇。至於官方 Firefox，雖然功能完整、同步與擴充套件都方便，但它包含 Google 服務元件、預設統計與 Google 推送，對「反 Google」取向的人來說並不是最乾淨的選擇。

我自己的選擇

我會用 Android 版 Firefox 嗎？基於效能考量，中階手機跑起來會卡頓，我只把 Firefox 系列當作備用瀏覽器，主要用來接收從 Linux PC 傳送過來的分頁。主力是 Titanium Browser：它基於 GrapheneOS Vanadium 開發，是可安裝 Chromium 擴充套件的輕量瀏覽器。只有一些不適合在主力瀏覽器看的內容，才會打開 Firefox 或 Fennec。

整體來說，Android 上真正的 Gecko 選擇不多，但若目標是避開 Google 元件，Fennec F-Droid 與 IronFox 仍提供了相對可行的路線；只是兩者都要面對推送通知不如 Google 服務即時、部分網站相容性受隱私設定影響等取捨。事實性描述仍建議依各專案最新版本再核對。