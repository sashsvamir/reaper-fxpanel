# FXPanel — install through ReaPack, script version

The simplest way to install FXPanel is to download one file — see [README](README.md#install).
This page is for those who prefer ReaPack or need the older script version.



## Native version through ReaPack

**1. Install ReaPack** (if you don't have it) — [download](https://reapack.com) · [installation guide](https://reapack.com/user-guide#installation).

**2. Add FXPanel repository** — Extensions → ReaPack → Import repositories → paste this URL:
```
https://raw.githubusercontent.com/sashsvamir/reaper-fxpanel/main/index.xml
```

**3. Install FXPanel** — Extensions → ReaPack → Browse packages → search for **FXPanel** → right-click **FXPanel for Reaper** (type: Extension) → Install → Apply → restart REAPER.

**4. Open the panel** — Actions → Show action list → search for **FXPanel: Show/hide panel** → double-click to run.

Updates then come through ReaPack: the update icon in the panel starts the synchronization; restart REAPER when it finishes.



## Script version (Lua)

The older ReaScript version of the same panel — for Linux, or if you already use it. It needs the **ReaImGui** extension and shares buttons, settings and the supporter license with the native version, so you can switch at any time.

**1.** Install ReaPack and add the FXPanel repository (steps 1 and 2 above).

**2. Install ReaImGui** — Extensions → ReaPack → Browse packages → search for **ReaImGui** → Install → restart REAPER.

**3. Install the script** — Extensions → ReaPack → Browse packages → search for **FXPanel** → install **FXPanel for Reaper (script version)** → Apply.

**4. Open the panel** — Actions → Show action list → search for **FXPanel** → run the script **FXPanel.lua**.

After an update of the script version, reopen the panel instead of restarting REAPER.
