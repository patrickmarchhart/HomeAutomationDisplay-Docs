# 11. Backup and restore

[← Overview](README.md) · [Deutsch](../de/11-sichern-wiederherstellen.md)

Backups are made in the **Device management** (button next to the magnifier).

![Device management](img/tool_device_manager.png)

## Back up

1. Select the display in the list.
2. Click **Back up …** and choose:

![Back up](img/tool_backup_choice.png)

- **Complete backup of the display (recommended):** everything the display needs, including passwords and keys
  (e.g. paired Nuki locks) and the [PLC](15-plc.md): logic, retained values, changed switching times, paired
  displays and, if you want, the statistics. The file (`.hdbackup`) is encrypted with a **password of your choice** – without it the
  file cannot be opened any more, so keep it safe. Needs a connection to the display.
- **Only pages and settings:** a JSON file without passwords – good for passing on or as a template for a second
  display. Works without a display, too.

## Restore

1. Select the display, click **Restore …** and choose the file.
2. The tool recognises whether it is a backup or a JSON file.
   - Backup: enter the password of the backup; the display takes over everything and restarts the app.
   - JSON: replaces the configuration of the chosen device in the tool; then **Transfer to display**.

## Replacing a display

1. Make a **complete backup** of the old display.
2. Install and connect the new display.
3. **Restore …** this backup on the new display.
