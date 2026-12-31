---
title: "Controls and shortcuts"
slug: editor-controls
section: "Editor"
order: 13
sidebar_position: 13
generator: tools/docs_export.py
---

# Controls and shortcuts

**Properties** (the panel at the bottom) follows what you click: a widget
on a screen, a contact, coil or block on a ladder rung, a block in an FBD
diagram — name, variables, parameters, axis, all editable there. The
**Toolbox** on the right opens folded; expand the group you need.

Everything the editor can do is reachable with the mouse; the
shortcuts exist for the handful of actions you repeat all day. This
page is the complete reference — menus, keys, and what the mouse
does on each kind of canvas.

![The editor: device tree left, canvas centre, Toolbox and inspector right, Resources below the tree](img/editor-layout.webp){: .sb-center}

## Keyboard

| Keys | Action |
|:---|:---|
| `Ctrl+N` | new project |
| `Ctrl+O` | open project |
| `Ctrl+S` | save |
| `Ctrl+Shift+S` | save as |
| `Ctrl+Shift+F` | search the whole project |
| `Ctrl+Z` / `Ctrl+Y` | undo / redo — unlimited, across every editor (canvas, ladder, FBD, variables); the Edit menu shows how many steps each way |
| `F1` | the help page of what is selected — a block, a widget, a vision block, else the page in front |
| `F7` | build — compile and report, touch nothing |
| `F5` | download to the panel — build first, then send |
| `Ctrl+D` | duplicate the selected widget (with its children) |
| `Delete` | delete the selection — widgets on the canvas, blocks and contacts in ladder, the selected blocks or the selected wire in FBD and Vision |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | copy, cut and paste the selected blocks in FBD and Vision — the wires between them come along |
| `Ctrl+A` | select every block of the program in FBD and Vision |
| mouse wheel / `Ctrl` + wheel | scroll / zoom the FBD and Vision canvas (`Shift` + wheel scrolls sideways, `Home` = zoom 100 %) |
| `Esc` | drop the selection |
| `←` `→` `↑` `↓` | nudge the selected widget by 1 px |
| `Shift` + arrows | nudge by 10 px |
| `Ctrl+Enter` | apply the declaration pane (variables edited as text) |
| `Alt+F4` | exit |

Shortcuts stay out of the way while you type into a field — `Delete`
inside a name edits the name, not the screen.

## The menus

| Menu | What lives there |
|:---|:---|
| **File** | New (`Ctrl+N`), Open (`Ctrl+O`), **Examples** (every shipped example and tutorial, one click), Save (`Ctrl+S`), Save as (`Ctrl+Shift+S`), Export documentation, Download to panel (`F5`), Exit |
| **Edit** | Undo / Redo, each with its step count |
| **View** | Language, and the tabs under the canvas: Messages, Search (`Ctrl+Shift+F`), Watch |
| **Project** | Add device — the same list the tree's right-click offers |
| **Build** | Compile (`F7`) |
| **Online** | Download to panel (`F5`), Find devices, Compare with device, Scope, Force, **Simulation** start/stop |
| **Debug** | Pause and single-cycle Step — enabled while a simulation runs |
| **Tools** | Device library (the Modbus, CAN EDS and EtherCAT ESI catalogues) |
| **Window** | Close all tabs, Reset layout — the cure for a panel dragged somewhere unrecoverable |
| **Help** | Updates (check now / automatic), About |

## The toolbar, left to right

| Icon | Action |
|:---|:---|
| :ti-file-plus: :ti-folder-open: :ti-device-floppy: | new, open, save |
| :ti-arrow-back-up: :ti-arrow-forward-up: | undo, redo |
| :ti-terminal-2: | the serial [terminal](/docs/operation/online/) — the board's console |
| :ti-wave-square: | the scope (trace) |
| :ti-eyeglass: | [find devices](/docs/deployment/find-devices/) — COM and network sweep |
| *port picker* | which COM port or address the editor talks to — nothing is preselected, ever |
| :ti-plug: | **ONLINE** — connect to the running board (:ti-plug-connected: while connected) |
| :ti-download: | **download to the panel** (`F5`) — the only coloured icon in the bar, on purpose |

