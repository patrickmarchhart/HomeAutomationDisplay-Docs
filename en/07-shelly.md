# 7. Adding Shelly devices

[← Overview](README.md) · [Deutsch](../de/07-shelly.md)

**Time:** 5–10 minutes per device · **You need:** a connected display in the **Wi-Fi** or LAN and the Shelly
device within Bluetooth range.

Shelly devices have **no tile of their own**. The display reads and switches them and passes everything on to the
Miniserver over **Modbus** ([Modbus](05-modbus.md)). In Loxone Config you then use them like any other input or
output.

There are three kinds:

| Kind | Examples | How the display reaches them |
|---|---|---|
| **Shelly BLU** (battery) | door/window, motion, H&T (temperature/humidity), button, RC Button 4, Wall Switch 4, distance, TRV (radiator thermostat), weather station | **Bluetooth** – the display listens, no pairing needed |
| **Shelly Wi-Fi** | Plug M Gen3 (plug with metering), Presence Gen4 (presence sensor), dimmers and RGBW (Gen3, Plus, Pro), bulbs, and any other Gen2/Gen3/Gen4 relay, plug or light device (e.g. Shelly 1PM Gen4, Plug S Gen4) | **Wi-Fi** – brought into the display's Wi-Fi once over Bluetooth |
| **Shelly Gen1** (older devices) | Dimmer 1/2, Shelly 1/1PM/1L/2.5, Plug/Plug S, RGBW2, Bulb, Duo, Vintage | **Wi-Fi** – set up with the Shelly app, the display finds them in the network |

## Search for the device

1. Tab **Devices** → **Add ▾ → Shelly device …**
2. **Start Bluetooth search**.
3. **Press the button of the device** so that it sends (BLU devices send only rarely otherwise). It appears in the
   list.

![Add Shelly](img/tool_shelly_add.png)

*What you see now:* model, Bluetooth address and signal strength; “encrypted” or “set up Wi-Fi” behind it.

## Shelly BLU (sensors and buttons)

1. Select the device and give it a name (e.g. “Bathroom window”).
2. **Encrypted?** Then enter the **key** (32 characters). You find it in the Shelly app or the Shelly BLE debug app
   when you switch on the encryption there.
3. **OK** – done. No pairing, no extra load on the battery.

Double-clicking the device shows its settings with the Miniserver IOs (e.g. window contact, battery, illuminance,
rotation):

![Shelly BLU door/window](img/tool_shelly_sensor.png)

## Shelly Wi-Fi (plugs, relays, dimmers, RGBW, bulbs, Presence Gen4)

### New device – set up Wi-Fi

1. Select the device marked “set up Wi-Fi” in the list.
2. **Set up Wi-Fi** – over Bluetooth the display gives the Shelly **the Wi-Fi it is in itself** (name and
   password; nobody sees the password).
3. Wait until the device is in the Wi-Fi; the tool shows its new address.
4. Recommended: choose a **fixed address** so that the display always finds the device.
5. Set a **password** for the Shelly device (protects it in the Wi-Fi), **Test connection**, **OK**.

### Device is already in the Wi-Fi

Set up with the Shelly app? Then **Search in the Wi-Fi** – the display finds it in the network. Select it, enter the
password of the device (if set), **OK**.

![Search in the Wi-Fi](img/tool_shelly_wifi_search.png)

*What you see now:* every device found once, with its name from the Shelly app, the model and the address;
older devices with the addition **(Gen1)**.

![Shelly plug](img/tool_shelly_plug.png)

Devices without their own entry (e.g. new Gen4 models) are recognised as Shelly devices from Gen2 on; whether a
device switches a relay or controls lights, the display reads from the device itself. With several relays, the first
one is switched.

The plug delivers power, voltage, current, energy and temperature among others; the output **Relay** switches it from
the Miniserver.

### Older Shelly devices (Gen1)

Older Shelly devices (first generation, e.g. **Dimmer 2**, **Shelly 1PM**, **Plug S**, **RGBW2**, **Duo**) have no
Bluetooth. Bring them into the Wi-Fi with the Shelly app; **Search in the Wi-Fi** then lists them with **(Gen1)**,
e.g. “Dimmer 2 (Gen1)”. Select, enter the password if a login is set on the device (the user is always “admin”),
**OK**.

- Dimmers, RGBW2 and bulbs are controlled like the newer light devices (brightness, colour, colour temperature,
  fading time). For the RGBW2 and the bulb the mode set on the device counts: colour or white (RGBW2: 4 white
  channels).
