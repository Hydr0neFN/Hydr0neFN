**English** · [繁體中文](README.zh-TW.md)

# Hi, I'm Yu-I

I'm from Taiwan and study electrical engineering at [Hanze](https://www.hanze.nl/) in Groningen, the Netherlands.
I design circuit boards, write the firmware for them, and run the home automation for two homes, one in Taiwan and one here.
When something breaks, I find out why and write it down.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/smart-pet-door"><img src="img/pet-door.jpg" alt="A dog looks through the opened double-leaf pet door"></a><br><b>A pet door that shuts properly.</b> It opens by motor when its radar sees a pet coming, and keeps the heat in the rest of the day. My first-year group project: I led the team, and a real dog tested it live.</td>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/ReactionTimeDuel"><img src="img/reaction-duel.jpg" alt="Aluminium suitcase with five LED rings, a round-start screen and four wired hand sticks"></a><br><b>A reaction game in a suitcase.</b> Up to four players. When the lights turn yellow, the fastest hand wins. Picked for the Hanze Open Day.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/basil-growbox"><img src="img/basil.jpg" alt="Basil in a bucket under four ring lights, with the controller board on the left"></a><br><b>Basil that gets watered when it is dry.</b> A sensor checks the soil, and a small pump floods the tray from below. The lights switch on and off by themselves, to control its growth and balance photosynthesis with respiration (its breathing).</td>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/LightController"><img src="img/led-controller.jpg" alt="Orange LED controller board with an ESP32-C3 module and screw terminals"></a><br><b>A circuit board for LED strips.</b> Andrei drew the first version, I extended it. The chips that negotiate USB-C power kept burning out. I first suspected the firmware. Andrei then traced it to the real cause: the 1 kΩ resistor feeding them took about 0.28 W at 20 V, more than it could handle.</td>
</tr>
</table>

