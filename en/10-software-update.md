# 10. Software update

[← Overview](README.md) · [Deutsch](../de/10-software-update.md)

The config tool always contains the matching update package for the displays. A new version of the tool therefore
brings the new display software along.

## Update one display

1. Choose the display at the top and **Connect**.
2. If the package in the tool is newer, the tool asks by itself: **Update now**.
3. Otherwise: menu **Display → Software update …** → **Check version** → **Update software (x → y)**.
4. The display shows “Update is being installed”. After 1–5 minutes it restarts with the new version and the tool
   reports “Update successful”.

## All displays at once

![Device management](img/tool_device_manager.png)

1. Open the **Device management** (button next to the magnifier).
2. The column **Version** shows which displays are older (red).
3. **Update all …** lists every reachable, older display. Tick the ones you want – they are updated one after the
   other. An error on one display does not stop the others.
   If you chose your own update file (.upd) under **Display → Software update**, **Update all …** uses that file
   (until the tool is closed); the question names file and version.

Notes:
- Do not switch the display off during the update.
- If the version is the same or older, the tool asks first (reinstallation or return to an older version).
- The installed version is shown on the display under Settings → **Info**.
- The update also brings the [PLC](15-plc.md). Your logic and the retained values stay; if the new PLC does not
  start, the display returns to the previous one by itself.