- On the Shelly 2.5 the first channel is switched.
- **The display is the master:** it knows the state from its own commands. If somebody switches or dims directly at
  the device (button, Shelly app), the display sees it only with its next command or after one minute at the latest.

### Controlling light devices from the Miniserver

For every light device (dimmer, RGB, RGBW, tunable white, bulbs; Gen1 too) **save Modbus configuration** creates
two actuators per channel in the Miniserver program:

![Shelly dimmer with Modbus IOs](img/tool_shelly_light.png)

| Actuator | Purpose | Connect to |
|---|---|---|
| **Dimmer actuator** | simple dimming 0–100 % | analog output of a light controller or dimmer block. Set the output to **0–100 %**, otherwise only 0–10 arrives |
| **SMART actuator** | smart value: brightness, colour or colour temperature and **fading time** | through a **memory flag** to output `AQ` of the light controller (see below) |

Connect the SMART actuator in Loxone Config like this:

1. Create a **memory flag** and choose the matching smart actuator as its type:

   | Shelly device | Type of the memory flag |
   |---|---|
   | Dimmer (one channel) | **Smart actuator single channel** |
   | Tunable white (CCT) | **Smart actuator tunable white** |
   | RGBW | **Smart actuator RGBW** |
   | RGB | **Smart actuator RGBW** (the white channel stays unused) |

2. Use the memory flag as output of the light controller: output `AQ` of the light controller → memory flag.
3. Connect the memory flag to the **SMART actuator** of the Shelly device and save the program.

Without the memory flag the Miniserver sends only on/off (0 or 1). The SMART actuator needs the data type
**64-bit double** – the config tool creates it that way. The fading time comes from the light controller (e.g. 1 s
when switching, 0.2 s when dimming) and is passed on to the Shelly. The hint text of the actuator says the same.

With **network intercommunication** the SMART actuator is a real smart actuator output of the peer: connect output
`AQ` of the light controller directly, without a memory flag ([intercommunication](05-modbus.md#network-intercommunication)).

### Presence sensor (Presence Gen4)

Set up like the plug. Then you define the **zones** (e.g. “Sofa”, “Dining table”) directly in the config tool – you
do not need the Shelly app for that.

1. Double-click the presence sensor in the plug-in list and choose **Zones and sensor settings …** (or right-click
   the entry). The tool loads the zones from the sensor through the display.

   ![Zones of the presence sensor](img/tool_presence_zones.png)

   *What you see now:* on the left the room from above, as you look from the room at the sensor (yellow dot at the
   top, grid 0.5 m, up to 8 m). Zones are coloured rectangles, **red dots** are persons the sensor detects right
   now – live, every second. So you see at once whether a zone is in the right place.
2. **Add zone** creates a new zone. **Drag** a zone to move it, drag a **yellow corner** to resize it.
3. **Double-click** a zone (or **Zone …**): name, colour, **Zone active**, **Presence after** (how long someone must
   be detected) and **Absence after** (how long nobody must be there until the zone counts as empty).
   **Delete zone** removes it.
4. On the right the tabs for the sensor itself: **LED**, **Mounting** (height, **Calibrate tilt** – mount the sensor
   first and keep it still), **Detection**, **Fine-tuning** and **Brightness**.
5. **Apply** writes the zones and settings to the sensor through the display.

**Back up and copy:** **Save backup** keeps the settings of the sensor in the configuration, **Restore …** writes them
back (e.g. after a replacement). **Save as template …** and **Apply template …** copy zones and settings to another
presence sensor.

In the Miniserver the main zone and up to 4 further zones arrive as their own presence inputs (see *Modbus IOs* in the plug-in settings).

## Afterwards

1. **Transfer to display**.
2. **Modbus in the Miniserver program …** – see [Modbus](05-modbus.md).

## Problems

| Problem | Solution |
|---|---|
| A BLU device does not appear | Press the button of the device and search again; closer to the display |
| Values stay empty | Encrypted? Check the key. |
| Plug “not reachable” | Is it in the Wi-Fi (LED)? Fixed address right? **Test connection** in the window |
| Gen1 device does not appear in **Search in the Wi-Fi** | Gen1 devices have no Bluetooth: bring them into the Wi-Fi with the Shelly app first; with a login on the device, user “admin” and its password |
| Light only switches on/off, no colour or fading | Connect the SMART actuator through a **memory flag** of the matching smart actuator type – see [light devices](#controlling-light-devices-from-the-miniserver) |
| Brightness arrives only up to 10 % | Set the output of the light controller to **0–100 %** |
| “Set up Wi-Fi” fails | The display itself must be in the **Wi-Fi** (not only LAN), otherwise it knows no Wi-Fi password |
