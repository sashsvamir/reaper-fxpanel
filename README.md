# FXPanel for Reaper

![FXPanel cover](fx-panel-cover.jpg)

A quick-access floating panel for adding your favorite FX to tracks in REAPER —
drag-and-drop layout, per-button images, and a built-in FX browser.


## Preview

![FXPanel window](window_preview.png)


## Features

#### Launch from any toolbar button or keyboard shortcut:

![Launch the panel from any toolbar button or keyboard shortcut](gif/Timeline%20-%201%20open%20panel.gif)

<br>


#### Add your favorite plugins to the panel — effects, synths, anything you reach for:

Attach a custom image to each button (JPEG/PNG supported), or choose from built-in icons.

![Add plugins with custom images or built-in icons](gif/Timeline%20-%202%20create%20btn.gif)

<br>


#### Drop any plugin onto the active track — click or drag, whichever feels faster:

![Drop any plugin onto the active track](gif/Timeline%20-%203%20add%20to%20track.gif)

<br>


#### Add text labels for section headers or quick notes:

![Add text labels](gif/Timeline%20-%204%20create%20text.gif)

<br>


#### Resize buttons to fit your workflow:

![Resize buttons](gif/Timeline%20-%206%20resize%20btns.gif)

<br>


#### Select, reorder, and scroll freely — horizontal and vertical:

![Select and move elements](gif/Timeline%20-%207%20select%20%26%20move.gif)

<br>


#### Customize background, button, and text colors to match your setup:

![Color customization](gif/Timeline%20-%208%20color.gif)

<br>


## Requirements

- **REAPER 7+**
- **macOS 11+** (Apple silicon and Intel) or **Windows 10/11 (64-bit)**

Nothing else is needed: FXPanel is a single extension file.


## Install

**1. Download the file for your system:**

- macOS — [reaper_fxpanel.dylib](https://github.com/sashsvamir/reaper-fxpanel/releases/latest/download/reaper_fxpanel.dylib)
- Windows — [reaper_fxpanel-x64.dll](https://github.com/sashsvamir/reaper-fxpanel/releases/latest/download/reaper_fxpanel-x64.dll)

**2. Put it into REAPER's `UserPlugins` folder:**

- In REAPER, open Options → Show REAPER resource path in explorer/finder
- Open the `UserPlugins` folder and drop the file there

**3. Restart REAPER and open the panel:**

- Actions → Show action list → search for **FXPanel: Show/hide panel** → double-click to run
- Optionally assign a keyboard shortcut or add it to a toolbar (right-click a toolbar button → Customize toolbar)


### Notes

- The Windows build is brand new — if something is off, please report it in the [forum thread](https://forum.cockos.com/showthread.php?p=2948561).
- Prefer ReaPack, or need the older script version (Linux)? See [INSTALL_REAPACK.md](INSTALL_REAPACK.md).


## Updates

FXPanel checks for a new version once a day by asking GitHub for the number of the latest release of this repository — nothing about you or your setup is sent. When an update is out, an update icon (two circular arrows) appears in the panel's menu bar next to the ♥: click it for the download link — replace the file in `UserPlugins` with the new one and restart REAPER. (Installed through ReaPack? The same icon updates it in one click.)


## Usage statistics

Once per REAPER session, when the panel opens, FXPanel sends one small request to [GoatCounter](https://www.goatcounter.com): FXPanel version, REAPER version, operating system and whether a supporter license is active. No IDs, cookies, plugin names or personal data are sent; GoatCounter uses the request's IP only to determine the country and does not store it. You can turn this off in **Menu → Settings → Help improve FXPanel**.


## Support

This panel is free. If it saves you time, you can support development on
[Gumroad](https://9938631577640.gumroad.com/l/gkkgxj?utm_source=github&utm_medium=readme).

Discussion and feedback: [REAPER forum thread](https://forum.cockos.com/showthread.php?p=2948561#post2948561).
