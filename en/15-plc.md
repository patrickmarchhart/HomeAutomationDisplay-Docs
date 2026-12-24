# 15. PLC – your own controller inside the display

[← Overview](README.md) · [Deutsch](../de/15-plc.md)

The display can do more than show things. With the **PLC** (programmable logic controller), your own logic runs
directly in the display. Motion detectors switch the light, the schedule controls the heating, the shading follows
the sun. No Miniserver is needed for this.

You program graphically in the config tool. Drag blocks from the palette onto the drawing area and connect them with
lines, as in Loxone Config. About 170 blocks are ready to use ([all blocks](16-plc-blocks.md)): from AND/OR and timers to the lighting controller,
room controller, burglar alarm and energy manager. Many of them also appear on the display as a tile you can operate.

![PLC editor](img/plc_editor.png)

> **With or without a Miniserver:** the PLC runs on its own or next to a Miniserver. Tiles of the Miniserver and of
> the PLC can share one page. The display knows by itself where a tap belongs.

## Contents
1. [The editor at a glance](#1-the-editor-at-a-glance)
2. [Inserting and connecting blocks](#2-inserting-and-connecting-blocks)
3. [Inputs and outputs](#3-inputs-and-outputs)
4. [Settings of a block – the gear](#4-settings-of-a-block--the-gear)
5. [Memory flags, constants, operating modes and holidays](#5-memory-flags-constants-operating-modes-and-holidays)
6. [Pages and own logic blocks](#6-pages-and-own-logic-blocks)
7. [Testing in the simulation](#7-testing-in-the-simulation)
8. [Transfer and LiveView](#8-transfer-and-liveview)
9. [PLC tiles on the display](#9-plc-tiles-on-the-display)
10. [Several displays, backup, earlier versions](#10-several-displays-backup-earlier-versions)
11. [Example: hall light with motion detector and schedule](#11-example-hall-light-with-motion-detector-and-schedule)
12. [Frequently asked questions](#12-frequently-asked-questions)

## 1. The editor at a glance

In the main window of the config tool, the tab **"PLC editor"** opens the editor:

| Area | What for |
|---|---|
| **Palette** (left) | all blocks by group: logic, timers, counters, calculation, control, lighting, shading, operation, display values, climate, energy, pool and garden, security, time functions, text … plus devices, memory flags, constants, operating modes and virtual inputs/outputs |
| **Drawing area** (middle) | where you build the logic; the pages are tabs at the top |
| **Properties** (top right) | name, room, category and parameters of the selected block, otherwise the settings of the logic (name, cycle time, location) |
| **Inputs and outputs** (bottom right) | all inputs and outputs of the logic with their current value |
| **Toolbar** (top) | new, open, save, undo, simulation, transfer to the display, read from the display, LiveView, intervention log |

Hover over a block or a pin: a tooltip explains what it does.

## 2. Inserting and connecting blocks

1. Drag a **block from the palette** onto the drawing area.
2. Drag a line from an **output** (right side of the block) to an **input** (left side).
3. Unconnected inputs are **parameters**. Enter their value in the properties, for example the time of a staircase
   light.

The colour of a pin shows its type: green = on/off, orange = number, blue = whole number, violet = time. The PLC
converts numbers and on/off by itself when you connect them, like Loxone: a number other than 0 is "on".

Select several blocks with a frame to move, copy (Ctrl+C/Ctrl+V) or delete (Del) them. Ctrl+Z undoes every step.

## 3. Inputs and outputs

The logic needs values from outside and switches something. For this there are:

- **Devices** (palette "Devices"): everything the display knows. Shelly switches, dimmers and RGBW devices, BLU
  sensors and buttons, Nuki, Modbus devices and the display itself (brightness, night mode, bell …). Every device
  brings its channels; drag a channel onto the drawing area.
- **Inputs and outputs of the logic**: freely named values that you can set by hand in the simulation.
- **Virtual inputs/outputs** (HTTP and UDP): other systems send values to the display or receive them from it, for
  example an inverter, a script or a second house.

> A device switched by the PLC is locked for Modbus writes of the Miniserver. This way, two controllers never fight
> over the same light.

## 4. Settings of a block – the gear

Blocks with settings of their own show a **gear** at the top right. A click opens the settings window, for example
for the loads of the energy manager, the windows of the window monitor, the zones of the irrigation or the texts of a
status display. **OK** keeps the change, **Cancel** discards it.

![Settings window of the energy manager](img/plc_settings.png)

The **lighting controller** has its own large window: up to 18 light circuits (switch, dimmer, RGBW, tunable white),
moods with a colour wheel and preview, automatic by motion and operating mode, presence simulation and daylight.

![Lighting controller](img/plc_light.png)

## 5. Memory flags, constants, operating modes and holidays

- **Memory flags** keep a value and make it available everywhere in the logic. The first insert creates the flag;
  every further insert places a reference to it.
- **Constants** are fixed values with a name, for example "comfort temperature". Change the constant and the value
  changes everywhere.
- **Operating modes** apply to the whole house: vacation, working day, holiday and own modes like "Party" or "Home
  office", with a calendar. The public holidays of Germany or Austria are already included; you can add your own
  days. On a holiday, timers use their switching times for holidays.

![Operating modes and holidays](img/plc_modes.png)

Each group has a **"+"** in the palette to create a new entry.

## 6. Pages and own logic blocks

- **Pages:** "+" next to the tabs adds pages, for example one per room. To draw a line to another page, drag it over
  that page's tab: after a moment the page switches and you drop the line there. The editor then sets a pair of
  connectors.
- **Own logic blocks:** select several blocks and choose "Combine into a logic block" (Ctrl+G or right click). The new
  block appears in the palette under "Own logic blocks" and can be used as often as you like. A double click opens
  it; a change applies to every instance. Logic blocks can be exported and imported into another logic.

## 7. Testing in the simulation

**Simulation** runs the logic on your PC, without any display. Switch inputs in the list on the right with a tick or
a number. Every line shows its value; active on/off lines are bold green. With "1 ×" next to it you can let time run
faster, for example to test a schedule or a staircase light.

![Simulation](img/plc_simulation.png)

The logic is locked during the simulation. A second click on **Simulation** ends it.

## 8. Transfer and LiveView

1. Choose the display at the top of the config tool.
2. **"Transfer to the display"**: the editor checks the logic and sends it to the display. It runs there at once and
   keeps running after a restart, with no PC needed.
3. **LiveView** shows the values of the logic running in the display, like the simulation. You can intervene:
   - **Force** holds an input or output until you release it.
   - **Set once** acts for exactly one cycle.
   - **Parameters** can be changed while the logic runs.

   All active interventions are listed at the bottom right and can be released with one click.
4. The **intervention log** shows who changed what and when (PC and user).

"Read from the display" loads the logic that is running in the display into the editor.

> Only **one** config tool at a time can be connected to the PLC. For watching only, there is a separate login (menu
> PLC → "Observer access …").

## 9. PLC tiles on the display

Many blocks have a **tile**: switch, dimmer, lighting controller, shading, gate, schedule, room controller, sauna,
pool, burglar alarm, alarm clock, energy manager, PV forecast and many more. They look and work exactly like the tiles
of Miniserver blocks ([list with pictures](13-blocks.md)).

1. In the gear window of the block, tick **"Show on the display"** and choose room and category.
2. In the tab **"Visualization"**, the block is listed in the block list under **"PLC"**.
3. Drag it onto a page and transfer the pages as usual ([Designing pages](04-designing-pages.md)).

Manage rooms and categories in the editor with "Rooms …" and "Categories …". "Tabs per room" creates one page per
room with one click.

## 10. Several displays, backup, earlier versions

- **Several displays:** one display is the **master**: the logic runs there with all devices. Pair further displays
  in the menu PLC → "Pair displays …". They show and operate the tiles of the master and offer their own display to
  the logic (brightness, night mode, bell …). The connection is encrypted.
- **Backup:** the display backup (device manager → **Back up …** → complete backup) contains the logic, the retained values, changed
  switching times and, if you want, the statistics ([Backup and restore](11-backup-restore.md)).
- **Earlier versions:** the config tool keeps every transferred logic, the last ten per display. Menu PLC → "Earlier
  versions …" opens one of them in the editor.
- **Retained values:** states like switches, brightness, shading position, meter readings or operating hours survive
  a restart or a power failure.

## 11. Example: hall light with motion detector and schedule

Goal: at night the motion detector switches the hall light on for 3 minutes; the button does so at any time.

1. From "Devices", drag the channel of the **motion detector** (e.g. Shelly BLU Motion) and of the **button** onto
   the drawing area. Put the switching channel of the **lamp** next to them as an output.
2. From "Operation", insert the **schedule**. You set its switching times later on the display, for example every
   day from 22:00 to 6:00.
3. From "Logic", insert an **AND**: motion detector to IN1, output Q of the schedule to IN2.
4. From "Lighting", insert the **staircase light switch**: AND to TRG, button to ON, Q to the lamp. Set the
   parameter T to 3 min.
5. Start the **simulation** and tick motion detector and schedule: the light goes on and off again after 3 minutes.
6. **Transfer to the display**. Done.

With "Show on the display" for the staircase light switch and the schedule, both become tiles: switch the light by
hand and change the night times right on the display.

## 12. Frequently asked questions

**Do I need a Miniserver?** No. The PLC runs on its own. With a Miniserver, both work side by side.

**What happens after a power failure?** The display restarts and the logic continues with the retained values.
Schedules switch only once the time is correct again.

**Does the logic run when the PC is off?** Yes. The PC is needed only for programming.

**How fast is the PLC?** The logic runs in a fixed cycle, normally every 50 ms (adjustable from 10 to 500 ms).

**Do the blocks behave like Loxone's?** The blocks follow Loxone's public description. Only the data sources from the
internet are our own: aWATTar for spot prices, Open-Meteo for weather and PV forecast, your own mail server for
e-mails.

**The logic is not transferred.** The editor shows the reason, for example an input without a source, a loop, or
another config tool that is connected at the moment. More in [Troubleshooting](12-troubleshooting.md#plc).
