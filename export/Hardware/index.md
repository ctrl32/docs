---
title: "Hardware"
slug: hardware
section: "Hardware"
order: 6
sidebar_position: 6
generator: tools/docs_export.py
---

# Supported hardware

ctrl32 is software. It runs on hardware you buy elsewhere — from a bare
module you solder onto your own board, through a development kit with an
ethernet socket, to a finished board with a touch screen.

The catalogue in the editor holds **95 entries**. You never have to know
that number: you pick your board from a list, and everything that follows
— pin assignments, which buses exist, how much memory there is, what the
runtime is flashed with — comes from that choice.

---

![The board picker: the catalog with the card of each entry](img/board-catalog.webp){: .sb-center}

## The three kinds of entry

| Kind | How many | What it is |
|:---|:---:|:---|
| **Modules** | 66 | a bare ESP32 module: you design the board around it |
| **Development boards** | 13 | a ready board with connectors, for prototyping and small installations |
| **Panels** | 11 | a finished device with a display, ready to mount in a door |
| **Presets** | 5 | a development board plus a known-good configuration, to start from |

A **preset** is worth explaining: it is not different hardware, it is the
same board with the peripherals already filled in. `S3 SSD1963 setup` is
an S3 DevKit with the display wired the way the driver expects. Start
from one when you are learning, then change what you need.

Every chip, module and board, the size it belongs to and what it reaches
(display, Ethernet, WiFi, CAN, RS485) is one page: [Hardware catalog](/docs/hardware/modules/).

**A module is a target too.** Pick a bare module from the catalog and the
project is *your own hardware around that part*: every bus pin is
assigned on the bus pages, and the module's electrical rules check each
one as you type — flash pins, input-only pins, a pin claimed twice. See
[Buses](/docs/buses/).

On a module the *Visualization* tick of the New project wizard decides
the runtime: with a display, or the headless one with the bigger program
limits. A catalog board's type comes from the catalog.

**Your own board with a display.** On a module the display is yours to
declare, on the board tab's **Glass** card:

- the **catalog board that carries the same display controller** — its
  initialisation and touch calibration are reused,
- the **size as mounted**,
- the **display and touch pins** of your board, picked from the module's
  free pins.

Until every required pin is set, the build says which one is missing. A
board imported from a `.hdw32` file (below) is offered in the list too —
that is the way to describe a display controller the catalog does not
know yet.

**A MIPI-DSI panel of your own.** On a chip with a DSI output (the
ESP32-P4) the display field also offers **Own MIPI-DSI panel**. The panel
is then described in the project itself:

| Field | What it is |
|:---|:---|
| **Known panel** | fills every field below from a panel the editor knows: Waveshare 7-DSI-TOUCH-A (ILI9881C, 720x1280), JD9365 10.1", JD9165 7", ILI9881C 10.1", EK79007 7" |
| **Controller** | the name you give the panel |
| **Glass size** | width and height in pixels, as the panel scans |
| **Data lanes** | 1 or 2 |
| **Lane rate** | the bit rate of one lane, 80 to 1500 Mbps |
| **Pixel clock** | in MHz |
| **Horizontal / Vertical** | sync width, back porch, front porch |
| **Backlight** | whether its pin lights the panel high or low |
| **Init sequence** | the commands the controller takes after reset |
| **DSI_RST, TFT_BL, TOUCH_...** | the reset, backlight and touch pins of your board |

The **init sequence** is edited as text, one command a line: hex bytes,
the command first, and `delay 120` at the end of a line to wait that many
milliseconds after it. A line of a panel maker's table —
`{0x11, (uint8_t[]){0x00}, 1, 120},` — is taken as it is, so a sequence
from a datasheet or a vendor's example is pasted whole. The sequence ends
with sleep out (`11`) and display on (`29`); the pixel format command
(`3A`) says `55`, 16-bit colour. The numbers of the bus and the timing
come from the panel's datasheet.

