---
title: "Addresses (%I, %Q, %M)"
slug: addresses
section: "Editor"
order: 15
sidebar_position: 15
generator: tools/docs_export.py
---

# Addresses (%I, %Q, %M)

A variable has a name, and the name is what a program should use. Beside
it, every input, output and marker has an **address** in the IEC 61131-3
notation - `%IX0.4`, `%QW12`, `%MD3` - for those who think in addresses,
and for a program carried over from a controller that was written that
way.

**An address is a second way to write where a variable sits, never a
second value.** The variable `start` on GPIO 4 and the address `%IX0.4`
are one bit.

| Address | What it is |
|:---|:---|
| `%IX<byte>.<bit>` | one input bit (`%I0.4` means the same) |
| `%QX<byte>.<bit>` | one output bit |
| `%IW<n>` | one input word - an analog input, a number read from a bus |
| `%QW<n>` | one output word - an analog output, a number written to a bus |
| `%MD<n>` | a marker: 32 bits of memory, the first 1024 |
| `%MW<n>` | a half of a marker word (16 bits) |
| `%MB<n>` | a byte of a marker word |
| `%MX<byte>.<bit>` | one bit of a marker word |

---

## Where the addresses come from

Every device with inputs and outputs takes a run of addresses, one after
another:

1. **the board** - a pin's address is its GPIO number: GPIO 4 is
   `%IX0.4`, GPIO 13 is `%IX1.5`. The board takes 8 bytes;
2. **the digital chips** of the project (expanders, shift registers), in
   their order - 8 pins a byte;
3. **the Modbus devices and the CAN nodes**, in the order their first
   variable stands in VAR - 2 bytes for every 16 BOOL variables.

Words run the same way in a count of their own: the board's analog
inputs first (the word is the GPIO number), then the analog chips - a
word a channel - then the Modbus devices and CAN nodes, 16 words for
every 16 numbers.

`I` or `Q` follows the direction: an input pin and a variable that is
read are `%I`, an output pin and a variable the device writes are `%Q`.

### Moving a device

The first address of a device is yours to move. Type another byte at any
pin's row of the **Address** column - on the board page or on a chip's
page - and the whole device moves there; every pin of it follows. A
Modbus device or a CAN node moves the same way from the Address cell of
one of its variables in the VAR table. An analog device moves by its
word: the **Word** column of the board page, the Address cell of a
channel on a chip's page.

A start that would run into another device is refused. A device you
never moved stands behind the one before it.

![The pin table of the board page: every pin with its bit address, an analog pin with its word](img/addr-pins.webp){: .sb-center}

Variables declared on a pin and everything bound to it in a ladder or a
diagram follow the pin to its new address. An address **written in an ST
text** stays as you typed it - and is refused at build time when no
device sits there any more.

---

## An address in a declaration

In the VAR text, `AT` puts a variable on an address:

```iecst
VAR_GLOBAL
    start   AT %IX0.4 : BOOL;
    lamp    AT %QX1.5 : BOOL;
    level   AT %IW34  : INT;
    counter AT %MD3   : UDINT;
END_VAR
```

It is the same as choosing the pin in the variable's source - the text
and the source field show one fact, and the VAR table has it in the
**Address** column. `counter AT %MD3` makes the variable the marker word
3: `%MW6`, `%MB12` and `%MX12.0` are parts of it.

![Variables declared on addresses in the VAR text - an analog channel, Modbus and CAN values](img/addr-var.webp){: .sb-center}

An ST program can give a **name to a part** of a word or to a pin in its
own VAR. The name takes no memory; the place decides the type:

```iecst
PROGRAM STATS
VAR
    low AT %MW6 : UINT;
END_VAR
    low := low + 1;
END_PROGRAM
```

---

## An address without a declaration

An address may be used with no variable declared on it.

**In ST** an address goes wherever a variable goes:

```iecst
IF %IX0.4 AND NOT %MX0.0 THEN
    %QX1.5 := TRUE;
    %MW2    := %MW2 + 1;
END_IF;
```

![An ST program that names its inputs and outputs by address](img/addr-st.webp){: .sb-center}

**In a ladder or a diagram** type the address where you would pick a
variable - on a contact, a coil, a block's pin. A whole marker word
(`%MD3`) goes where a number goes; a byte or a half (`%MB13`, `%MW6`)
goes onto a numeric pin or a parameter of a block and the pin then shows
that address; a marker's bit on a contact is shown as the bit of its
word (`%MD0.10`).

The editor keeps a variable of its own for such an address while
something uses it. Declare a variable on the address later and
everything bound to the address is bound to your variable.

An address on a device the project does not have is refused - on the
desk, with the address named.

!!! warning "Write the parts of one marker word in one program"
    A bit of a marker is written on its own and never disturbs its
    neighbours. A byte or a half is read, changed and written back as a
    whole word - two programs in different tasks that each write a part
    of the same word can lose one of the writes.

---

## Markers overlap

`%MD0` is one 32-bit word. Its halves are `%MW0` (low) and `%MW1`, its
bytes `%MB0` (lowest) to `%MB3`, its bits `%MX0.0` to `%MX3.7`:

| | | | | |
|:---|:---|:---|:---|:---|
| `%MD0` | `%MB3` | `%MB2` | `%MB1` | `%MB0` |
| | `%MW1` | | `%MW0` | |

So `%MW6` is the low half of `%MD3`, and `%MB13` the second byte of the
same word. A marker is not retained and is zero after a start.
