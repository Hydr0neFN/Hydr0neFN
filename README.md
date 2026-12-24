**English** · [繁體中文](README.zh-TW.md)

# Hi, I'm Yu-I

I'm from Taiwan and study electrical engineering at [Hanze](https://www.hanze.nl/) in Groningen, the Netherlands.
I build things for everyday problems: a door for a pet, water for a plant, a way for a family to pick a day for a trip.
Then I find out where they break, and I write that down too.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/smart-pet-door"><img src="img/pet-door.jpg" alt="A dog looks through the opened double-leaf pet door"></a><br><b>A pet door that shuts properly.</b> It opens by motor when its radar sees a pet coming, and keeps the heat in the rest of the day. A group project, shown with a real dog.</td>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/ReactionTimeDuel"><img src="img/reaction-duel.jpg" alt="Aluminium suitcase with five LED rings, a round-start screen and four wired hand sticks"></a><br><b>A reaction game in a suitcase.</b> Up to four players. When the lights turn yellow, the fastest hand wins. Picked for the Hanze Open Day.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/basil-growbox"><img src="img/basil.jpg" alt="Basil in a bucket under four ring lights, with the controller board on the left"></a><br><b>Basil that gets watered when it is dry.</b> A sensor checks the soil, and a small pump floods the tray from below.</td>
<td width="50%" valign="top"><a href="https://github.com/Hydr0neFN/LightController"><img src="img/led-controller.jpg" alt="Orange LED controller board with an ESP32-C3 module and screw terminals"></a><br><b>A circuit board for LED strips.</b> Andrei drew the original. I added a USB-C power input, and it burned chips. The project page explains why.</td>
</tr>
</table>