At start the device prints the panel's ID and the number of commands it
sent on its console. A Waveshare DSI display is powered and reset through
its adapter on the touch I2C lines — assign `TOUCH_SDA` and `TOUCH_SCL`
and the device does that by itself.

### Your own board as a file — `.hdw32`

Every board is one file: a `.hdw32` is a small package holding the
board's description over its chip, plus a photo carrying the same name.
The boards of the catalog are installed as such files, and a board you
designed is one more of them. The board picker (*Add device*) has a
button for each step:

- **New board…** — an empty board built on the chip or module selected
  in the list. You give it an id and a name, and its file opens for
  editing.
- **Save a copy…** — the selected catalog board as a board of your own,
  with its pins, buses, display and photo. This is the way to start from
  a board that is close to yours.
- **Edit…** — the file of a board of your own: its chip, the `runtime`
  word (`headless` for a board without a display, `display` for one
  that carries a display), the buses it routes and its pins, one a line.
  **Save** checks the whole file and refuses it with the reason — a pin
  the chip does not have, one pin used twice — before anything is
  written. A catalog board is read only; save a copy and edit that.
- **Export…** — the selected board as a `.hdw32` file you can hand on.
- **Import board…** — a `.hdw32` somebody handed you. It passes the same
  check as a saved edit. The installer registers the extension, so
  double-clicking a `.hdw32` opens the import too.
- **Delete** — removes a board of your own.

Your boards are listed first, under *Your boards*, and are used like any
other. A board takes the runtime of its chip — there is nothing to build
for a board of your own. The project's own package format is described on
[Project format](/docs/editor-overview/project-format/).

Nobody ships hardware across half the world to get it supported: the
description is the board. An imported board reports its module's
identity; a registered identity of its own is granted against a
submission (schematic, pin assignment, photo, description) — and that is also the path into the public catalog.

---

## Which processor

| Processor | Entries | Where it fits |
|:---|:---:|:---|
| **ESP32** | 45 | the workhorse: two cores, ethernet MAC, CAN, plenty of I/O |
| **ESP32-S3** | 39 | more RAM and a faster bus — the reference platform for boards with a display |
| **ESP32-PICO-V3** | 9 | the same ESP32 in a much smaller package |
| **ESP32-P4** | 1 | the fastest, with a native display interface (MIPI DSI) |
| **STM32F7** | 1 | the first of the STM32 family — see below |

**The ESP32-S3 is the reference platform.** Everything ctrl32 does must
work on it; when something does not fit, the design changes rather than
the platform. If you are choosing and have no other constraint, choose an
S3.

The **classic ESP32** has one thing the S3 does not: an **ethernet MAC**.
For a board that must sit on a wired network without an extra chip, this
is the reason to pick it.

!!! tip "Memory suffixes are worth reading"
    `N16R8` means 16 MB flash and 8 MB PSRAM; `N4` means 4 MB flash and
    no PSRAM. More flash means room for screens and fonts; PSRAM means
    room for trends, alarm history and images. The editor tells you when
    a project outgrows the board you picked — at your desk, not on the
    equipment.

## What each family can do

The families run the same runtime — same variables, same logic, same
pack — but the silicon differs, and a few capabilities follow the
silicon. This is the table to check before choosing:

| Capability | ESP32 | ESP32-PICO-V3 | ESP32-S3 | ESP32-P4 | STM32F7 |
|:---|:---:|:---:|:---:|:---:|:---:|
| Display | SPI panels | SPI panels | parallel bus, up to 7" | MIPI DSI, 10.1" | on-chip LTDC |
| WiFi | yes | yes | yes | via C6 companion | — |
| Ethernet | on-chip MAC | on-chip MAC | W5500 over SPI | on-chip | on-chip |
| CAN / CANopen | yes | yes | yes | yes | yes |
| RS485 / Modbus RTU | yes | yes | yes | yes | — (the Discovery board has no RS485 transceiver) |
| Modbus TCP | yes | yes | yes | yes | yes |
| MQTT telemetry | yes | yes | yes | yes | yes |
| MQTT over TLS | — | — | **yes** | **yes** | **yes** |
| PSRAM variants | quad (WROVER) | 2 MB | up to 8 MB octal | 32 MB | SDRAM |
| Trend curves in a project | 4 | 4 | 8 | 8 | 8 |
| WEBview clients | 2 | 2 | 2 | 2 | 1 |
| Headless (bigger program limits) | yes | yes | yes | yes | yes |
| Runtime update over the network | 8 / 16 MB flash | 8 MB flash | 8 / 16 MB flash | yes | yes |

