**English** · [繁體中文](README.zh-TW.md)

# Yu-I Juan

I build small electronics, run my own servers, and spend a lot of time finding out why something that "works" doesn't.
I study electrical engineering at [Hanze](https://www.hanze.nl/) in Groningen. Most of what is here started as an itch at home:
a plant that needed water, a fan with a locked radio, a laptop chip that sat idle.

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/smart-pet-door"><img src="img/pet-door.jpg" alt="A dog looks through the opened double-leaf pet door"></a><br><b>Pet door</b> that seals, opens by motor, and was demonstrated with a real dog</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/ReactionTimeDuel"><img src="img/reaction-duel.jpg" alt="Aluminium suitcase with five LED rings, a round-start screen and four wired hand sticks"></a><br><b>Reaction game</b> in a suitcase, four players, picked for the Hanze Open Day</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/basil-growbox"><img src="img/basil.jpg" alt="Basil in a bucket under four ring lights, with the controller board on the left"></a><br><b>Basil</b> that decides when it gets watered</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/LightController"><img src="img/led-controller.jpg" alt="Orange LED controller board with an ESP32-C3 module and screw terminals"></a><br><b>LED controller</b>, a shared PCB design. I added the USB-C input that burned chips; the README explains why</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/ili9341-dead-quarter"><img src="img/dead-quarter.jpg" alt="Display whose right quarter shows stale colour bars while the self-test text says OK"></a><br><b>Display</b> with a dead quarter that passes every self-test</td>
<td width="33%" valign="top"><a href="https://github.com/Hydr0neFN/PCDeskCYD"><img src="img/desk-panel.jpg" alt="Hand-held touch panel with buttons for the study lights and air conditioning"></a><br><b>Desk panel</b> for the lights and air conditioning</td>
</tr>
</table>

## Good stories first

- **The Pi that crashed when I bumped the desk.** The logs were empty because they lived on the disk that dropped out. It now recovers by itself in 22 seconds, after I was wrong about it twice. → [rpi4-usb-ssd-resilience](https://github.com/Hydr0neFN/rpi4-usb-ssd-resilience)
- **The board that answered ping while it kept crashing.** Ping is answered below my code, so it proved nothing. I found the trigger. The mechanism is still open. → [basil-growbox](https://github.com/Hydr0neFN/basil-growbox)
- **The screen that says PASS with a quarter of it dead.** The test only reads back what it just drew. → [ili9341-dead-quarter](https://github.com/Hydr0neFN/ili9341-dead-quarter)
- **Does a static IP lower your ping?** I measured both account types on one line at the same time. The median is the same. The spikes are not. → [hinet-dual-path-probe](https://github.com/Hydr0neFN/hinet-dual-path-probe) (in Chinese, with an English version)

## Local AI on hardware I own

![Speed of llama.cpp on one RX 9070 XT, from the stock release to my build: 130 to 205 tokens per second for one request](https://raw.githubusercontent.com/Hydr0neFN/rx9070xt-llm-speed/main/docs/img/speed-ladder.png)

- [rx9070xt-llm-speed](https://github.com/Hydr0neFN/rx9070xt-llm-speed): how far one gaming GPU goes with a 35B model. 130 → 205 tok/s for a single request; four at once gain nothing, and the README shows that too.
- [xdnakit](https://github.com/Hydr0neFN/xdnakit): puts the idle NPU in a Ryzen laptop to work. The Whisper-large encoder drops from about 13 to 0.17 CPU-seconds per 30 s of audio.
- [vk-amd-kit](https://github.com/Hydr0neFN/vk-amd-kit): four Vulkan patches for llama.cpp on recent Radeon cards. Together +2 %. Small, but every one of the six test rounds was faster.
- [colab-llmpoc-public](https://github.com/Hydr0neFN/colab-llmpoc-public): the benchmark scripts for the same model on a rented Colab GPU.

## Things on my desk and walls

| | |
|---|---|
| [room-presence](https://github.com/Hydr0neFN/room-presence) | Which part of the room am I in? WiFi signal changes and phone Bluetooth, fused in Home Assistant |
| [NLDeskCYD](https://github.com/Hydr0neFN/NLDeskCYD) | The Dutch sibling of the desk panel above: ESP32 touchscreen, LVGL, Home Assistant |
| [lightbar2mqtt](https://github.com/Hydr0neFN/lightbar2mqtt) | Puts a Xiaomi monitor light bar in Home Assistant. A fork, with air sensors and reliability fixes added |
| [powermon](https://github.com/Hydr0neFN/powermon) | Counts the blinks of an electricity meter and turns them into watts |
| [CO2](https://github.com/Hydr0neFN/CO2) · [Kitchen](https://github.com/Hydr0neFN/Kitchen) | A desk lamp that knows the CO₂ level, and a kitchen light with a presence radar |
| [Duco](https://github.com/Hydr0neFN/Duco) | Trying to talk to a ventilation unit over 868 MHz. I got as far as recording the traffic; the notes say where it stopped |
| [CAMtest](https://github.com/Hydr0neFN/CAMtest) · [wholeTest](https://github.com/Hydr0neFN/wholeTest) | Two cameras that should aim a spotlight (too fragile, shelved), and the bench tests for the reaction game |

## Small tools

| | |
|---|---|
| [mousecal](https://github.com/Hydr0neFN/mousecal) | Is your mouse sensor mounted crooked? This measures the angle in the browser |
| [JonsPanel](https://github.com/Hydr0neFN/JonsPanel) · [id4-tray](https://github.com/Hydr0neFN/id4-tray) | Lightweight Windows replacements: one for the JONSBO case-screen app, one tray app for the Audient iD4 |
| [mpv-adaptive-enhance](https://github.com/Hydr0neFN/mpv-adaptive-enhance) | mpv setup that picks the best picture your GPU can keep up with, per video |
| [tourplan](https://github.com/Hydr0neFN/tourplan) · [tripcompanion-app](https://github.com/Hydr0neFN/tripcompanion-app) | Group trips: pick a date that suits everybody, then follow the day on your phone |
| [denba-app](https://github.com/Hydr0neFN/denba-app) | Stock, sales and trials on an iPad, for a small business |
| [yt-subtitle-translator](https://github.com/Hydr0neFN/yt-subtitle-translator) | Second subtitle line on YouTube, translated live |

## Letting language models check each other

- [claude-bridges](https://github.com/Hydr0neFN/claude-bridges): lets one coding agent ask other models for a second opinion. [claude-memory-web](https://github.com/Hydr0neFN/claude-memory-web) is the browser side of the notes they share.
- [solver-verified-bench](https://github.com/Hydr0neFN/solver-verified-bench): a benchmark whose answer keys come from solvers, so no model grades itself.
- [trader](https://github.com/Hydr0neFN/trader) and [DOWTrade](https://github.com/Hydr0neFN/DOWTrade): two paper-trading bots, both stopped. The first made +7.06 % in 125 trading days while the S&P 500 fund SPY made +12.68 %. The write-ups are more useful than the bots were.

---

From Taiwan, by way of a year in Germany, now in the Netherlands. Write to me in Chinese or English; my German is basic.
