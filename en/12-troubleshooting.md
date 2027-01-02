# 12. Troubleshooting

[← Overview](README.md) · [Deutsch](../de/12-fehlerbehebung.md)

| Problem | Solution |
|---|---|
| The tool does not find the display | Display and PC in the same network? In the **Device management** enter the IP address directly with **New …**. The IP is shown on the display under Settings → **Info**. |
| “Not connected” | **Connect** with user `admin` and the password of the display. |
| The tool asks for the password at every connection | When connecting, tick “Remember password (encrypted for this Windows user)”. Stored logins are listed in the device management (column *Login*). |
| Password of the display forgotten | Whoever set up the display can reset the admin password (see the technical reference, section *Installation*). |
| Display: “Login rejected (code …)” | The Miniserver rejects user/password. The display needs the **password** of the Loxone user, not the access code. The user needs the right for app/visualization. |
| Display: “the Miniserver still blocks the display … min” | Too many failed logins. Correct the login and wait until the block ends. |
| Tile shows “?” / “not in visualization” | Enable the block for the visualization in Loxone Config and save to the Miniserver. |
| Old version after an update | Check the version under Settings → **Info**, run the update again ([Software update](10-software-update.md)). |
| Config tool: “The update server cannot be reached” | Does the PC have internet? A firewall or a company network can block `github.com`. The tool works without the update too. |
| Config tool: “The tool may not write to its folder” | The file is e.g. in *Program Files*. Move it to a folder of your own (e.g. *Documents*) or load the new version from the [download page](../../../releases/tag/aktuell). |
| Config tool: “The downloaded file is incomplete or changed” | Nothing was installed. Try again later – a new version may just have been published. |
| Config tool has no menu **Help** | The version is older than 0.125: download it once by hand ([Software update](10-software-update.md)). |
| SSH: “Key has changed” | Only confirm if the display was reinstalled. Otherwise another device may be at this IP. |
| Display not reachable after changing the IP address | On the display Settings → **Network** → **IP settings …** → **Automatic (DHCP)** or correct the values ([Settings](09-display-settings.md#network)). |
| No Wi-Fi after a reinstallation | On the display “Set up network” → connect the Wi-Fi again. |
| Calendar: “Calendar cannot be read” | Test the link in the config tool with **Check**. For Google use the *secret address* (iCal), not the public address of a private calendar. |

## Nuki, Shelly, Miniserver

| Problem | Solution |
|---|---|
| Nuki not found / does not pair | Closer to the display, press the button of the lock 5 s and pair right away – see [Nuki](06-nuki.md) |
| Nuki tile “offline” | Bluetooth range; check the signal strength in the window **i** |
| Shelly BLU shows no values | Press the button of the device; for encrypted devices check the key – see [Shelly](07-shelly.md) |
| Shelly plug not reachable | Check the fixed address, **Test connection** |
| Older Shelly device (Gen1) not found | Bring it into the Wi-Fi with the Shelly app first, then **Search in the Wi-Fi** – see [Shelly](07-shelly.md#older-shelly-devices-gen1) |
| Shelly light only switches on/off | Connect the SMART actuator directly to output `AQ` of the light controller – see [Shelly](07-shelly.md#controlling-light-devices-from-the-miniserver) |
| Presence sensor detects at the wrong place | **Zones and sensor settings …**: check the mounting height, **Calibrate tilt**, compare the zones with the red dots – see [Shelly](07-shelly.md#presence-sensor-presence-gen4) |
| The Miniserver gets no values | Fixed IP of the display, address of the peer and own ID of the Miniserver in Loxone Config; with encryption the same password – see [Miniserver](05-modbus.md) |
| Something missing in Loxone Config after “Display in the Miniserver program” | Load the project **from the Miniserver**, not the old file on the PC |

## PLC

| Problem | Solution |
|---|---|
| "Transfer to the display" does not work | The editor names the reason and marks the block, e.g. a receiver without a sender or a loop without feedback. Fix it first, then transfer again. |
| "The PLC is connected with another config tool" | Another PC has the LiveView open. End it there or wait 30 s. For watching only, use the observer access (menu PLC). |
| The display shows "PLC does not answer" | With paired displays: is the master switched on and in the network? Otherwise restart the display. |
| The display shows "PLC overloaded" | The logic takes longer than one cycle. Raise the cycle time in the editor (e.g. 100 ms) or simplify the logic. |
| A schedule does not switch | The display needs the correct time (internet or time server). Without the time the schedule does not switch. |
| A PLC tile is missing in the block list | Tick "Show on the display" in the gear window of the block and transfer the logic. |
| Values do not arrive or the encryption does not work | In the tool open *Display → Maintenance → Diagnosis (logs)*, tab **Intercommunication**, and press **Start**. The monitor shows every packet with its content and, for dropped packets, the reason (e.g. “password does not fit”, wrong seed). Bluetooth devices and Modbus have their own monitors. **Save …** stores it as JSON, **Load …** shows it again. |
| The Miniserver can no longer switch a device | The PLC switches this device, so it is locked for the Miniserver. Remove the output from the logic. |

More technical cases (graphics, logs, installation via SSH) are handled by support or the technical reference for
developers.
