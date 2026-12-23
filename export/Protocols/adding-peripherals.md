---
title: "Adding a peripheral"
slug: adding-peripherals
section: "Protocols"
order: 322
sidebar_position: 322
generator: tools/docs_export.py
---

# Adding peripherals to a board

A fifteen-second procedure: open the board, right-click to add a chip to
a bus, and it is in the project. The demonstration runs on the **inoCORE32-TM**
board and adds a TCA9555 expander and an ADS1115 converter to I2C.

![The device catalog: pick the chip, the bus rules decide where it may sit](img/board-catalog.webp){: .sb-center}

What those peripherals do at run time — mapping pins onto variables,
converter ranges — is described in
[Board peripherals and system services](/docs/peripherals-and-services/).

> **Pins are not configured at run time.** A peripheral added in the
> editor is **compile-time** configuration: it goes into the pack and
> the board reads it at startup. The pin assignment never changes while
> running — a deliberate decision that protects you from a badly
> uploaded project switching a pin that has something else on it.

## A second I2C bus

Some boards carry two I2C buses - one board has its relay expanders on
the first and its input expanders on the second, at the same addresses.
The device tree then shows two nodes, **I2C** and **I2C 2**; a chip added
from the menu of a node sits on that node's bus, and a chip of the board
itself is listed under the bus it is soldered to.

- The second bus exists on an ESP32, an ESP32-S3 and an ESP32-P4. Any
  other board refuses a chip on it when the project is built.
- An address must be unique **on its bus**: the same address may be used
  once on each.
- On a board that routes the second bus its pins are fixed. On a module
  you pick them on the board page, under *Bus pins*, in the rows
  **I2C 2 SDA** and **I2C 2 SCL**.
- A click on the **I2C 2** node opens the bus page; *Scan bus* there
  scans the second bus.

In a project file the chip says `bus: i2c2`:

```yaml
pins:
  i2c2: { sda: 4, scl: 5 }
peripherals:
  - { type: PCF8574, name: relays, bus: i2c, addr: 0x24 }
  - { type: PCF8574, name: inputs, bus: i2c2, addr: 0x24 }
```
