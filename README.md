# Companion Perks Stay - (ESPless with TTW Support)

Keeps companion perks active permanently once you've recruited them, even after dismissal. No plugin (`.esp`/`.esm`) required. Works for both *Fallout: New Vegas* and *Tale of Two Wastelands* (TTW).

## Requirements

* [xNVSE](https://www.nexusmods.com/newvegas/mods/67883) (v6.3.0 or newer)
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

### Option 2: GitHub

1. Download the mod's ZIP from the [Releases page](https://github.com/eSKylezZ/fnv-companion-perks-stay/releases), if one is available there, and install it the same way as above.
2. Avoid the green **Code > Download ZIP** button. It puts everything inside an extra folder, so mod managers and manual installs will not find the files.

### Updating from 1.x

* Install over the old version and replace all files. No clean save is needed.
* If Raul's Regular and Full Maintenance had stacked, this is repaired when you load your save.
* Replacing the INI resets your settings to the defaults.
* Version 2.0 needs xNVSE 6.3.0 or newer.

---

## Supported Companions (30 tracked perks)

### Fallout: New Vegas

* **Boone** — *Spotter*
* **Cass** — *Whiskey Rose* / *Calm Heart* / *Hand of Vengeance*
* **Arcade** — *Better Healing*
* **Veronica** — *Scribe Assistant* / *Bonds of Steel* / *Causeless Rebel*
* **Rex** — *Search and Mark*
* **ED-E (Base & Upgraded)** — *Enhanced Sensors* *(Tracks all 3 upgrade forms: EDE 1Ref/2Ref/3Ref)*
* **Lily** — *Stealth Girl*
* **Raul** — *Regular Maintenance* / *Full Maintenance* / *Old Vaquero* *(Full Maintenance correctly replaces Regular Maintenance)*

### Official DLCs

* **Dean Domino** — *Unclean Living* (Dead Money)
* **Dog/God** — *In My Footsteps* (Dead Money)
* **Christine** — *Signal Interference* (Dead Money)
* **Joshua Graham** — *Way of the Canaanite* (Honest Hearts)
* **Waking Cloud** — *Quiet As The Waters* (Honest Hearts)
* **Follows-Chalk** — *Well-Stacked Cairns* (Honest Hearts)
* **ED-E (Lonesome Road)** — *Camarader-E* / *Enhanced Sensors* (Lonesome Road)

### Tale of Two Wastelands (Fallout 3)

* **Dogmeat** — *Man's Best Friend*
* **Charon** — *The Contract*
* **Fawkes** — *Over-Compensation*
* **Jericho** — *Scrappy Survivor*
* **Clover** — *Get Lucky*
* **Star Paladin Cross** — *Second Skin*
* **Sergeant RL-3** — *Drill Sergeant*
* **Butch DeLoria** — *Tunnel Snakes Rule*

Mod companions are supported too, see below.

---

## Settings

With [MCM Extender](https://www.nexusmods.com/newvegas/mods/93642) installed, change these in game from the Mod Configuration Menu. Otherwise, edit `config/CompanionPerksStay.ini`:

```ini
[Settings]
; Show corner notifications when a perk is retained (1 = on, 0 = off)
bShowNotifications = 1

; Check interval in frames (60 frames is roughly 1 second at 60 FPS). Applied when a save is loaded.
iCheckInterval = 60

; Also keep perks from mod companions (1 = on, 0 = off)
bModCompanions = 1

[Retain]
; Which companions' perks to keep (1 = keep, 0 = normal game behaviour). One line per companion.
Boone = 1
; ...

[Exclude]
; Mod companion perks that should not be kept, by in-game perk name
; Silver Tongue = 1

[AlwaysKeep]
; Perks to give back whenever they are removed, for mod companions that are not detected.
; Do not list a perk that gets replaced by an upgrade.
; The Dog Trick = 1

[Cheats]
; Once you earn one of a companion's quest perks, also unlock the one from the other path
bUnlockBothPaths = 0

[Testing]
; Testing only: marks every perk as earned, strips them, then prints PASS/FAIL. Do not save afterwards.
bTestMode = 0
```

### Choosing which perks to keep

Every companion has an on/off switch in the MCM, all on by default. With a switch off, that perk goes when the companion leaves, as in the normal game. Quest perks such as Old Vaquero and Bonds of Steel have no switch, because the game never removes them.

### Mod companions

Perks from mod companions are kept automatically. If a perk is removed as a companion leaves or dies, it is given back. This relies on the companion using the game's normal teammate system. For exceptions, use the `[Exclude]` and `[AlwaysKeep]` lists in the INI, by perk name.

Each mod companion perk is added to the **Perks: Mods** page in the MCM when you recruit them, labelled with the mod it came from, so you can switch it off before they leave. Companions you had already recruited before installing this mod are added when they leave. More pages appear as the list grows, up to 168 perks, and your choices are stored in the save.

### Tested mod companions

Mod companions are detected as you play, so there is no fixed list. These 62 perks from 26 mods were checked in game by simulating each companion being hired and dismissed, using the real companion and perk from each mod. Their own dialogue was not played through.

* **A World of Pain (Fallout 3)**: The Warden, Vonda
* **Antagonizer Companion**: Tanya Christoff
* **Bad Mothafucka**: Bad Mothafucka
* **Beyond Boulder Dome**: Deadpan, Emaciated Cat
* **Coral Fang - RAIDER Companion Mod**: Harli
* **Cure For The Twitch - FIEND Companion Mod**: Twitch
* **Delilah - Mojave MD**: Delilah
* **Eliza**: Eliza
* **Fallout: New California**: ALPHA, B-6-RK
* **Into The Deep**: Coco
* **Moira Companion**: Moira Brown
* **New Vegas Bounties III**: Cooper, Ford
* **New Vegas Uncut 6 - If It Wasn't For Betsy**: Betsy
* **Russell**: Russell
* **Sev's Booze & Whores - RAIDER Quest Mod**: Roxy
* **Sunny Smiles Companion**: Cheyenne, Sunny Smiles
* **Tales of New Reno - Episode One**: Emma, Vincenzo
* **Tales of New Reno - Episode Two**: Buddy, Declan, Luke, Olivia, Paladin Lucifer
* **Tales of New Reno - Episode Zero**: Andrea Brunton, Anne Potts, Ava Johnson, Brianna Potts, Darry Potts, Doug, Silas
* **The Depths of Depravity**: Charlie
* **The Frontier**: America, Donovan, Injured Woman, Lot, Scrapz, Skitters, The Hanged Man, Wrench
* **The North Road Remastered**: Todd
* **Three Men - Three Quests**: Mike's Outcast
* **Vulpes Inculta Companion**: Vulpes Inculta
* **We Want More (WWM)**: Andrew, Doctor Schweitzer, Douglas, Gary Le, Lee, Mister Handy, Phil, Rizzo, Ryder, Stephen, T.I.M.
* **Willow**: Willow

---

## Compatibility

* Fully compatible with **Tale of Two Wastelands (TTW)** and all official DLCs.
* Compatible with companion mods that use the game's normal teammate system, and with *JIP Companions Command & Control*.
* Should work with perk overhauls. Results may differ if an overhaul replaces the companion perks themselves.
* Can be installed or uninstalled mid-playthrough. Perks already retained stay on your character after uninstalling.

---

## Known Limits

* Mod companions you had already hired before installing are only added to the menu once they leave. Their perk is still kept.
* Up to 168 mod companion perks get a menu switch. Any beyond that are still kept.
* Keeping a mod companion's perk after they die is built in, but has not been confirmed in game yet.
* A mod companion that does not use the game's normal teammate system will not be detected. Add its perk to `[AlwaysKeep]` in the INI.

---

## Uninstalling

Disable or delete the mod. Perks you have already retained stay on your character. A few small tracking variables also stay in the save, and do nothing without the mod.

---

## Credits

* [xNVSE Team](https://www.nexusmods.com/newvegas/mods/67883)
* [jazzisparis](https://www.nexusmods.com/newvegas/mods/58277) (JIP LN NVSE)
* [carxt](https://www.nexusmods.com/newvegas/mods/66927) (JohnnyGuitar NVSE)
* [The TTW Team](https://taleoftwowastelands.com/) (Tale of Two Wastelands)
* [Xilandro](https://www.nexusmods.com/newvegas/mods/80085) (B42 Notify template support)
