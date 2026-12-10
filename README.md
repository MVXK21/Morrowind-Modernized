# Morrowind Modernized

![Morrowind Modernized](images/cover.png)

A Wabbajack modlist for **The Elder Scrolls III: Morrowind** on **OpenMW 0.51**. This list radically overhauls and expands Morrowind. It includes a complete graphical overhaul, countless gameplay modernizations, a new map with all visible locations, marking, custom destination tracking, location search and optional fast travel, vast new lands including Tamriel Rebuilt, Project Cyrodiil, and Skyrim Home of the Nords, innumerable new and expanded quests, a personal journal that you can actually write in, an optional item spawner, an optional mod that turns every npc in the game into a real (llm-based) conversation partner and potential follower, and countless other improvements and additions. This is Morrowind fit for 2027. You get about 2,000 mods, set up and ready to play from one installer.

It's built on [**Nerevar Moon and Star (NEMAS)**](https://www.nexusmods.com/morrowind/mods/58569) by **StingDR**, used with credit. Nearly all of the work of choosing, patching and ordering these mods is theirs. Please endorse NEMAS.

## What's different from NEMAS

- **Kept:** NEMAS's graphics, new lands (Tamriel Rebuilt, Project Cyrodiil, Skyrim: Home of the Nords and more), quests and UI. Also kept: tougher enemies, crime and economy mods, service refusals, Sun's Dusk survival, Hidden Traps, the disease and blight mods, and Vampire Masquerade.
- **Removed:** mods that restrict core systems, such as limits on reading owned books, limits on spells and levitation, fatigue and wear penalties, and the harvesting tool requirement.
- **Combat:** combat is based on Better Balanced Combat and Shields Up, replacing N'Garde. A generated patch keeps BBC's weapon stats while the enemy mods keep their creature stats.
- **Added:** Distant Landscapes of Tamriel, the NGLA Map and Tracking Overhaul, Liberate Spell, and Magical Mainland Homes. There's also Living Morrowind (optional AI conversations with NPCs) and ItemSpawner (an optional roleplay tool; use it or ignore it).
- **8 GB GPUs:** textures above 2048 px are downscaled to 2048 at install time, and the list ships with VRAM-friendly settings.
- **Simpler install:** OpenMW 0.51 comes bundled, with NEMAS's shader edits already applied. You don't install OpenMW or swap any files by hand.

## Requirements

- **Morrowind with Tribunal and Bloodmoon** (Steam or GOG). Launch it once through its own launcher so Windows registers it.
- **[Wabbajack](https://www.wabbajack.org/)**, the latest version.
- **A Nexus Mods account.** With **Nexus Premium**, every download is automatic. Without it, Wabbajack opens each file's download page and you click every download yourself; there are about 2,000 of them.
- **Disk space:** about **65 GB** for downloads plus about **115 GB** for the install. An SSD is strongly recommended.
- **Hardware:** an 8 GB GPU is the target. 16 GB of RAM is recommended.

## Install

1. Download `Morrowind-Modernized.wabbajack` from the [latest release](../../releases/latest).
2. Open Wabbajack and choose **Install from disk**, then select the `.wabbajack` file.
3. Pick an **install folder** and a **downloads folder**.
   - Use a short path such as `C:\Modlists\Morrowind Modernized`.
   - Don't install inside `Program Files`, your Morrowind folder, or a OneDrive or other synced folder.
4. Click **Install**, then log in to Nexus when prompted. The first install takes a while.

## Play

1. Open `ModOrganizer.exe` in your install folder.
2. In the dropdown at the top right, pick **Morrowind Modernized** and click **Run**.
3. **The first load is slow.** OpenMW reads everything once; the main menu can take several minutes, and the first area you enter can stutter briefly. Later launches are much faster.

Always start the game through MO2 (Mod Organizer 2). Running `openmw.exe` directly skips the mods.

### Optional tools in the MO2 dropdown

- **Build Navigation Mesh (optional, one-time):** pre-builds NPC pathfinding data, which reduces stutter when entering new areas. It takes a long time but only has to run once.
- **OpenMW Launcher (settings only):** for graphics and game settings. Don't use it to change the data or content (plugin) list, because MO2 manages those.
- **Explore Virtual Folder:** browse the combined data files.

### Living Morrowind (optional AI conversations)

Living Morrowind lets you talk with NPCs using an AI model. It runs in its own window, outside MO2, and needs your own API key; none is included.

1. Get a free Google Gemini key at [Google AI Studio](https://aistudio.google.com/). An OpenRouter key also works.
2. **Before starting the game**, double-click `Start Living Morrowind.bat` in your install folder. The first time, paste your key when it asks and press Enter. If using an openrouter key, it will then ask you for your preferred model. Type the model ID and press Enter. It remembers your model and key after that. For easiest use, create a desktop shortcut for start living morrowind.bat. Going forward, just double click the shortcut before launching the game.
3. Leave that window open, then start the game from MO2 as usual. Living Morrowind connects to the game on its own.
4. In game, open the normal dialogue menu, click the **\* Chat \*** topic, type, and press Enter.

Your key stays on your PC. The launcher uses the Python bundled in `Tools`, so you don't need to install Python. See `mods\Living Morrowind 1.3.0\README.txt` for details. That README describes a separate setup, so ignore its "double-click Start Living Morrowind.py" step and use the `.bat` instead.

## Performance tips

- If frame rates drop outdoors, lower the **view distance** or turn off **distant terrain detail** in the OpenMW Launcher's graphics settings.
- Shadows and post-processing cost the most performance.
- Running **Build Navigation Mesh** once reduces loading stutter.

## FAQ

**Can I use my NEMAS save?** No. The plugin list is different, so start a new game.

**Can I add or remove mods?** Yes, it's a normal MO2 setup. Check the plugin order on the Plugins tab afterwards, and expect to fix conflicts yourself. Removing mods mid-playthrough can break saves.

**Wabbajack says a file is missing or failed to download.** Nexus files sometimes get updated or removed. Open an issue here with the file name, and the list will be updated.

## Credits

- **StingDR** and **[Nerevar Moon and Star (NEMAS)](https://www.nexusmods.com/morrowind/mods/58569)**, the foundation of this list. Please endorse it.
- Every mod author in the list. Wabbajack downloads each mod from its original page; please endorse the ones you enjoy.
- **[OpenMW](https://openmw.org/)** is free software under the GPLv3. This list includes an unmodified OpenMW 0.51.0 build, with shader files from the shader mods listed in the modlist. The source code is at <https://github.com/OpenMW/openmw> (tag `openmw-0.51.0`).
- **[Python](https://www.python.org/)** 3.13 (embeddable build), under the PSF License, is included to run Living Morrowind.
- **[Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer)**, the **OpenMW Player** plugin by Kezyma, and **[Wabbajack](https://www.wabbajack.org/)**.

This repository hosts only the Wabbajack installer file and this documentation. No mod files are uploaded here.
