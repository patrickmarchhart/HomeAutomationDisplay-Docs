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
| SSH: “Key has changed” | Only confirm if the display was reinstalled. Otherwise another device may be at this IP. |
| Display not reachable after changing the IP address | On the display Settings → **Network** → **IP settings …** → **Automatic (DHCP)** or correct the values ([Settings](09-display-settings.md#network)). |
| No Wi-Fi after a reinstallation | On the display “Set up network” → connect the Wi-Fi again. |
| Calendar: “Calendar cannot be read” | Test the link in the config tool with **Check**. For Google use the *secret address* (iCal), not the public address of a private calendar. |

## Nuki, Shelly, Modbus

| Problem | Solution |
|---|---|
| Nuki not found / does not pair | Closer to the display, press the button of the lock 5 s and pair right away – see [Nuki](06-nuki.md) |
| Nuki tile “offline” | Bluetooth range; check the signal strength in the window **i** |
| Shelly BLU shows no values | Press the button of the device; for encrypted devices check the key – see [Shelly](07-shelly.md) |
| Shelly plug not reachable | Check the fixed address, **Test connection** |
| Presence sensor detects at the wrong place | **Zones and sensor settings …**: check the mounting height, **Calibrate tilt**, compare the zones with the red dots – see [Shelly](07-shelly.md#presence-sensor-presence-gen4) |
| The Miniserver gets no Modbus values | Fixed IP of the display, address of the Modbus server in Loxone Config, port 502 – see [Modbus](05-modbus.md) |
| Something missing in Loxone Config after “Modbus in the Miniserver program” | Load the project **from the Miniserver**, not the old file on the PC |

More technical cases (graphics, logs, installation via SSH) are handled by support or the technical reference for
developers.