Three rows deserve a sentence. *Runtime update over the network* needs
two runtime slots: a board with 4 MB of flash has room for one (a
runtime with a display is 2.4 MB), keeps the USB road and its device
page shows `ota=0`. The first update onto a two-slot runtime goes over
USB once; from then on the runtime travels like a program.

*MQTT over TLS* needs RAM the classic
ESP32 does not have — the editor refuses the option for such a board
at your desk (see [MQTT](/docs/buses/mqtt/)). And *trend curves*: the classic
core's RAM carries four curve buffers; the S3, P4 and F7 carry the
full eight.

---

## STM32, F7 first

The runtime is not tied to Espressif. The first STM32 target ships:
the **STM32F746 Discovery** is in the catalogue, its runtime flashes
[straight from the editor](/docs/getting-started/setup-stm32/) over the on-board ST-LINK
and updates over the network after that - the
same VM, the same variables, the same Modbus and CANopen, the same
rasteriser and the same pack format. Today that is one board of one
family: the F746 Discovery class. The rest of the family follows, and
[recipes](/docs/operation/recipes/) are not on STM32 yet.

What that means for you: a project is not locked to a chip family. The
screens, the logic and the variables are data, and the same data runs on the
silicon that suits the installation.

More of the family follows. Nothing below 64 kB of RAM will be
supported — under that, the runtime has nowhere to live.

---

## Boards with a display

**29 of the entries have a screen.** The rest are headless: they run
logic, talk to fieldbuses and serve the WEBview to a phone or a laptop,
without a display of their own.

Headless is a perfectly good way to build a setup. A board in the door
costs money and a hole in the enclosure; a WEBview on the operator's
phone costs neither. Many installations want both, and the same project
serves both without being written twice.

---

## The finished boards

These are complete devices — enclosure, display, touch, terminals:

| Family | Sizes |
|:---|:---|
| **inoCORE32** | compact controllers, with and without a display |
| **inoHMI32 / 43 / 53** | boards around 3.2", 4.3" and 5" |
| **stepHMI32** | boards in several sizes, 480×272 class |
| **Waveshare P4-NANO** | 10.1" on the ESP32-P4 |

!!! note "The hardware is not ours"
    ctrl32 is software only. The boards above are made and sold by their
    respective manufacturers; what we supply is the runtime that turns
    one into a programmable HMI. Ask
    the hardware vendor about hardware, and us about the software.

---

## Every board has an identity

Each entry carries a unique hardware code, and a new board revision gets
a **new** code — never a reused one. That code travels through the
system: the board catalogue, the runtime and the pack's `verify_target`
field all carry it.

The practical consequence: a pack built for one board is **refused** by
another. Upload the wrong file to the wrong board and it tells you so
instead of running something that was never meant for it.

---

## Choosing, briefly

| You need | Look at |
|:---|:---|
| a display in the door | a **board** — the size decides the rest |
| wired ethernet, no display | a classic **ESP32** development board with a LAN port |
| your own board around a module | a **module** — the pinout is yours to design |
| to try ctrl32 out this afternoon | a **preset** — DevKit plus a working configuration |
| the most headroom | **ESP32-S3** with 16 MB flash and PSRAM |

Then check [Performance and limits](/docs/operation/limits/) for what fits, and
[Chips and services](/docs/peripherals-and-services/) for what you can
attach.
