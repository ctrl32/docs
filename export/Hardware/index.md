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

**Your own board with a display.** On a chip or a module the display is
yours to declare, in two rows of the board page:

- **Display** - the name you give the display,
- **Controller** - the list of display controllers, each with its bus and
  size. Picking one sets the size of the project's screens to that
  display; the first row of the list means no display.

Under them come the **display size** and the **display and touch pins**
of your board, picked from the chip's free pins. Until every required
pin is set, the build says which one is missing. A board imported from a
`.hdw32` file (below) adds its controller to the list - that is the way
to describe a display controller the catalog does not know yet.

A catalog board that carries a display shows the same rows greyed: its
name, controller, size, touch controller and the pins the display sits
on. They are the board's and cannot be changed.

**A round display.** For a round glass on a chip of your own, tick
**round display** in the **Shape** row under the display's size. The
editor then draws the screen as a circle, so nothing is placed in a
corner the glass does not have. A catalog board with a round display
says so itself.

**RGB panels.** On an ESP32-S3 with PSRAM and on an ESP32-P4 a display
can sit on the parallel RGB lines (16 colour lines, DE, PCLK, HSYNC,
VSYNC). Such a display is described in a board file: `lcd: { bus: rgb }`
with the pixel clock and the six timing numbers of the panel, the lines
in the pinout. A controller that wants its settings over three wires
first (an ST7701, for one) names those lines and the commands beside
them.

**E-paper.** An e-paper display shows the same screens as any other,
drawn in black and white: what is lighter than middle grey is white,
the rest black. The device redraws the paper only when something on the
screen changed, and no more often than the board's refresh time - a few
seconds, since the paper itself takes about that long. Put values that
change slowly on such a screen; a trend or an animation is not for it.
The canvas in the editor shows the screen in its colours. A board
without touch names two of its buttons as **screen keys**: one steps to
the screen before, the other to the next.

**A MIPI-DSI panel of your own.** On a chip with a DSI output (the
ESP32-P4) the controller list carries the MIPI-DSI controllers the editor
knows - ILI9881C, JD9365, JD9165, EK79007 - and, last, **Own MIPI-DSI
panel**. A known controller fills every field below and names the
display; the fields stay yours to change:

| Field | What it is |
|:---|:---|
| **Controller name** | the name of the panel's controller |
| **Display size** | width and height in pixels, as the panel scans |
| **Data lanes** | 1 or 2 |
| **Lane rate** | the bit rate of one lane, 80 to 1500 Mbps |
| **Pixel clock** | in MHz |
| **Horizontal / Vertical** | sync width, back porch, front porch |
| **Backlight** | whether its pin lights the panel high or low |
| **Touch controller** | the chip that reads the glass, or *no touch* - the list is under [Touch controllers](#touch-controllers) |
| **Touch axes** | *swap X and Y*, *mirror X*, *mirror Y* - how the touch lies on the glass |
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

### Touch controllers

The touch controller is named where the display is described: in the
**Touch controller** row of the board page - under a display picked from
the controller list and under a panel of your own alike - or as
`touch: { type: }` in a board file. Every controller works on every ESP32
chip that carries a display.

A display picked from the list starts with the touch it is usually sold
with. Pick another controller, or *no touch*, and the pin rows follow it.
**Touch axes** says how the controller's axes lie on the glass (swap X and
Y, mirror X, mirror Y). A resistive film (NS2009, TSC2007, XPT2046) also
has **Touch range**: the raw values it reads at the glass's edges - min X,
min Y, max X, max Y. An I2C touch chip is listed under **I2C** in the
devices tree; a click on it opens the board page.

| Controller | Name in a board file | Kind | Wired on |
|:---|:---|:---|:---|
| GT911, GT9271 | `gt911` | capacitive | I2C: `TOUCH_SDA`, `TOUCH_SCL`; `TOUCH_RST` where the board wires it |
| FT5x06, FT6x36 | `ft5x06` | capacitive | I2C; `TOUCH_RST` and `TOUCH_WAKE` where wired |
| CST816 | `cst816` | capacitive | I2C; `TOUCH_RST` |
| CST328 | `cst328` | capacitive | I2C |
| CST226 | `cst226` | capacitive | I2C |
| NS2009 | `ns2009` | resistive | I2C |
| TSC2007 | `tsc2007` | resistive | I2C, any of its four addresses |
| XPT2046 | `xpt2046` | resistive | four lines of its own: `TOUCH_SCLK`, `TOUCH_MOSI`, `TOUCH_MISO`, `TOUCH_CS` |
| none | `none` | | |

An **XPT2046** is wired on four pins that carry nothing else - not the
display's SPI lines and not a bus of the project. Where a module shares
them with the display on its connector, run the touch lines to pins of
their own.

A **resistive** film is calibrated by two numbers per axis in the board
file - `raw_min: [x, y]` and `raw_max: [x, y]`, the readings at the two
corners of the glass - and `swap_xy`, `inv_x`, `inv_y` say how the film
lies. A **capacitive** controller reports in pixels; `raw_max` is needed
only where its own frame is not the glass's. At start the device prints
on its console which controller answered and at which address, or that
it did not.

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

The ethernet chip of a board is named in its file as `ethernet: { type: }`:

| Chip | Name in a board file | Beside |
|:---|:---|:---|
| IP101 | `ip101` | a chip with an ethernet MAC (ESP32, ESP32-P4) |
| LAN8710, LAN8720 | `lan8710`, `lan8720` | a chip with an ethernet MAC |
| DP83848 | `dp83848` | a chip with an ethernet MAC |
| KSZ8041, KSZ8081, KSZ8091 | `ksz80xx` | a chip with an ethernet MAC |
| RTL8201 | `rtl8201` | a chip with an ethernet MAC |
| any other PHY with the standard registers | `generic` | a chip with an ethernet MAC |
| W5500 | `w5500` | any ESP32 chip, over SPI |
| CH390 (H, D) | `ch390` | any ESP32 chip, over SPI |
| DM9051 | `dm9051` | ESP32-S3 and ESP32-P4, over SPI |
| KSZ8851SNL | `ksz8851snl` | ESP32-S3 and ESP32-P4, over SPI |
| W6300 | `w6300` | RP2350, over SPI |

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
| Ethernet | on-chip MAC | on-chip MAC | W5500, CH390, DM9051 or KSZ8851SNL over SPI | on-chip | on-chip |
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