**Try one in your browser:** [Is your mouse sensor crooked?](https://mousecal.hydr0negnetwork.de) · [Will your TV fall over in an earthquake?](https://hydr0nefn.github.io/tv-tip-sim/) (in Chinese: press the red button)

## Three bugs that fooled me

### The broken screen that passed its test

<img src="img/dead-quarter.jpg" width="400" alt="Small screen with stale green and blue on the right quarter, while its test text says OK">

The right quarter of this screen is stuck on an old picture. The test text on it still says OK.
The test had the same wrong idea of the screen's size as the code that draws, so the two always agreed.
The screen itself was fine; one wrong setting was to blame. Now I fill the whole screen with one colour and look at it.

[See the fault and the fix →](https://github.com/Hydr0neFN/ili9341-dead-quarter)

### The repair script that kept a disk offline

A tiny computer on my desk, a Raspberry Pi, crashed whenever the desk got bumped. Its external disk had lost contact, and the logs that could explain the crash were on that disk.
So I moved the system to a memory card and wrote a script that reconnects the disk. In a test, that took 22 seconds.
Weeks later the disk dropped out for three seconds, and my script kept it offline for five hours. It was looking for the disk under its old name, and cut the power every minute to try again.
Now it finds the disk by its ID and waits longer between tries.

[Read what I got wrong →](https://github.com/Hydr0neFN/rpi4-usb-ssd-resilience)

### The plant controller that said it was fine

The chip that waters my basil kept restarting, but it answered every ping, a basic "are you there?" over the network.
That answer comes from a layer below my program. It said nothing about whether my program was running.
With one program connected, the chip ran for 23 hours without a crash. Then I connected a second one and got three crashes in three minutes.
Now only one program may connect. Why the second one crashes it, I still don't know.

[Follow the hunt →](https://github.com/Hydr0neFN/basil-growbox)

## How I like to work

- **Measure before deciding.** Does a fixed internet address make online games faster? I ran both kinds of connection side by side for almost a month. The usual delay was the same, but the fixed one was [much steadier](https://github.com/Hydr0neFN/hinet-dual-path-probe/blob/main/README.en.md).
- **Watch people use it.** [tourplan](https://github.com/Hydr0neFN/tourplan) helps a family pick a day for a trip. I simplified its calendar after seeing older testers get lost in it.
- **Publish the failures.** My [trading bot](https://github.com/Hydr0neFN/trader) made 7.06 % with pretend money. Simply holding the US market made 12.68 %. The bot is retired, and the write-up is public.
- **Get a second opinion.** I build with AI coding agents, so I made [a tool](https://github.com/Hydr0neFN/claude-bridges) that lets them ask other AI models to check the work.
- **Get more out of what I have.** I sped up an AI language model on [my gaming graphics card](https://github.com/Hydr0neFN/rx9070xt-llm-speed) from 130 to 205 word pieces per second, and gave [the idle AI chip in a laptop](https://github.com/Hydr0neFN/xdnakit) speech recognition work to do.

## Everything else

<details>
<summary><b>Home and electronics</b></summary>

- [PCDeskCYD](https://github.com/Hydr0neFN/PCDeskCYD) · [NLDeskCYD](https://github.com/Hydr0neFN/NLDeskCYD): small touch panels for my homes in Taiwan and the Netherlands
- [room-presence](https://github.com/Hydr0neFN/room-presence): works out which part of the room I am in, from WiFi and phone Bluetooth signals
- [lightbar2mqtt](https://github.com/Hydr0neFN/lightbar2mqtt): connects a Xiaomi monitor light bar to Home Assistant. Based on ebinf's project; I added air sensors and reliability fixes
- [powermon](https://github.com/Hydr0neFN/powermon): counts the blinks of an electricity meter and turns them into watts
- [CO2](https://github.com/Hydr0neFN/CO2) · [Kitchen](https://github.com/Hydr0neFN/Kitchen): a desk lamp that knows the CO₂ level, and a kitchen light that notices people
- [kicad-intent-mcp](https://github.com/Hydr0neFN/kicad-intent-mcp): lets an AI draw circuit diagrams people can read, and lay out the board. Based on copper-kicad-mcp
- [Duco](https://github.com/Hydr0neFN/Duco): an attempt to control a ventilation unit by radio. It never connected; the notes say where it stopped
- [CAMtest](https://github.com/Hydr0neFN/CAMtest) · [wholeTest](https://github.com/Hydr0neFN/wholeTest): a two-camera experiment I shelved, and the hardware tests for the reaction game

</details>

<details>
<summary><b>Apps and small tools</b></summary>

- [mousecal](https://github.com/Hydr0neFN/mousecal): measures how crooked your mouse sensor is, and helps you correct it
- [tv-tip-sim](https://github.com/Hydr0neFN/tv-tip-sim): shakes six ways of setting up a TV, to see which ones fall
- [tripcompanion-app](https://github.com/Hydr0neFN/tripcompanion-app): follow the day of a group trip on your phone
- [denba-app](https://github.com/Hydr0neFN/denba-app): stock, sales and trials on an iPad, for a small business
- [yt-subtitle-translator](https://github.com/Hydr0neFN/yt-subtitle-translator): a second subtitle line on YouTube, translated live
- [mpv-adaptive-enhance](https://github.com/Hydr0neFN/mpv-adaptive-enhance): a video player setup that picks the best picture your graphics card can keep up with
- [JonsPanel](https://github.com/Hydr0neFN/JonsPanel) · [id4-tray](https://github.com/Hydr0neFN/id4-tray): lightweight Windows apps for the JONSBO case screen and the Audient iD4 audio interface

</details>

<details>
<summary><b>AI experiments</b></summary>

- [vk-amd-kit](https://github.com/Hydr0neFN/vk-amd-kit): four patches that make llama.cpp 2 % faster on recent Radeon cards. Small, but faster in all six test rounds
- [colab-llmpoc-public](https://github.com/Hydr0neFN/colab-llmpoc-public): speed tests of a language model on a rented Colab graphics card
- [solver-verified-bench](https://github.com/Hydr0neFN/solver-verified-bench): a test for AI models whose answers are computed, so no model grades itself
- [claude-memory-web](https://github.com/Hydr0neFN/claude-memory-web): a browser view of the notes my AI agents share
- [DOWTrade](https://github.com/Hydr0neFN/DOWTrade): a second trading bot, also stopped

</details>

---

Questions, or an idea why the basil chip crashes? [Open an issue](https://github.com/Hydr0neFN/Hydr0neFN/issues) in Chinese or English.