While a **simulation** runs (started from *Online → Simulation*),
a transport appears after the download icon: :ti-player-stop: stop,
:ti-player-pause: pause, :ti-player-track-next: one PLC cycle.
The rest of the time the bar carries no player icons — ONLINE is a
different mode and the two never mix.

## The mouse on the screen canvas

At **100 %** the canvas is **1 : 1** — the pixels you drag are the
panel's pixels. The mouse wheel over the picture zooms it in and out
around the pointer, from 25 % to 400 %; at 200, 300 and 400 % every
panel pixel is drawn as a square block, so what you see is still the
panel's picture, only larger. The bar above the canvas shows the
current percentage (pick one there, or **Fit** for the largest step
that fits the window), and a picture bigger than the window pans with
the scrollbars. The zoom is a view setting: it changes nothing in the
project.

| Gesture | Action |
|:---|:---|
| wheel over the picture | zoom in / out around the pointer |
| click | select a widget — the inspector follows |
| drag a widget | move it |
| drag the corner grip | resize (the primary selection carries the grip) |
| `Shift` + click | add to the selection |
| drag on empty canvas | rubber-band select everything inside |
| click empty canvas / `Esc` | select nothing |

Text is edited in the **inspector**, never on the canvas — what the
canvas shows is exactly what the panel will draw. With several
widgets selected, the bar above the canvas aligns, centres and
distributes them, and a drag moves the whole selection together.
The inspector always edits the primary selection — the one with the
strong outline and the resize grip.

## The mouse in ladder and FBD

Both program editors — [Ladder](/docs/programming/ladder/) and
[FBD](/docs/programming/fbd-composites/) — work the same way: **right-click is the whole
menu**. On a rung or the empty diagram it offers what can be added
there — contacts, coils, function blocks, branches; on an element
it offers cut, copy, paste and delete. `Delete` removes the
selection, `Ctrl+Z` takes anything back.

- **Ladder**: *+ Rung* adds a rung (and creates its variable when
  none is picked). Contacts and coils bind to a variable on the
  element itself - type its name, pick from the list under the field,
  or Enter a new name to create it; a block placed on a rung joins it
  with its EN pin.
- **FBD**: a program is numbered **networks** stacked like rungs
  (*+ Network*; right-click the number lane to insert, move or delete
  one); blocks come from the **Toolbox** (click adds into the
  selected network); a wire is **dragged** from an output to an input
  and runs as horizontal and vertical segments, a signal that feeds a
  block to its left goes around underneath. Across networks the
  variable's name carries the signal. Blocks never overlap: a block
  occupies its box and the names beside its pins, a block dropped onto
  another is moved clear to the right, and *Arrange* lays the columns
  out as wide as their blocks need. The canvas zooms, a group of
  blocks is selected and moved together, a wire is selected and
  removed on its own - see [The canvas](/docs/programming/fbd-composites/#the-canvas).
- **ST**: a plain text editor with completion; the declaration pane
  above applies with `Ctrl+Enter`.

The block palette is grouped the same way in both editors and in
the [function block reference](/docs/blocks/).

## The tree

Right-click is the builder: on **Application** it adds VAR lists,
POUs, alarms, libraries and axes; on a bus it adds the devices that
bus can carry ([adding a peripheral](/docs/buses/adding-peripherals/));
on a device it offers its card. Single click opens the page of
whatever is clicked — board, bus, device, screen, program. The
**Resources** panel under the tree expands into the full
diagnostics page with the :ti-arrows-maximize: button.

## Panels and layout

Every panel — tree, Toolbox, inspector, Resources — docks: drag its
title to move it, drop it on another edge, and **double-click a
floating panel's title to send it back** where it came from.
*Window → Reset layout* restores the factory arrangement when a
panel ends up somewhere unrecoverable.

## Where the rest lives

- Values are **written** to a running board from the
  [force page](/docs/operation/force/), never by typing into the canvas — online
  the canvas is read-only, deliberately.
- The [scope](/docs/operation/online/) records variables against the PLC cycle.
- Board pages hold everything hardware: pins, network, *Flash
  runtime*.
