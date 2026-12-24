[English](README.md) · **繁體中文**

# 嗨，我是 Yu-I

我是台灣人，在荷蘭 Groningen 的 [Hanze](https://www.hanze.nl/) 念電機。
我會畫電路板、寫韌體，也自己管台灣和荷蘭兩個家的智慧家庭系統。
東西壞了，我就把原因找出來，再寫成紀錄。

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/smart-pet-door"><img src="img/pet-door.jpg" alt="一隻狗從打開的雙扇寵物門往外看"></a><br><b>不漏風的寵物門。</b>雷達看到寵物走近，馬達就開門；其他時候關得緊緊的，暖氣不會跑掉。這是大一的小組專題，我當組長，展示時還真的請狗狗來走給大家看。</td>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/ReactionTimeDuel"><img src="img/reaction-duel.jpg" alt="鋁製手提箱，裡面有五個 LED 燈環、螢幕和四支有線握把"></a><br><b>裝在手提箱裡的反應遊戲。</b>最多四個人玩，燈一變黃，手最快的贏。入選 Hanze Open Day 展出。</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/basil-growbox"><img src="img/basil.jpg" alt="四盞環形燈照著水桶裡的羅勒，左邊是控制板"></a><br><b>土乾了就有水喝的羅勒。</b>感測器量土壤濕度，太乾就啟動小幫浦，從盆底給水。燈也會自動開關，調節羅勒的生長，讓光合作用和呼吸作用維持平衡。</td>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/LightController"><img src="img/led-controller.jpg" alt="橘色的 LED 控制板，上面有 ESP32-C3 模組和螺絲端子"></a><br><b>控制 LED 燈條的電路板。</b>第一版是 Andrei 畫的，我接著擴充。負責協商 USB-C 供電的晶片一直燒掉，我先懷疑韌體，後來 Andrei 查出真正的原因：供電給它的 1 kΩ 電阻在 20 V 時要承受約 0.28 W，超過額定功率。</td>
</tr>
</table>

**現在在做：** 會自己保持平衡的兩輪小車 [analogue-pid-segway](https://github.com/ihoneypot/analogue-pid-segway)，是 Hanze 這一期的專題，又和 Andrei 同一組。

**打開瀏覽器就能玩：**[你的滑鼠感測器有沒有裝歪？](https://mousecal.hydr0negnetwork.de) · [地震來了，你家電視會不會倒？](https://hydr0nefn.github.io/tv-tip-sim/)

## 三次抓問題的過程

### 螢幕有一塊畫面卡住，測試卻顯示 OK

<img src="img/dead-quarter.jpg" width="400" alt="小螢幕右邊四分之一殘留綠色和藍色的舊畫面，測試文字卻顯示 OK">

這塊螢幕右側四分之一的畫面一直停在舊內容，畫面上的測試結果卻照樣寫著 OK。
查下去才知道，裡面的晶片跟賣家標示的不一樣，照標示選的驅動程式當然對不上。
測試用的也是同一個驅動程式，所以看不出問題。換成對的驅動程式後，整個畫面就正常了。
這次學到：測試如果依賴被測的東西本身，那東西一錯，測試也跟著錯。現在驗證螢幕，我一律看面板實際顯示的畫面，程式自己回報 OK 不算數。

[看問題和解法 →](https://github.com/Hydr0neFN/ili9341-dead-quarter)

### 三不五時就消失的硬碟

我桌上有一台 Raspberry Pi（一種很小的單板電腦），桌子一被撞到，它就當機。原因是外接硬碟斷線，偏偏查原因要看的紀錄，也存在那顆硬碟裡。所以我先把系統搬到記憶卡上，這樣硬碟再斷線，電腦不會當，紀錄也還在。
接著要分清楚：是硬碟整個斷電，還是只有資料傳輸中斷？硬碟自己會記錄斷電次數。連續斷線十次，這個數字都沒動，可見問題出在資料傳輸這端。我換了一個 USB 孔，把硬碟和電腦都固定好，之後就沒再頻頻斷線。
幾個星期後，硬碟只斷了三秒，卻整整五個小時沒恢復。我一路查下去，發現硬碟重新接上後換了名稱，自動修復程式找的還是舊名稱。現在程式改用硬碟的 ID 來找，失敗的話，會拉長間隔再重試。

[看完整的診斷過程 →](https://github.com/Hydr0neFN/rpi4-usb-ssd-resilience)

### 一直重開機，卻說自己沒事的澆水晶片

幫羅勒澆水的晶片一直自己重開機，可是每次 ping 它（從網路上問一聲「你在嗎？」），它都有回。
後來才知道，回應 ping 的是晶片內建的網路功能，不是我寫的程式，所以有回也不代表程式沒問題。
只連一個程式的時候，它連續跑了 23 小時都沒當。我再接上第二個，三分鐘就當了三次。
所以現在只准一個程式連線。至於為什麼多一個就會當，我到現在還不知道。

[看完整的追查過程 →](https://github.com/Hydr0neFN/basil-growbox)

## 我做東西的習慣

- **先量再說。** 網路改用固定 IP，打電動會比較順嗎？我讓固定 IP 和一般的浮動 IP 同時連線，量了快一個月，共 106,748 筆。遊戲延遲的中位數都是 33 ms；但連到 Cloudflare 時，固定 IP 有 99 % 的時間不超過 4 ms，[浮動 IP 要放寬到 193 ms](https://github.com/Hydr0neFN/hinet-dual-path-probe)。
- **看別人怎麼用。** [tourplan](https://github.com/Hydr0neFN/tourplan) 幫一家人挑出遊的日子。我看到長輩試用時會迷路，就把月曆改得更簡單。
- **失敗也公開。** 我的[交易機器人](https://github.com/Hydr0neFN/trader)用假錢賺了 7.06 %，同一段時間什麼都不做、只抱著美股大盤，會賺 12.68 %。機器人已經退休，檢討報告還留著。
- **多問幾個意見。** 我會用 AI agent 寫程式，所以做了[一個工具](https://github.com/Hydr0neFN/claude-bridges)，讓它們可以請別的 AI 模型幫忙檢查。
- **手邊的東西先用到極限。** 用[一張電競顯示卡](https://github.com/Hydr0neFN/rx9070xt-llm-speed)跑 AI 模型寫程式，速度從每秒 130 個 token 提升到 205 個，但四個請求同時跑就沒有變快。[筆電裡閒著的 AI 晶片](https://github.com/Hydr0neFN/xdnakit)我也拿來做語音辨識，處理 30 秒的聲音，最吃力的那一步，CPU 原本要忙大約 13 秒，現在只要 0.17 秒。

## 其他專案

<details>
<summary><b>居家和電子</b></summary>

- [PCDeskCYD](https://github.com/Hydr0neFN/PCDeskCYD) · [NLDeskCYD](https://github.com/Hydr0neFN/NLDeskCYD)：觸控面板，一個控制台灣家裡的燈和冷氣，一個放在荷蘭的書桌上
- [room-presence](https://github.com/Hydr0neFN/room-presence)：用 WiFi 和手機藍牙訊號，判斷我在房間的哪一區
- [lightbar2mqtt](https://github.com/Hydr0neFN/lightbar2mqtt)：把小米螢幕掛燈接進 Home Assistant。改自 ebinf 的專案，我加了空氣感測器，也修了穩定性問題
- [powermon](https://github.com/Hydr0neFN/powermon)：數電表閃了幾下，換算成瓦數
- [CO2](https://github.com/Hydr0neFN/CO2) · [Kitchen](https://github.com/Hydr0neFN/Kitchen)：會量 CO₂ 濃度的檯燈，和知道有沒有人在的廚房燈
- [kicad-intent-mcp](https://github.com/Hydr0neFN/kicad-intent-mcp)：讓 AI 畫出人看得懂的電路圖，再接著排電路板。改自 copper-kicad-mcp
- [Duco](https://github.com/Hydr0neFN/Duco)：本來想用無線方式控制通風機，但一直連不上，後來才發現它自己的面板就能固定風量
- [dst210-companion](https://github.com/Hydr0neFN/dst210-companion-public)：我的手持電表兼示波器有次搭飛機時螢幕壞了，現在改用一片便宜的觸控螢幕來顯示和操作
- [CAMtest](https://github.com/Hydr0neFN/CAMtest) · [wholeTest](https://github.com/Hydr0neFN/wholeTest)：先擱著的雙鏡頭實驗，以及反應遊戲的硬體測試

</details>

<details>
<summary><b>App 和小工具</b></summary>

- [mousecal](https://github.com/Hydr0neFN/mousecal)：量出滑鼠感測器歪了幾度，再幫你校正
- [tv-tip-sim](https://github.com/Hydr0neFN/tv-tip-sim)：電視的六種擺法一起搖，看哪幾種會倒
- [tripcompanion-app](https://github.com/Hydr0neFN/tripcompanion-app)：揪團出遊當天，用手機看行程走到哪
- [denba-app](https://github.com/Hydr0neFN/denba-app)：給小公司在 iPad 上管庫存、銷售和試用
- [yt-subtitle-translator](https://github.com/Hydr0neFN/yt-subtitle-translator)：在 YouTube 上多一行即時翻譯字幕
- [webvr-stream](https://github.com/Hydr0neFN/webvr-stream-public)：把電腦上的 VR 遊戲串流到 iPhone，裝進 Cardboard 紙盒眼鏡就能玩，手機不用裝任何東西
- [mpv-adaptive-enhance](https://github.com/Hydr0neFN/mpv-adaptive-enhance)：影片播放器設定，自動挑顯示卡跑得動的最好畫質
- [JonsPanel](https://github.com/Hydr0neFN/JonsPanel) · [id4-tray](https://github.com/Hydr0neFN/id4-tray)：兩個輕量的 Windows 程式，一個管 JONSBO 機殼螢幕，一個管 Audient iD4 錄音介面

</details>

<details>
<summary><b>AI 實驗</b></summary>

- [vk-amd-kit](https://github.com/Hydr0neFN/vk-amd-kit)：四個 patch，讓 llama.cpp 在 Radeon RX 9070 XT 上快 2 %。不多，但測了六輪，每輪都比較快
- [colab-llmpoc-public](https://github.com/Hydr0neFN/colab-llmpoc-public)：在租來的 Colab 顯示卡上測語言模型的速度
- [solver-verified-bench](https://github.com/Hydr0neFN/solver-verified-bench)：考 AI 模型的題庫，用程式對答案計分，不讓模型自己改自己的考卷
- [claude-memory-web](https://github.com/Hydr0neFN/claude-memory-web)：用瀏覽器看我的 AI agent 共用的筆記
- [claude-flightdeck](https://github.com/Hydr0neFN/claude-flightdeck)：scasella 做的 AI agent 即時儀表板，我改成自己要的版本
- [agent-mesh](https://github.com/Hydr0neFN/agent-mesh-public)：讓不同電腦上的 AI agent 互傳訊息，需要我拿主意的事，就推播到手機問我
- [fmap](https://github.com/Hydr0neFN/fmap)：先給 AI agent 看檔案的大綱，需要哪一段再讀哪一段
- [deckkit](https://github.com/Hydr0neFN/deckkit-public)：讓 AI 用固定的指令改 PowerPoint，再照規則檢查排版
- [DOWTrade](https://github.com/Hydr0neFN/DOWTrade)：另一個交易機器人，也停了

</details>

---

有問題想問，或猜得到羅勒的澆水晶片為什麼會當機嗎？歡迎[開一則 issue](https://github.com/Hydr0neFN/Hydr0neFN/issues) 留言，中文、英文都可以。
