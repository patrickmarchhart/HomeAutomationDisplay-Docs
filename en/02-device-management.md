# 2. Finding the display in the config tool – device management

[← Overview](README.md) · [Deutsch](../de/02-geraeteverwaltung.md)

**Time:** 10 minutes · **You need:** a Windows PC in the same network as the display,
`HomeAutomationDisplayConfig.exe` ([download](../../../releases/download/aktuell/HomeAutomationDisplayConfig.exe); runs without installation – just double-click it).
Later the tool reports new versions by itself ([Software update](10-software-update.md)).

## Two terms first

- **Display**: the device on the wall.
- **Device** (in the config tool): the entry for *one* display on your PC – with name, address, pages and settings.
  There is exactly one device per display. Everything is saved on the PC automatically.

## 1. Start the config tool

![Main window](img/tool_main.png)

At the top left you see:
- the **device choice** (list of all your displays) with the status circle: ● = connected, ○ = not connected;
- the **magnifier** = *Search displays …*;
- next to it the symbol of the **device management**.

The tool often finds a new display by itself and offers it.

## 2. Search for the display

Click the **magnifier**. The window *Search displays* lists every display in the network:

![Search displays](img/tool_search.png)

| Column | Meaning |
|---|---|
| Name | name of the display (“Display” on a new one) |
| Host name / serial number | unique identification (serial number in MAC notation) – also shown on the display under Settings → Info |
| IP address | address in the network |
| Version | installed software |
| Miniserver | which Miniserver it is connected to |
| Status | e.g. “in device list: Living room” = already assigned to a device |

Displays from the device management are also asked directly at their IP address – so they appear even if the automatic search gets no answer over Wi-Fi.

Not in the list? Enter the IP address at the bottom (shown on the start screen of the display) and **Check**.

## 3. Identify – which display is which?

With several displays, click a **device**. The chosen display immediately shows the **identification**: a green-orange flashing border with
name, IP address and serial number:

![Display being identified](img/display_identify.png)

- The identification stays as long as the device is selected.
- Choose another device: the identification moves to that display.
- Tapping the display ends the identification.

## 4. Assign

- **Assign to this device**: the display found belongs to the device chosen at the top (typical for the first
  display).
- **Add as new device**: creates a new entry for this display (for the second, third … display).

Then the tool asks whether it should **connect**.

## 5. Connect and first password

1. User **`admin`**, password the first time **`admin`**.
2. The tool immediately asks for a **new password** for the display. Write it down – without it nobody can change
   the display any more.
3. Tick **Remember password (encrypted for this Windows user)** so that the tool does not ask every time.

*What you see now:* the status at the top shows “Connected”, the circle is ●.

## 6. The device management

The symbol next to the magnifier (or menu *Display → Device management …*) opens the list of all displays:

![Device management](img/tool_device_manager.png)

| Column | Meaning |
|---|---|
| Name, address | **double-click** to change them (a new address ends an open connection) |
| Serial number | ID of the display in MAC notation (e.g. 00:00:4E:FF:12:34); its last 4 characters are the display ID of the [intercommunication](05-modbus.md#network-intercommunication) |
| Status | ● online / ○ offline; **bold** = connected right now; a turning circle and the bar below show that it is still being checked |
| Version | installed software; **red** = older than the version in the tool → [Software update](10-software-update.md) |
| Login | whether a password is stored |
| Last transfer | when the display last received a transfer |

The buttons on the right:

| Button | What it does |
|---|---|
| **New …** | create a new device – also without a display, e.g. to prepare pages |
| **Connect** / **Disconnect** | connection to the selected display |
| **Change login …** / **Delete login** | change or forget the stored password |
| **Back up …** / **Restore …** | see [Backup and restore](11-backup-restore.md) |
| **Update all …** | update all older displays at once |
| **Delete …** | remove the device from the tool (the display itself stays unchanged) |
| **Refresh status** | ask all displays again |

The **selected** display shows the identification here as well.

## Good to know

- **New IP address?** If the router gives the display a new address, the tool recognises it by its identification
  and takes over the new address by itself.
- **Replacing a display?** See [Backup and restore](11-backup-restore.md).
- **Several PCs?** Each PC has its own device list. Back up with “Only pages and settings” and restore on the other
  PC.

Next: [3. Connecting the Miniserver and the first page](03-first-page.md).