**Right now:** a small two-wheeled robot that balances itself, [analogue-pid-segway](https://github.com/ihoneypot/analogue-pid-segway). It is this period's project at Hanze, and I am building it with Andrei again.

**Try one in your browser:** [Is your mouse sensor crooked?](https://mousecal.hydr0negnetwork.de) · [Will your TV fall over in an earthquake?](https://hydr0nefn.github.io/tv-tip-sim/) (in Chinese: press the red button)

## Three faults, and how I tracked them down

### The broken screen that passed its test

<img src="img/dead-quarter.jpg" width="400" alt="Small screen with stale green and blue on the right quarter, while its test text says OK">

The right quarter of this screen is stuck on an old picture. The test text on it still says OK.
The chip inside was not the one the seller advertised, so the driver picked for that label did not match it.
The test used that same driver, so it could not see the problem. With a different driver the whole screen worked.
The lesson: a test that relies on the part it is testing will share its mistakes. I now verify a display by what the panel actually shows, not by what the program reports.

[See the fault and the fix →](https://github.com/Hydr0neFN/ili9341-dead-quarter)

### The disk that kept disappearing

A tiny computer on my desk, a Raspberry Pi, crashed whenever the desk got bumped. Its external disk was losing contact, and the logs that could explain it were on that same disk. So I first moved the system to a memory card: now a dropout could not crash it or take the evidence away.
Next question: was the disk losing power, or only its data connection? A disk counts its own power cuts. Over ten dropouts that count did not move, so it was the data connection. I changed the USB port and fixed everything in place, and the constant dropouts stopped.
Weeks later, one three-second dropout kept the disk offline for five hours. I traced that to a name: the disk had come back under a new one, while my automatic repair still looked for the old one. It now finds the disk by its ID and waits longer between tries.

[Follow the diagnosis →](https://github.com/Hydr0neFN/rpi4-usb-ssd-resilience)

### The plant controller that said it was fine

The chip that waters my basil kept restarting, but it answered every ping, a basic "are you there?" over the network.
That answer comes from a layer below my program. It said nothing about whether my program was running.
With one program connected, the chip ran for 23 hours without a crash. Then I connected a second one and got three crashes in three minutes.
Now only one program may connect. Why the second one crashes it, I still don't know.

[Follow the hunt →](https://github.com/Hydr0neFN/basil-growbox)

## How I like to work

- **Measure before deciding.** Does a fixed internet address make online games faster? I ran both kinds side by side for almost a month, 106,748 samples. The typical game delay was 33 ms on both. But to Cloudflare, the slowest 1 % took over 4 ms on the fixed one and [over 193 ms on the other](https://github.com/Hydr0neFN/hinet-dual-path-probe/blob/main/README.en.md).
- **Watch people use it.** [tourplan](https://github.com/Hydr0neFN/tourplan) helps a family pick a day for a trip. I simplified its calendar after seeing older testers get lost in it.
- **Publish the failures.** My [trading bot](https://github.com/Hydr0neFN/trader) made 7.06 % with pretend money. Simply holding the US market made 12.68 %. The bot is retired, and the write-up is public.
- **Get a second opinion.** I build with AI coding agents, so I made [a tool](https://github.com/Hydr0neFN/claude-bridges) that lets them ask other AI models to check the work.
- **Get more out of what I have.** On [one gaming graphics card](https://github.com/Hydr0neFN/rx9070xt-llm-speed), an AI model now writes code at 205 tokens per second, up from 130. Four requests at once gained nothing. On [a laptop's idle AI chip](https://github.com/Hydr0neFN/xdnakit), the main step of speech recognition needs 0.17 seconds of processor time for 30 seconds of audio, down from about 13.

## Everything else

<details>
<summary><b>Home and electronics</b></summary>

- [PCDeskCYD](https://github.com/Hydr0neFN/PCDeskCYD) · [NLDeskCYD](https://github.com/Hydr0neFN/NLDeskCYD): touch panels for the lights and air conditioning in Taiwan, and for my desk in the Netherlands
- [room-presence](https://github.com/Hydr0neFN/room-presence): works out which part of the room I am in, from WiFi and phone Bluetooth signals
- [lightbar2mqtt](https://github.com/Hydr0neFN/lightbar2mqtt): connects a Xiaomi monitor light bar to Home Assistant. Based on ebinf's project; I added air sensors and reliability fixes
- [powermon](https://github.com/Hydr0neFN/powermon): counts the blinks of an electricity meter and turns them into watts
- [CO2](https://github.com/Hydr0neFN/CO2) · [Kitchen](https://github.com/Hydr0neFN/Kitchen): a desk lamp that knows the CO₂ level, and a kitchen light that notices people
- [kicad-intent-mcp](https://github.com/Hydr0neFN/kicad-intent-mcp): lets an AI draw circuit diagrams people can read, and lay out the board. Based on copper-kicad-mcp
- [Duco](https://github.com/Hydr0neFN/Duco): an attempt to control a ventilation unit by radio. It never connected, and then I found out that the unit's own panel can already hold a fan level
- [dst210-companion](https://github.com/Hydr0neFN/dst210-companion-public): the screen of my handheld multimeter and scope broke on a flight, so a cheap touch screen now does its job
- [CAMtest](https://github.com/Hydr0neFN/CAMtest) · [wholeTest](https://github.com/Hydr0neFN/wholeTest): a two-camera experiment I shelved, and the hardware tests for the reaction game

</details>

<details>
<summary><b>Apps and small tools</b></summary>

- [mousecal](https://github.com/Hydr0neFN/mousecal): measures how crooked your mouse sensor is, and helps you correct it
- [tv-tip-sim](https://github.com/Hydr0neFN/tv-tip-sim): shakes six ways of setting up a TV, to see which ones fall
- [tripcompanion-app](https://github.com/Hydr0neFN/tripcompanion-app): follow the day of a group trip on your phone
- [denba-app](https://github.com/Hydr0neFN/denba-app): stock, sales and trials on an iPad, for a small business
- [yt-subtitle-translator](https://github.com/Hydr0neFN/yt-subtitle-translator): a second subtitle line on YouTube, translated live
- [webvr-stream](https://github.com/Hydr0neFN/webvr-stream-public): plays PC VR games on an iPhone in a cardboard viewer, with nothing to install on the phone
- [mpv-adaptive-enhance](https://github.com/Hydr0neFN/mpv-adaptive-enhance): a video player setup that picks the best picture your graphics card can keep up with
- [JonsPanel](https://github.com/Hydr0neFN/JonsPanel) · [id4-tray](https://github.com/Hydr0neFN/id4-tray): lightweight Windows apps for the JONSBO case screen and the Audient iD4 audio interface

</details>

<details>
<summary><b>AI experiments</b></summary>

- [vk-amd-kit](https://github.com/Hydr0neFN/vk-amd-kit): four patches that make llama.cpp 2 % faster on a Radeon RX 9070 XT. Small, but faster in all six test rounds
- [colab-llmpoc-public](https://github.com/Hydr0neFN/colab-llmpoc-public): speed tests of a language model on a rented Colab graphics card
- [solver-verified-bench](https://github.com/Hydr0neFN/solver-verified-bench): a test for AI models that is scored by code, so no model grades itself
- [claude-memory-web](https://github.com/Hydr0neFN/claude-memory-web): a browser view of the notes my AI agents share
- [claude-flightdeck](https://github.com/Hydr0neFN/claude-flightdeck): my version of scasella's live dashboard for AI coding agents
- [agent-mesh](https://github.com/Hydr0neFN/agent-mesh-public): lets AI coding agents on different computers message each other, and sends their questions to my phone
- [fmap](https://github.com/Hydr0neFN/fmap): shows an AI agent the outline of a file first, so it reads only the part it needs
- [deckkit](https://github.com/Hydr0neFN/deckkit-public): lets an AI edit PowerPoint slides with fixed commands, and checks the layout by rule
- [DOWTrade](https://github.com/Hydr0neFN/DOWTrade): a second trading bot, also stopped

</details>

---

Questions, or an idea why the basil chip crashes? [Open an issue](https://github.com/Hydr0neFN/Hydr0neFN/issues) in Chinese or English.
