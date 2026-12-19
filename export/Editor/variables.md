---
title: "Variables"
slug: variables
section: "Editor"
order: 14
sidebar_position: 14
generator: tools/docs_export.py
---

# Variables

**A variable is the only place in the whole system where a value lives.**
A widget holds no value, only a reference to a variable; the logic reads
and writes variables; Modbus, CANopen and the browser all reach the same
ones. That is why the screen, the program and the outside world cannot
drift apart — there is nothing to drift.

The variable table is at the same time the PLC's **process image**.

![The variable list of the thermostat example — types, units, deadbands and access in one declaration block](img/tags-variables.webp){: .sb-center}

---

## VAR and RVAR

Variables live in **lists**, and a project has at least one.

| Object | What it is |
|:---|:---|
| **VAR** | a named list of global variables. A project starts with one called `VAR`; add more from *Add Object* to group things by area — `VAR_Heating`, `VAR_Conveyor`. |
| **RVAR** | the **retain** list — its variables survive a power-down. **At most one per project**, added the same way. |

The grouping in VAR lists is for you, not for the program: a variable in
`VAR_Heating` is reached by name exactly like any other. Split them when
a single list stops being something you can scan.

### Declaring variables

Open a VAR list from the tree. Its variables are a declaration in the
PLCopen shape, typed as text:

```
VAR_GLOBAL
    button : BOOL  { access := rw };
    light  : BOOL;
    delay  : TIME := T#10s { access := rw };
END_VAR
```

![Variables declared in VAR](img/first-variables.webp){: .sb-center}

- `:= value` is the initial value; `{ access := rw }` lets a screen, the
  browser or a bus write the variable, without it the variable is
  written by the program only.
- *Apply* (`Ctrl+Enter`) takes the text into the project. Text that is
  applied when you leave the window and is refused says why in the
  status bar.
