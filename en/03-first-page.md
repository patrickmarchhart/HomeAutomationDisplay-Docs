# 3. Connecting the Miniserver and the first page

[← Overview](README.md) · [Deutsch](../de/03-erste-seite.md)

**Time:** 10 minutes · **You need:** a connected display ([step 2](02-device-management.md)), access to Loxone
Config.

## 1. Preparation in Loxone Config

1. Create a **separate user** for the display (e.g. `display`) and allow it only the blocks the display should
   operate.
2. Enable these blocks for the **visualization** – otherwise the display does not know them.
3. Save to the Miniserver.

## 2. Enter the Miniserver

![Main window](img/tool_main.png)

1. In the config tool open the tab **Settings** on the right.
2. Enter the address of the Miniserver (IP or name), user and **password**.
   Important: the **password** of the Loxone user, not its access code for keypad/Code Touch.
3. **Transfer to display** (green button at the top right).

*What you see now:* after a few seconds the display shows a **green dot** at the top right – it is connected to the
Miniserver. A red dot or a red note: check the login ([Troubleshooting](12-troubleshooting.md)).

The Miniserver can also be entered right on the display: Settings → **Access** → Miniserver → **Change …** → “Test and save”.

## 3. Load the blocks

**Load from display** (arrow down next to “Connect”). Now **Loxone blocks** on the left lists everything the display
can operate – sorted by room or category, with a search field.

## 4. First tile

1. Click a block on the left and **drag** it onto the page on the right.
2. Drag more blocks onto it.
3. **Transfer to display**.

![Page on the display](img/display_page.png)

Done! Which blocks exist and what their tiles look like: [Supported blocks](13-blocks.md).
Designing pages further: [Designing pages](04-designing-pages.md).

## Finally

- Check the time zone: on the display Settings → **Time**.
- Settings on the display: **gear** at the top right, see [Settings on the display](09-display-settings.md).
- Back up the configuration: [Backup and restore](11-backup-restore.md).
