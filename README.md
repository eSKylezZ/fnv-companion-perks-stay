# Companion Perks Stay - (ESPless with TTW Support)

Keeps companion perks active permanently once you've recruited them, even after dismissal. No plugin (`.esp`/`.esm`) required. Works for both *Fallout: New Vegas* and *Tale of Two Wastelands* (TTW).

## Requirements

* [xNVSE](https://www.nexusmods.com/newvegas/mods/67883) (v6.1.0 or newer)
* [JIP LN NVSE Plugin](https://www.nexusmods.com/newvegas/mods/58277) (v56.00 or newer)
* [JohnnyGuitar NVSE](https://www.nexusmods.com/newvegas/mods/66927) (v4.00 or newer)

### Optional
* [MCM Extender](https://www.nexusmods.com/newvegas/mods/93642) (recommended, for changing settings in game; without it, edit the INI)
* [B42 Notify](https://www.nexusmods.com/newvegas/mods/80085) (for corner message popups)
* [Tale of Two Wastelands](https://taleoftwowastelands.com/) (required for Fallout 3 companion support)

---

## Installation

### Option 1: NexusMods

1. Go to the [NexusMods page](https://www.nexusmods.com/newvegas/mods/98382) and download the mod.
2. **Mod Manager (Recommended):** Install the ZIP archive using Mod Organizer 2 or Vortex, then enable the mod. (No load order sorting is necessary as there is no plugin file.)
3. **Manual:** Extract the contents of the archive directly into your Fallout New Vegas `Data` folder.

### Option 2: Download as ZIP from GitHub

1. Click the green **Code** button at the top of this repository and select **Download ZIP**.
2. **Mod Manager (Recommended):** Install the downloaded ZIP archive using Mod Organizer 2 or Vortex, then enable the mod. (No load order sorting is necessary as there is no plugin file.)
3. **Manual:** Extract the contents of the archive directly into your Fallout New Vegas `Data` folder.

---

## Settings

With [MCM Extender](https://www.nexusmods.com/newvegas/mods/93642) installed, change these in game from the Mod Configuration Menu. Otherwise, edit `config/CompanionPerksStay.ini`:

```ini
[Settings]
; Show corner notifications when a perk is retained (1 = on, 0 = off)
bShowNotifications = 1

; Check interval in frames (60 frames is roughly 1 second at 60 FPS). Applied when a save is loaded.
iCheckInterval = 60

[Testing]
; Testing only: marks every perk as earned, strips them, then prints PASS/FAIL. Do not save afterwards.
bTestMode = 0
```

---

## Compatibility

* Fully compatible with **Tale of Two Wastelands (TTW)** and all official DLCs.
* Compatible with all companion command and overhaul mods (e.g., *JIP Companions Command & Control*).
* Can be installed or uninstalled mid-playthrough. Perks already retained stay on your character after uninstalling.

---

## Credits

* [xNVSE Team](https://www.nexusmods.com/newvegas/mods/67883)
* [jazzisparis](https://www.nexusmods.com/newvegas/mods/58277) (JIP LN NVSE)
* [carxt](https://www.nexusmods.com/newvegas/mods/66927) (JohnnyGuitar NVSE)
* [The TTW Team](https://taleoftwowastelands.com/) (Tale of Two Wastelands)
* [Xilandro](https://www.nexusmods.com/newvegas/mods/80085) (B42 Notify template support)
