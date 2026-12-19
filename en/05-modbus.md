# 5. Modbus – using the display and plug-ins in the Miniserver

[← Overview](README.md) · [Deutsch](../de/05-modbus.md)

**Time:** 15 minutes · **You need:** a connected display with a **fixed IP address** ([Network](01-network.md)),
Loxone Config and a Miniserver user with administrator rights.

## What is Modbus – in one sentence

Over **Modbus TCP** the Miniserver regularly asks the display for values (e.g. “bathroom window open?”, “power of
the plug”) and switches things on the display (e.g. “play the bell”, “plug on”). The display is a **Modbus server**,
the Miniserver fetches the values.

This way every device connected to the display (Nuki, Shelly, calendar) becomes **ordinary inputs and outputs** in
the Miniserver – you use them in Loxone Config like any other input.

## What the display itself offers (addresses 0–9)

| Kind | Address | Function |
|---|---|---|
| Output (coil) | 0 | **Bell** – a short pulse plays the bell sound |
| Output (coil) | 1 | **Night mode** on/off |
| Output (coil) | 2 | **Display active** – 0 = black screen (e.g. when nobody is home) |
| Value (register) | 0 | **Brightness** 0–100 % (when on the display “Brightness comes from: Modbus TCP”) |
| Value (register) | 1 | **Bell volume** 0–100 % |

## Plug-ins (from address 10)

Every plug-in device with Modbus gets a **fixed address range** when it is added (display-only blocks such as
departures or the weather forecast without pollen have none). A device added later never moves the
addresses of the others. MQTT devices (Zigbee2MQTT, Tasmota …) work the same way – see [MQTT](14-mqtt.md). The **device settings** (double-click the plug-in) show the **Modbus IOs** on the right:

![Modbus IOs of a Shelly plug](img/tool_shelly_plug.png)

| Column | Meaning |
|---|---|
| Use | ticked = this value goes to the Miniserver |
| Name | double-click: own name (appears like this in Loxone Config) |
| Type | **Coil (command)** = the Miniserver switches · **Register** = the Miniserver reads a value |
| Address | the Modbus address |
| Polling (s) | how often the Miniserver asks |
| Live value | the current value while the tool is connected to the display |

On the left you set **room** and **category**; the inputs then land in the right room in the Miniserver. With “Send
new values to the Miniserver at once” changes (e.g. a window opens) arrive without waiting.

All addresses at a glance: right-click a plug-in → **Modbus overview …**

![Modbus overview](img/tool_modbus_overview.png)

## Transfer into the Miniserver – automatically

The config tool can write the Modbus inputs and outputs **straight into the program of the Miniserver**. You do not
have to create anything by hand.

1. First set up all plug-ins and **Transfer to display**.
2. In **Loxone Config disconnect from the Miniserver** (important – otherwise Loxone Config overwrites the change at
   its next save).
3. In the config tool menu **Miniserver → Modbus in the Miniserver program …**
4. Enter user and password of a Miniserver **administrator** (not stored).
5. The tool loads the program (read only) and shows what it would do, e.g.:
   - “New Modbus server … with 14 IOs” (the first time)
   - “Add IOs to the existing Modbus server”, “Remove IOs that are no longer used”
   - IOs already **connected** in the program are **never** deleted.
6. Check name and **address** of the Modbus server: DNS name or IP of the display and port 502.
7. Tick **Loxone Config is not connected to the Miniserver**.
8. Keep **Restart the Miniserver afterwards** ticked (the new program applies only then).
9. **Transfer to the Miniserver …** – the Miniserver restarts its program (about 1 minute).

Before that the tool makes a **backup** of the old program – on the Miniserver and on the PC. **Restore a backup …**
brings you back at any time.

### Afterwards in Loxone Config

1. Connect to the Miniserver and **load the project from the Miniserver** (do not open the old file on the PC!).
2. Under *Periphery → Modbus server* you find “Display …” and below it one device per plug-in, e.g. “Bathroom
   window” with its inputs.
3. Use the inputs as usual, e.g. the window input in the window monitoring.
4. Save.

If a plug-in is added later: set it up, transfer and repeat the steps above – only the new parts are added.

## Alternative: import a template by hand

Menu **Display → Maintenance → Create Loxone template (Modbus TCP) …** saves a template file. Import it in Loxone
Config as a Modbus server template. This is the classic way; you set room and category yourself then.

## If it does not work

| Problem | Solution |
|---|---|
| The Miniserver reads no values | Does the display have a fixed IP? Is the address of the Modbus server in Loxone Config right? Port 502? |
| A value stays 0 | Is “Use” ticked and transferred to the display? Is the device online (live value)? |
| “The program could not be changed” | Usually Loxone Config was still connected or saved – disconnect and try again |
| IOs missing in Loxone Config after the transfer | Load the project **from the Miniserver**, not the file from the PC |
