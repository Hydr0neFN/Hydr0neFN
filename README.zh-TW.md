[English](README.md) · **繁體中文**

# Yu-I Juan

我做些小電子作品、自己架伺服器，也花很多時間搞懂那些「看起來正常、其實有問題」的東西。
目前在荷蘭 Groningen 的 [Hanze](https://www.hanze.nl/) 念電機。這裡大多數專案都是從家裡的小事開始的：
盆栽沒人澆水、通風機的無線訊號鎖住了、筆電裡有顆晶片一直閒著。

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/smart-pet-door"><img src="img/pet-door.jpg" alt="一隻狗從打開的雙扇寵物門往外看"></a><br><b>寵物門</b>：有氣密、馬達開關，展示時真的請了狗來走</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/ReactionTimeDuel"><img src="img/reaction-duel.jpg" alt="鋁製手提箱，裡面有五個 LED 燈環、螢幕和四支有線握把"></a><br><b>反應速度對戰</b>：整台裝在手提箱裡，四人同玩，入選 Hanze Open Day 展出</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/basil-growbox"><img src="img/basil.jpg" alt="四盞環形燈照著水桶裡的羅勒，左邊是控制板"></a><br><b>羅勒</b>：什麼時候澆水由它自己決定</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/LightController"><img src="img/led-controller.jpg" alt="橘色的 LED 控制板，上面有 ESP32-C3 模組和螺絲端子"></a><br><b>LED 控制器</b>：和別人合作畫的 PCB。我加的 USB-C 輸入燒過好幾顆晶片，原因寫在 README</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/ili9341-dead-quarter"><img src="img/dead-quarter.jpg" alt="螢幕右邊四分之一殘留舊色塊，自我測試的文字卻顯示 OK"></a><br><b>螢幕</b>：四分之一壞掉，自我測試卻全過</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/PCDeskCYD"><img src="img/desk-panel.jpg" alt="拿在手上的觸控面板，按鈕可以控制書房的燈和冷氣"></a><br><b>桌上面板</b>：開關電燈和冷氣</td>
</tr>
</table>

## 先看故事

- **桌子一撞就當機的 Pi。** log 是空的，因為 log 就存在斷線的那顆硬碟上。我猜錯兩次才修好，現在 22 秒就能自己恢復。→ [rpi4-usb-ssd-resilience](https://github.com/Hydr0neFN/rpi4-usb-ssd-resilience)
- **一直當機、ping 卻都有回的板子。** 回 ping 的是更底層的網路堆疊，輪不到我的程式，所以 ping 得到也不能證明什麼。觸發條件找到了，背後的機制還沒查清楚。→ [basil-growbox](https://github.com/Hydr0neFN/basil-growbox)
- **壞了四分之一還說 PASS 的螢幕。** 測試只會讀回自己剛畫的地方。→ [ili9341-dead-quarter](https://github.com/Hydr0neFN/ili9341-dead-quarter)
- **固定 IP 真的能降 ping 嗎？** 我在同一條線路上同時量兩種帳號。中位數一樣，差在突然飆高的次數。→ [hinet-dual-path-probe](https://github.com/Hydr0neFN/hinet-dual-path-probe)

## 在自己的硬體上跑 AI

![llama.cpp 在一張 RX 9070 XT 上的速度，從官方版到我的版本：單一請求從每秒 130 tokens 提高到 205](https://raw.githubusercontent.com/Hydr0neFN/rx9070xt-llm-speed/main/docs/img/speed-ladder.png)

- [rx9070xt-llm-speed](https://github.com/Hydr0neFN/rx9070xt-llm-speed)：一張電競顯示卡跑 35B 模型能跑多快。單一請求從 130 提高到 205 tok/s；四個請求同時跑就沒有變快，README 也照實寫。
- [xdnakit](https://github.com/Hydr0neFN/xdnakit)：讓 Ryzen 筆電裡閒著的 NPU 有事做。Whisper-large encoder 每處理 30 秒音訊，CPU 時間從大約 13 秒降到 0.17 秒。
- [vk-amd-kit](https://github.com/Hydr0neFN/vk-amd-kit)：給新一代 Radeon 用的四個 llama.cpp Vulkan patch。加起來快 2 %，不多，但交錯測了六輪，每輪都比較快。
- [colab-llmpoc-public](https://github.com/Hydr0neFN/colab-llmpoc-public)：同一個模型在租來的 Colab GPU 上跑的測試腳本。

## 桌上和牆上的東西

| | |
|---|---|
| [room-presence](https://github.com/Hydr0neFN/room-presence) | 我現在在房間的哪一區？用 WiFi 訊號變化加上手機藍牙，在 Home Assistant 裡判斷 |
| [NLDeskCYD](https://github.com/Hydr0neFN/NLDeskCYD) | 上面那塊桌上面板的荷蘭版：ESP32 觸控螢幕、LVGL、Home Assistant |
| [lightbar2mqtt](https://github.com/Hydr0neFN/lightbar2mqtt) | 把小米螢幕掛燈接進 Home Assistant。這是 fork，我加了空氣感測器，也修了穩定性問題 |
| [powermon](https://github.com/Hydr0neFN/powermon) | 數電表閃了幾下，換算成瓦數 |
| [CO2](https://github.com/Hydr0neFN/CO2) · [Kitchen](https://github.com/Hydr0neFN/Kitchen) | 會量 CO₂ 濃度的檯燈，和裝了人體雷達的廚房燈 |
| [Duco](https://github.com/Hydr0neFN/Duco) | 想用 868 MHz 跟通風機溝通。訊號錄到了，卡在哪裡也寫在筆記裡 |
| [CAMtest](https://github.com/Hydr0neFN/CAMtest) · [wholeTest](https://github.com/Hydr0neFN/wholeTest) | 用兩顆鏡頭瞄準聚光燈（太不穩定，先擱著），以及反應遊戲組裝前的硬體測試 |

## 小工具

| | |
|---|---|
| [mousecal](https://github.com/Hydr0neFN/mousecal) | 滑鼠感測器有沒有裝歪？打開瀏覽器就能量出歪幾度 |
| [JonsPanel](https://github.com/Hydr0neFN/JonsPanel) · [id4-tray](https://github.com/Hydr0neFN/id4-tray) | 兩個輕量的 Windows 程式：一個取代 JONSBO 機殼螢幕的原廠軟體，一個是 Audient iD4 的系統匣工具 |
| [mpv-adaptive-enhance](https://github.com/Hydr0neFN/mpv-adaptive-enhance) | mpv 設定：每部影片都挑顯示卡跑得動的最好畫質 |
| [tourplan](https://github.com/Hydr0neFN/tourplan) · [tripcompanion-app](https://github.com/Hydr0neFN/tripcompanion-app) | 揪團出遊：先挑大家都有空的日子，當天再用手機看行程 |
| [denba-app](https://github.com/Hydr0neFN/denba-app) | 給小公司在 iPad 上管庫存、銷售和試用 |
| [yt-subtitle-translator](https://github.com/Hydr0neFN/yt-subtitle-translator) | 在 YouTube 上多一行即時翻譯字幕 |

## 讓語言模型互相檢查

- [claude-bridges](https://github.com/Hydr0neFN/claude-bridges)：讓寫程式的 agent 去問其他模型的意見。[claude-memory-web](https://github.com/Hydr0neFN/claude-memory-web) 是它們共用筆記的瀏覽器介面。
- [solver-verified-bench](https://github.com/Hydr0neFN/solver-verified-bench)：標準答案由 solver 算出來的測驗，不讓模型自己改自己的考卷。
- [trader](https://github.com/Hydr0neFN/trader) 和 [DOWTrade](https://github.com/Hydr0neFN/DOWTrade)：兩個模擬交易機器人，都停了。前者 125 個交易日賺 7.06 %，同期 S&P 500 基金 SPY 漲 12.68 %。檢討報告比機器人本身有用。

---

台灣人，在德國待過一年，現在住荷蘭。用中文或英文找我都可以，德文只會一點。
