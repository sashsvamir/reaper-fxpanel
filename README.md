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
- **ReaImGui** extension — install it first via ReaPack (step 2 below). Not needed for the [native version](#native-version-new).


## Install

**1. Install ReaPack** (if you don't have it) — [download](https://reapack.com) · [installation guide](https://reapack.com/user-guide#installation).

**2. Install ReaImGui** — in REAPER: Extensions → ReaPack → Browse packages → search for **ReaImGui** → Install → restart REAPER.

**3. Add FXPanel repository** — Extensions → ReaPack → Import repositories → paste this URL:
```
https://raw.githubusercontent.com/sashsvamir/reaper-fxpanel/main/index.xml
```

**4. Install FXPanel** — Extensions → ReaPack → Browse packages → search for **FXPanel** → Install → restart REAPER.

**5. Open the panel** — Actions → Show action list → search for **FXPanel** → double-click to run. Optionally assign a keyboard shortcut or add it to a toolbar (right-click a toolbar button → Customize toolbar).


## Native version (new)

FXPanel is now also available as a native REAPER extension with its own window — it does not need ReaImGui.

- **macOS 11+** (Apple silicon and Intel) and **Windows 10/11 (64-bit)**. The Windows build is brand new — if something is off, please report it in the [forum thread](https://forum.cockos.com/showthread.php?p=2948561).
- It uses the same buttons, settings and supporter license as the script version, so you can have both installed and switch between them.

**Install:** do steps 1 and 3 above, then Extensions → ReaPack → Browse packages → search for **FXPanel** → install **FXPanel for Reaper (native)** → restart REAPER → run the action **FXPanel: Show/hide panel**.


## Updates

FXPanel checks for a new version once a day by downloading the public package index from this repository — nothing is sent. When an update is out, an update icon (two circular arrows) appears in the panel's menu bar next to the ♥: click it to update through ReaPack, then reopen the panel.


## Usage statistics

Once per REAPER session, when the panel opens, FXPanel sends one small request to [GoatCounter](https://www.goatcounter.com): FXPanel version, REAPER version, operating system and whether a supporter license is active. No IDs, cookies, plugin names or personal data are sent; GoatCounter uses the request's IP only to determine the country and does not store it. You can turn this off in **Menu → Settings → Help improve FXPanel**.


## Support

This panel is free. If it saves you time, you can support development on
[Gumroad](https://9938631577640.gumroad.com/l/gkkgxj?utm_source=github&utm_medium=readme).

Discussion and feedback: [REAPER forum thread](https://forum.cockos.com/showthread.php?p=2948561#post2948561).
