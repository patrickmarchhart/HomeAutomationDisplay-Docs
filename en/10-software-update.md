# 10. Software update

[← Overview](README.md) · [Deutsch](../de/10-software-update.md)

The config tool always contains the matching update package for the displays. A new version of the tool therefore
brings the new display software along.

**Order:** first the config tool, then the displays.

## Update the config tool

![Update of the config tool](img/tool_self_update.png)

When it starts, the tool looks for a new version, at most once a day. If there is one, it shows what is new in
all versions since the installed one. It is only installed if you agree:

- **Update now**: the tool downloads the new version, checks it, closes and starts again. Your displays, pages and
  settings stay.
- **Later**: the tool asks again on one of the next days.
- **Skip this version**: the tool stays quiet until the version after that.

You can look for yourself at any time with **Help → Search for updates …**. Switch the automatic search off in the same
menu with **Search for updates at start**. Without internet the tool simply works as usual.

Versions before 0.125 cannot update themselves yet. Load the new version once from the
[download page](../../../releases/tag/aktuell) and replace the old file with it.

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