- A new variable starts with the source **internal** — board memory
  only. Binding it to a real input or a bus is one field, see
  [Where the value comes from](#where-the-value-comes-from).

!!! tip "Name a variable for what it is, not where it is"
    `light` survives being moved to another output; `gpio32` does not,
    and in a year nobody remembers which pin was which.

### Retain is membership, not a checkbox

This is the part worth reading twice. **A variable is retained because
it is in the RVAR list** — not because a flag is set on it somewhere.

That single rule prevents the classic mess: retention declared in two
places that disagree, and nobody able to say which values actually
survive a restart. Open RVAR and you are looking at the complete list of
what the board remembers.

Move a variable in, and it is retained. Move it out, and it is not.

### What belongs in RVAR

Things that must be known after power comes back:

- a piece counter, an hour meter
- a setpoint somebody typed
- which step a sequence had reached
- a latched fault that must not clear itself by a power cycle

**What does not:** measurements, calculated values, anything the program
recomputes on its own within a cycle or two.

!!! danger "Never write retained data on every change"
    Retain storage has a finite number of write cycles. A variable
    that changes every cycle and is stored on every change wears the
    memory out within months.

    RVAR is for what you need to remember, not for the instantaneous
    value of a measurement. If you are unsure whether something belongs
    there, ask what breaks if it comes back as zero — if the answer is
    "nothing", leave it in VAR.

!!! success "FRAM makes this painless"
    On hardware with FRAM, writes take microseconds and the endurance is
    practically unlimited, so the whole timing problem around power loss
    disappears. Where retention matters, it is worth choosing hardware
    that has it.

---

## What every variable has

| Property | What it is for |
|:---|:---|
| **name** | the only thing you refer to it by; in ST it is an identifier |
| **type** | `BOOL`, `I16`, `U16`, `I32`, `U32`, `REAL` (f32), `STRING`, `TIME`, and the 64-bit kinds `LINT` (i64), `ULINT` (u64), `LREAL` (f64) |
| **access** | `ro` / `rw` — for the browser and the operator, not for the logic |
| **source** | where the value comes from (below) |
| **gain / offset** | conversion to a physical quantity: `y = x · gain + offset` |
| **unit, decimals** | how it is displayed |
| **deadband** | from what change on it counts as a change |

## 64-bit values

An energy meter's Wh counter, a totaliser, a serial number: numbers a
32-bit variable cannot hold. The three 64-bit kinds hold them on every
device - `LINT` (a signed whole number), `ULINT` (an unsigned one) and
`LREAL` (a double-precision real with the variable's *decimals*). A value
widget shows the whole number, the browser shows it digit for digit
(a JavaScript number would lose the low bits), MQTT publishes it as a
number and the Linux device serves it as an Int64 / UInt64 / Double
node over OPC UA. The device keeps the eight bytes beside the variable
table, so the lock-free table stays what it is; a reader never sees
half of two values.

| | With display | Headless | Linux |
|:---|:---:|:---:|:---:|
| 64-bit variables in a project | 64 | 64 | **2 048** |

A 64-bit variable comes from a **Modbus** device like a 32-bit one -
an energy meter's total in `fc: input` at its address - and takes **four
registers**, with the same `word_order` rule (*big* = the highest word
first, *little* = the lowest first); the device's slave serves it as four
registers too, and writes it back with FC16 only.

A **program** reads a 64-bit variable as a `REAL` and writes one from a
`REAL`. A `REAL` does not hold 64 bits, so the program sees about seven
significant digits of the value (a counter of 1 234 567 890 Wh reads as
1 234 567 936 in the program); the glass, the browser, MQTT, OPC UA and
Modbus carry the whole value. A bit selector (`energy.3`) is refused on a
64-bit variable. ONLINE, the editor shows the whole value - on a value
widget, at a ladder contact or an FBD pin - the way the device holds it.
On a Linux device the **OPC UA client** reads a 64-bit variable from an
Int64, UInt64 or Double node exactly (a narrower node arrives as a
number). Over **+7** a 64-bit variable is the S7-1200/1500's `LInt`,
`ULInt` or `LReal` - eight bytes in the data block, read and written
whole. Over **net32** it is published and subscribed like any other
variable; it takes two of a device's wire slots (see
[net32](/docs/buses/net32/)). A CANopen, gpio, peripheral or ADC source carries
32 bits and is refused at build.

An **input** widget on a 64-bit variable shows every digit, and the
keypad takes every digit back - whole numbers for LInt and ULInt, any
number for LReal - on the glass and in the browser alike.

A 64-bit variable in the **retain** list survives a restart like any
other retentive variable: all eight bytes, on every device (it takes
two of the retentive store's 64 words). A **force** holds a 32-bit
word, so a 64-bit variable cannot be forced; write it instead.

!!! warning "A name must not be an ST keyword"
    Names like `NOT`, `AND`, `VAR`, `REAL`, `TIME` or `END_IF` become
    something else in the generated program. The editor refuses them at
    build time and says which one.

---

## Bits of a word

Every bit of an integer variable is addressable on its own, everywhere
the variable itself goes:

- **ST**: `IF status.5 THEN`, `mask.0 := ready;`
- **Ladder / FBD**: a contact, a coil or a block's bool pin binds
  variable + bit — the picker offers the bit field
- **Screens**: the switch and led widgets carry `bit:`

The index must fit the declared width: bits 0–15 on a 16-bit variable,
0–31 on a 32-bit one. A wrong index, a `REAL`, a `TIME` or a bool (a bool
*is* a bit) are refused at build time with the variable named. The index
is a constant.

!!! success "A bit write never loses a neighbour"
    Writing `mask.0` from the logic while a browser switch flips `mask.7`
    is safe — bits are written atomically, so neither writer can undo the
    other's work.

---

## Where the value comes from

| Source | Meaning |
|:---|:---|
| **internal** | board memory only |
| **modbus** | from a controller, a drive or a meter — unit, function code, address |
| **canopen** | an object from a node's dictionary (index/subindex), over PDO or SDO |
| **gpio** | a local board input or output, optionally inverted |
| **periph** | a chip pin on a local bus (expander, thermometer, LED) |
| **adc** | the internal ADC1 — calibrated millivolts, × gain + offset |
| **opcua** | a node polled from an OPC UA server — see [The Linux runtime](/docs/hardware/linux-runtime/) |
| **s7** | a DB value or flag bit read from an S7 PLC — see [+7 (S7 PLC)](/docs/buses/plus7/) |
| **nvl** | a variable owned by another ctrl32 device — see [net32](/docs/buses/net32/) |

```yaml
- { name: vbat, datatype: f32, unit: mV, decimals: 0, deadband: 5,
    source: { adc: { pin: 34 } } }
```

The variable receives **millivolts** roughly ten times a second; a battery
divider is one `gain` away from volts. Only **ADC1** pins work (classic
ESP32: GPIO 32–39, ESP32-S3: GPIO 1–10) — ADC2 shares silicon with WiFi
and loses, so an ADC2 pin is refused at build time, not discovered on the
bench.

The quickest way to make one is the board card: every free pin has a row
with a name field, and a pin marked *ADC1* offers *analog input* in the
choice beside the name, next to *input* and *output*. Type the name, pick
*analog input*, and the variable exists with the pin already set; the
same choice turns it back into a digital one.

## Variables of a program and of a block

Not every variable has to be global.

**A ladder or FBD program has variables of its own.** They are declared
in the table of the declaration window at the top of the program's page
(*Add variable*: a name, a type, an initial value, an address if it
sits on a pin). Inside its program such a variable is called by its
plain name, `i`; everywhere else - another program, an ST text, a
screen - by `<program>.<name>`, `P1.i`. Two programs may both have an
`i`. The declaration window lists only what the program declares
itself, never the project's VAR.

![A ladder program with a variable of its own in the declaration table](img/decl-own.webp){: .sb-center}

**A function block's own variables exist once per instance.** A block
`LATCH` that declares `m`, used twice as `L1` and `L2`, has `L1.m` and
`L2.m`, and any program reads them by those names - in ST, on a contact,
on a block's pin. Blocks inside blocks chain: `Line.Pump.hours`.

**A block written in ST** is read the same way: a variable of its `VAR`
is `<instance>.<name>` for an instance placed on a diagram and
`<program>.<instance>.<name>` for one an ST program declares.

```iecst
total := T1.n + FILL.t2.n;
```

!!! note "Read, do not write, from outside"
    The value lives in the instance; what another program reads is a
    copy the owner refreshes at the end of every cycle. A write from
    outside is overwritten a cycle later - give the block an input for
    what the outside has to set.

Every input, output and marker also has an address (`%IX0.4`, `%MW6`) -
see [Addresses](/docs/editor-overview/addresses/).

---

## System variables

Every project has a set of variables the device fills in by itself,
once per cycle, before your logic runs. They live under the reserved
name `SYS.` and are used like any other variable — in a rung, in ST, on
a screen, in an alarm. Right-click a variable list in the tree and pick
*Add system variable* to bring one into the project; in ST you may
simply write it, `x := SYS.UPTIME_S;`, and the build adds it for you.

| name | type | meaning |
|:---|:---|:---|
| `SYS.FIRST_CYCLE` | BOOL | TRUE in the first cycle after start — the place for start-up code |
| `SYS.UPTIME_S` | DINT | seconds since start |
| `SYS.CYCLE_US`, `SYS.CYCLE_MAX_US` | DINT | the last and the worst cycle time |
| `SYS.OVERRUNS` | DINT | cycles that ran past their period |
| `SYS.CYCLE2_US`, `SYS.OVERRUNS2` | DINT | the same for the second task |
| `SYS.CYCLE3_US`, `SYS.OVERRUNS3`, `SYS.CYCLE4_US`, `SYS.OVERRUNS4` | DINT | the same for the third and fourth task |
| `SYS.CAN_OK` | BOOL | the CAN driver runs |
| `SYS.CAN_FAULT` | BOOL | the bus is off, or recovering from bus-off |
| `SYS.CAN_RECOVERIES` | DINT | bus-off recoveries since start |
| `SYS.ETH_OK`, `SYS.WIFI_OK`, `SYS.NET_OK` | BOOL | the interface has an address; NET_OK = either |
| `SYS.MQTT_OK` | BOOL | the MQTT client is connected |
| `SYS.NVL_PEERS`, `SYS.NVL_NODES` | INT | net32 peers alive, and configured |
| `SYS.MB_OK` | BOOL | every polled Modbus device answers |
| `SYS.S7_OK` | BOOL | the +7 connection is up |
| `SYS.RETAIN_BACKEND` | INT | where retentive values go: 0 flash, 1 FRAM, 2 EEPROM |
| `SYS.RETAIN_OK` | BOOL | the last retentive write succeeded |
| `SYS.RETAIN_SAVE` | BOOL | **writable** — set it and the retentive values are written now; the device clears it |
| `SYS.OTA_PENDING` | BOOL | a freshly updated runtime that has not confirmed itself yet |
| `SYS.TIME_VALID` | BOOL | the clock is set — NTP answered or the RTC was read |
| `SYS.HW_ID` | DINT | the board's hardware id |
| `SYS.HOUR`, `SYS.MINUTE` | INT | the wall clock in the project's time zone (*clock: tz*); 0 while `SYS.TIME_VALID` is FALSE |
| `SYS.MINUTE_OF_DAY` | INT | hour x 60 + minute, 0..1439 - the number a schedule compares |
| `SYS.WEEKDAY` | INT | 1 = Monday .. 7 = Sunday |
| `SYS.DAY`, `SYS.MONTH`, `SYS.YEAR`, `SYS.DAY_OF_YEAR` | INT | the date, 1-based |
| `SYS.UTC_OFFSET` | INT | the device's offset to UTC in minutes, summer time included (120 in Bratislava in June) - what SUNTIMES needs |
| `SYS.BATTERY_PRESENT` | BOOL | a battery is fitted and known to the device (a Linux device with a UPS, such as the reTerminal with its E10-1) |
| `SYS.ON_BATTERY` | BOOL | the supply is gone and the battery carries the device — the moment to save, to warn, to stop what must not run unattended |
| `SYS.CHARGING` | BOOL | the charger is charging |
| `SYS.BATTERY_PERCENT` | INT | 0..100 when the device has a gauge, otherwise -1 (the E10-1 has none: judge the pack by its voltage) |
| `SYS.BATTERY_VOLTAGE` | REAL | the battery pack, in volts |
| `SYS.INPUT_VOLTAGE` | REAL | the supply at the charger's input, in volts (the 12 V jack or PoE) |
| `SYS.ACCEL_X`, `SYS.ACCEL_Y`, `SYS.ACCEL_Z` | REAL | the device's accelerometer, in g (a reTerminal lying flat reads about -1 on Z) |
| `SYS.TILT` | REAL | degrees between the device's face and level — 0 lying flat, 90 standing upright |
| `SYS.SHOCK_G` | REAL | the largest acceleration seen in the last two seconds, in g — a knock, a drop, equipment that vibrates |
| `SYS.LIGHT` | REAL | the device's light sensor, in lux; -1 where there is none |

A fact a device does not have reads FALSE or 0 there; nothing is ever
invented.

### Saving retentive values

Retentive variables are written to the chip on an interval that suits
it — an EEPROM once in five minutes (its cells wear), FRAM every second,
flash every ten seconds. *Project → Retentive save interval* changes it
for a project that needs to. Independent of the interval,
`SYS.RETAIN_SAVE` writes everything **now**: put it on the OK of a keypad
and a value the operator confirmed is on the chip before the hand leaves
the glass, whatever the interval says.

!!! note "EEPROM cells wear"
    An EEPROM cell takes about a million writes. A program that pulses
    `SYS.RETAIN_SAVE` every cycle, or an interval of a few seconds on a
    value that changes all the time, wears it out in months. FRAM does
    not care.

!!! note "Battery duty, not measurement"
    The internal ADC is fine for a battery level, a potentiometer or a
    light sensor. For anything called **measurement**, use an
    ADS1115-class peripheral on the I²C bus — see
    [Adding peripherals](/docs/buses/adding-peripherals/).

!!! danger "Word order for Modbus `REAL`"
    A `REAL` travels over Modbus in two 16-bit registers, and **the word
    order differs from vendor to vendor**. It is the most common source
    of nonsense values. There is a `word_order` switch for it — when
    23.5 °C reads as 3.4·10³⁸, start there.

!!! note "SDO never in the cycle"
    CANopen objects read over **SDO** are slow and do not belong in the
    cycle — they are for parameterisation at startup. What belongs in the
    cycle is **PDO**. See [CANopen](/docs/buses/canopen/).

    A drive's diagnostics — current, torque, DC link voltage, output
    frequency, error code — are plain variables with a `canopen` source
    and a `gain`; the PDO mapping of the CAN device decides which objects
    travel each cycle, and a screen only names the variables. One bit of
    the statusword (`drive_sw.3`) is a lamp or an alarm condition with
    no further logic.

---

## TIME — a duration the operator can set

Delays belong to the operator, not to a rebuild. That is what a `TIME`
variable is for:

```yaml
- { name: delay, datatype: time, unit: s, decimals: 1, init: 2500 }
```

- **the table always holds milliseconds** — the logic, the buses and
  Modbus see an ordinary integer
- **the board shows it the readable way** — `2s500ms`, `10s`, `1m5s`,
  `1h2m` — and the keypad **edits it in the variable's unit** (`ms`, `s`,
  `min`, `h`): with `unit: s` the operator types `2.5` and 2500 is stored
- **`min`/`max` on the `input` widget are in the same unit**, so the
  operator is bounded by numbers they can see
- **in ST it is a `TIME`**, so `t1(PT := delay)` and
  `delay := T#1s500ms` need no conversion

That is how a "preheat time" reaches an operator's screen: an `input`
bound to a `TIME` variable, and the same variable as the timer's `PT`.

!!! note "Time comparisons are unsigned"
    A `TIME` runs past 2³¹ ms (24.8 days), which is ordinary for
    something never switched off. Comparisons are unsigned, so
    `IF t1.ET > T#500ms` still holds after a month.

---

## Deadband is not cosmetics

An analog input always has noise. Without a deadband the board repaints
the display on every flicker of the last bit, and sends that same flicker
over the WebSocket to every connected browser.

Set it **larger than the noise and smaller than what you care about**:
for a pressure resolved to 0.01 bar, 0.05 bar is sensible.

This one field does more for how a project feels to use than any other.

---

## Why reading a variable is the most expensive thing in the cycle

The variable table is **lock-free**: a value is one naturally aligned
32-bit word and a type never changes after registration, so a reader gets
either the old value or the new one, never half of each. The hardware
guarantees it and no lock is needed.

Before that, every access paid for a lock — about 1.5 µs per take/give
pair, which was 20–100× the memory access it guarded. The control
program went from 1.32 ms to **0.30 ms**. See [Performance and
limits](/docs/operation/limits/).

**The practical consequence: keep intermediate results in POU local
variables, not in global ones.** A global variable is an interface — to
the screen, to Modbus, to monitoring. Not scratch space.

!!! warning "A type wider than 32 bits does not fit"
    `LREAL`, `LINT` and a string stored inside the value are unsupported
    precisely because they would break the lock-free read. Strings are
    indices into a string table.

---

## A snapshot, not an instant

The renderer and online monitoring both read a **snapshot**: every value
in it is fresh in itself, but it is not a consistent instant across all
of them. It never was — a writer updates them one at a time.

For display that is right. When you need two values guaranteed to be from
the same cycle, compute them in the logic and write the result.

---

## Limit

**512 variables** (an ESP32-P4 board: 4 096; a Linux device: 20 480; an ESP32 without PSRAM, the
LITE class: 128 — the full table by board type is in
[Performance and limits](/docs/operation/limits/)). In practice this is
the first thing to run out — before blocks, before compilation. The
editor refuses a project over the limit at build time, at your desk.
