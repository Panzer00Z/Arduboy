<div align="center">

# Arduboy

**A pocket-sized handheld game console built from scratch on a perfboard.**

<p>![Complete%20-%20working%20and%20playable](https://img.shields.io/badge/Complete%20-%20working%20and%20playable-1a7f37) &nbsp; ![Little%20Project](https://img.shields.io/badge/Little%20Project-0969da)</p>

<p>![Arduino](https://img.shields.io/badge/Arduino-0969da) ![Perfboard](https://img.shields.io/badge/Perfboard-0969da) ![OLED](https://img.shields.io/badge/OLED-0969da) ![Handheld](https://img.shields.io/badge/Handheld-0969da) ![Game](https://img.shields.io/badge/Game-0969da)</p>

<img src="photos/03-finished-console-in-hand.jpg" width="880" alt="The finished console held in the hand, showing the OLED display, the six orange arcade buttons, the speaker and the micro USB port">

</div>

---

## At a glance

|  |  |
|---|---|
| **Category** | Little Project &middot; Handheld games and display |
| **Started** | Date to be confirmed |
| **Status** | Complete - working and playable |
| **Core hardware** | Perfboard, OLED display, six arcade buttons, micro speaker, ATmega-based module |
| **Design tools** | Perfboard construction, soldering, Arduino |
| **Scope** | Board layout, point-to-point wiring, assembly and firmware |

## Overview

The Arduboy is a tiny handheld games console built around a 0.96&nbsp;inch OLED and a set of arcade buttons. This build is made from scratch on a perfboard rather than bought as a kit or assembled from a pre-made PCB, so the whole board - the display connection, the button matrix and the audio output - was laid out and point-to-point wired by hand.

The board is deliberately small. A single piece of perfboard carries the microcontroller module, the display connector, the buttons and the speaker, which makes it a genuine soldering exercise rather than an assembly one.

### Goals

- Build a working handheld from a single piece of perfboard.
- Fit the display, six buttons and a speaker into a pocketable footprint.
- Keep the button matrix wiring simple enough to point-to-point reliably.
- Get audio out of a pin-limited board.

### Planning and design

The layout was planned around what the perfboard could physically carry: the display and the button grid take the upper area, and the microcontroller module and the audio stage sit underneath.

The button matrix was deliberately kept small - six buttons on a simple grid - so the wiring stays readable and the chance of a bad joint stays low.

The solder side is the part worth photographing, because on a perfboard build that is where the work actually is.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Perfboard instead of a fabricated PCB | It is the fastest way to get a working handheld, and it makes every connection visible and reworkable. |
| Six arcade buttons on a simple grid | Enough for a real game, few enough that the matrix can be hand-wired reliably. |
| Point-to-point soldered wire rather than a socket | Sockets on a perfboard build add height and cost; the wire is permanent anyway. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Perfboard | Single piece, cut to size | 1 |
| OLED display module | 0.96 inch, I2C or SPI | 1 |
| Arduboy-compatible module | ATmega-based main board | 1 |
| Arcade buttons | Six, tactile momentary | 6 |
| Micro speaker | Pocket-sized audio output | 1 |
| Jumper wire | Point-to-point interconnect | as needed |

### Build and testing

Both sides of the board are shown: the solder side where the wiring lives, and the finished face with the display and buttons.

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-solder-side-wiring.jpg" width="93" alt="Solder side of the perfboard held in the hand, showing the jumper wires run to the header row"><br><sub>Solder side of the board</sub></td>
<td width="3100%" align="center"><img src="photos/02-solder-side-on-the-bench.jpg" width="93" alt="The board's solder side lying on a cutting mat beside a ruler, showing the ADC wiring and the pull-up resistor"><br><sub>Solder side, on the bench</sub></td>
<td width="3100%" align="center"><img src="photos/04-finished-console-on-the-bench.jpg" width="93" alt="The same console laid flat on a cutting mat next to a ruler for scale"><br><sub>On the bench</sub></td>
</tr>
</table>
</div>

### Results

**What worked**

- The perfboard approach made the whole build in one evening, with no fab turnaround.
- Keeping the button count to six kept the matrix wiring simple enough to point-to-point without mistakes.
- The finished unit is genuinely pocketable, which is the whole point of the form factor.
- The solder side stayed legible, so any joint could be checked and reworked.

**What did not work**

- The first button grid layout did not leave room for the display ribbon to reach its header.
- Wire routing on the solder side had to be redone once the button positions moved.
- There is no case, so the board is exposed and the buttons are vulnerable to impact.
- Audio is thin - a single small speaker driven straight from the module.

**What I would change in the next iteration**

- Add a printed case so the display and buttons are protected.
- Replace the exposed perfboard with a small custom PCB once the layout is settled.
- Use a larger speaker and add an amplifier stage.
- Write more games - the display and buttons have plenty of headroom.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-solder-side-wiring.jpg" width="93" alt="Solder side of the perfboard held in the hand, showing the jumper wires run to the header row"><br><sub>Solder side of the board</sub></td>
<td width="3100%" align="center"><img src="photos/02-solder-side-on-the-bench.jpg" width="93" alt="The board's solder side lying on a cutting mat beside a ruler, showing the ADC wiring and the pull-up resistor"><br><sub>Solder side, on the bench</sub></td>
<td width="3100%" align="center"><img src="photos/04-finished-console-on-the-bench.jpg" width="93" alt="The same console laid flat on a cutting mat next to a ruler for scale"><br><sub>On the bench</sub></td>
</tr>
</table>
</div>

### Credits and references

- The **Arduboy** hardware design by [Adafruit](https://www.adafruit.com/product/2993) - the reference for the form factor and the button layout.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
