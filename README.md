<div align="center">

# Arduboy

**My own from-scratch build of the Arduboy handheld game console, on a single piece of perfboard.**

<p><img src="https://img.shields.io/badge/Complete%20-%20working%20and%20playable-1a7f37" alt="Complete - working and playable" height="20"></p>

<p><img src="https://img.shields.io/badge/Arduino-0969da" alt="Arduino" height="20"> <img src="https://img.shields.io/badge/ATmega32U4-0969da" alt="ATmega32U4" height="20"> <img src="https://img.shields.io/badge/Perfboard-0969da" alt="Perfboard" height="20"> <img src="https://img.shields.io/badge/OLED-0969da" alt="OLED" height="20"> <img src="https://img.shields.io/badge/Handheld-0969da" alt="Handheld" height="20"></p>

<img src="photos/05-console-running-a-game.jpg" width="500" alt="The finished console held in the hand and running a game, with the OLED display lit, the six orange arcade buttons and the micro USB port visible">

</div>

---

## At a glance

|  |  |
|---|---|
| **Focus** | Handheld games and display |
| **Started** | September 2023 |
| **Status** | Complete - working and playable |
| **Core hardware** | Pro Micro (ATmega32U4), 1.3 inch SH1106 OLED, conductive silicone arcade buttons |
| **Design tools** | Arduino, perfboard construction, soldering |
| **Scope** | Board layout, point-to-point wiring, assembly and firmware |
| **Upstream project** | The [Arduboy](https://www.arduboy.com) console and its library are the work of Kevin Bates and Arduboy, Inc. - this repo is my own build of it |

## Overview

The Arduboy is a tiny handheld games console built around an OLED display and a set of arcade buttons, designed by [Kevin Bates](https://www.arduboy.com/blog/the-arduboy-history) for Arduboy, Inc. It is an open-source project: the hardware design, the Arduboy2 library and the games that run on it all come from the Arduboy team and the wider community. I did not design it. What this repo documents is my own version of it - a from-scratch build on a single piece of perfboard rather than a bought kit or a made PCB, so that the display connection and the button matrix were laid out and point-to-point wired by hand.

The controller is a Pro Micro, an ATmega32U4 development board in the same DIP footprint as an Arduino Pro Mini, which is the standard way the Arduboy community builds a board with the right USB bootloader. The display is a 1.3&nbsp;inch SH1106 OLED on I2C, and the buttons are conductive-silicone tactile switches in a G77 footprint.

The board is deliberately small. A single piece of perfboard carries the microcontroller, the display connector and the button grid, which makes it a genuine soldering exercise rather than an assembly one. The firmware is built on the upstream Arduboy2 library, so the display driver, the button handling and the menus are the upstream ones - my work is the board underneath them.

### Goals

- Build a working handheld from a single piece of perfboard.
- Fit the display and the button grid into a pocketable footprint.
- Keep the button matrix wiring simple enough to point-to-point reliably.
- Keep the part count low enough that the whole board can be debugged on the bench.
- Get the upstream Arduboy2 library and its games running on the hand-wired board.

### Planning and design

The layout was planned around what the perfboard could physically carry: the display and the button grid take the upper area, and the microcontroller sits underneath.

The button matrix was deliberately kept small - six buttons on a simple grid - so the wiring stays readable and the chance of a bad joint stays low.

The solder side is the part worth photographing, because on a perfboard build that is where the work actually is.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Perfboard instead of a fabricated PCB | It is the fastest way to get a working handheld, and it makes every connection visible and reworkable. |
| Pro Micro instead of a bare ATmega32U4 | The Pro Micro is a pre-bootloaded ATmega32U4 in a DIP footprint, so it drops straight into a breadboard or a perfboard and enumerates over USB with no extra hardware. |
| Six arcade buttons on a simple grid | Enough for a real game, few enough that the matrix can be hand-wired reliably. |
| Point-to-point soldered wire rather than a socket | Sockets on a perfboard build add height and cost; the wire is permanent anyway. |
| Arduboy2 library instead of a hand-written display driver | The upstream library already drives the SH1106, scans the button matrix and draws the menus, so the effort went into the board rather than into re-implementing the console's software. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Pro Micro | ATmega32U4, 5 V, 16 MHz, pre-bootloaded, micro USB | 1 |
| SH1106 OLED module | 1.3 inch, 128x64, I2C | 1 |
| Conductive silicone tact switch | 4-pin G77 footprint, silent tactile | 6 |
| Perfboard | Single piece, cut to size | 1 |
| Jumper wire | Point-to-point interconnect | as needed |

### Software and tools

A from-scratch handheld on perfboard: no PCB to lay out, so the tooling is the firmware and the hand work.

| Tool | Category | What it was used for |
|---|---|---|
| Arduino | Firmware | The game firmware for the Pro Micro's ATmega32U4 - the sketch that sets up the console and runs the games. |
| Arduboy2 library | Arduino library | The upstream display driver, button handling, fonts and menu system the firmware runs on (v5.2.1). |
| Perfboard layout planning | Design | Placing the display, the button grid and the microcontroller on the perfboard so the point-to-point wiring stayed readable and the solder side stayed photographable. |
| Soldering station | Assembly | Point-to-point wiring of the whole board. Sockets were left out deliberately: they add height and cost to a build where the wire is permanent anyway. |
| USB serial monitor | Test and measurement | Reading the board over USB to confirm it enumerated and the display came up. |
| Multimeter | Test and measurement | Continuity and supply checks between the wiring changes. |
| Phone camera and screen recording | Documentation | The build photos in this gallery, and the still of the running game. |

### Build and testing

Both sides of the board are shown: the solder side where the wiring lives, and the finished face with the display and buttons.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-solder-side-wiring.jpg" width="280" alt="Solder side of the perfboard held in the hand, showing the coloured jumper wiring and the soldered joints"><br><sub>Solder side of the board</sub></td>
<td width="33%" align="center"><img src="photos/02-solder-side-on-the-bench.jpg" width="280" alt="The solder side of the board lying on a blue silicone work mat beside a ruler, showing the jumper wiring and the solder joints"><br><sub>Solder side, on the bench</sub></td>
<td width="33%" align="center"><img src="photos/04-finished-console-on-the-bench.jpg" width="280" alt="The finished console lying on a blue silicone work mat next to a ruler for scale"><br><sub>On the bench</sub></td>
</tr>
</table>
</div>

Testing was done over USB with the serial monitor open while the board was plugged in, and with the multimeter on continuity between the wiring changes. The gallery below also includes a still from the video of the console running one of the library's games, which is the end-to-end check that the board, the button matrix and the display all work together.

### Results

**What went well**

- The perfboard approach made the whole build in one evening, with no fab turnaround.
- The Pro Micro dropped straight into the board with its bootloader already on it, which removed the one step that usually holds a first build up.
- Keeping the button count to six kept the matrix wiring simple enough to point-to-point without mistakes.
- The finished unit is genuinely pocketable, which is the whole point of the form factor.
- The solder side stayed legible, so any joint could be checked and reworked.
- The Arduboy2 library ran on the hand-wired board without modification, so the games worked as soon as the wiring was right.

**What went wrong**

- The first button grid layout did not leave room for the display ribbon to reach its header.
- Wire routing on the solder side had to be redone once the button positions moved.
- There is no case, so the board is exposed and the buttons are vulnerable to impact.
- The display module overhangs the top edge of the perfboard, so the unit is not quite as compact as it could be.

**What I would change in the next iteration**

- Add a printed case so the display and buttons are protected.
- Replace the exposed perfboard with a small custom PCB once the layout is settled.
- Add a battery and a charging circuit so the unit is genuinely pocketable.
- Write more games - the display and buttons have plenty of headroom.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/05-console-running-a-game.jpg" width="280" alt="The console running a game from the Arduboy2 library, with the OLED display lit and a thumb on one of the six orange buttons"><br><sub>Running a game</sub></td>
<td width="33%" align="center"><img src="photos/03-finished-console-in-hand.jpg" width="280" alt="The finished console held in the hand, showing the OLED display, the six orange arcade buttons and the micro USB port"><br><sub>Held in the hand</sub></td>
<td width="33%" align="center"><img src="photos/04-finished-console-on-the-bench.jpg" width="280" alt="The finished console lying on a blue silicone work mat next to a ruler for scale"><br><sub>On the bench</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/01-solder-side-wiring.jpg" width="280" alt="Solder side of the perfboard held in the hand, showing the coloured jumper wiring and the soldered joints"><br><sub>Solder side of the board</sub></td>
<td width="33%" align="center"><img src="photos/02-solder-side-on-the-bench.jpg" width="280" alt="The solder side of the board lying on a blue silicone work mat beside a ruler, showing the jumper wiring and the solder joints"><br><sub>Solder side, on the bench</sub></td>
<td width="33%" align="center"></td>
</tr>
</table>
</div>

### Credits and references

- The **Arduboy console** was designed by [Kevin Bates](https://www.arduboy.com/blog/the-arduboy-history) for Arduboy, Inc., and released as open-source hardware. The form factor, the button layout and the display choice in this build come from that design - see [arduboy.com](https://www.arduboy.com) for the project history and the hardware files.
- The **Arduboy2 library** (v5.2.1) provides the display driver, the button handling, the fonts and the menu system this build runs on. It is by Chris J. Martinez, Kevin Bates, Josh Goebel, Scott Allen and Ross O. Shoger - see [github.com/MLXXXp/Arduboy2](https://github.com/MLXXXp/Arduboy2).
- The **game library** for the console is maintained by the Arduboy community - see [github.com/arduboy/arduboy](https://github.com/arduboy/arduboy).
- [Adafruit](https://www.adafruit.com/product/2993) sells Arduboy kits and collaborates with the project; it is credited here as a retailer and collaborator, not as the original designer.
- The perfboard layout, the point-to-point wiring and the assembly in this repo are my own work. The Pro Micro is a third-party ATmega32U4 development board, and the OLED and button modules are off-the-shelf parts.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
