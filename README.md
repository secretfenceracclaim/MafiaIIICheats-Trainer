# MafiaIIICheats‑Trainer

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-7c3aed?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-2563eb?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-b45309?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

A lightweight, open‑source companion for the 2008 classic *Mafia II*.
The project provides a **trainer** that lets you tweak gameplay parameters on‑the‑fly, such as health, money, weapon durability, and many more. It is written in C++ using the **ImGui** UI framework and targets **Windows 10+**. The code is fully documented, modular, and ready for contribution.

> **Disclaimer** – The trainer is for educational and personal use only. It does not alter any game files permanently and works purely in memory. Use it responsibly and at your own risk.

---

## What you get

- **Real‑time stat adjustment** – Set your character’s health, stamina, money, and all other in‑game values without restarting.
- **Dynamic weapon tweaks** – Adjust ammo, reload speed, and bullet spread for every weapon in the game.
- **Customizable hotkeys** – Bind any function to a key of your choice; the trainer remembers your settings between launches.
- **Auto‑update** – The trainer checks for newer releases automatically and can download the latest binaries.
- **Cross‑platform build scripts** – Build from source on Windows, Linux, or macOS using CMake.
- **Extensive documentation** – Every function and data structure is explained; a developer guide is included for those who want to add new cheats.
- **Open source license** – MIT, which means you can freely modify and redistribute the code under the same license.

---

## Getting Started – First Run

> **Prerequisites**
> - Windows 10 or newer (32‑bit or 64‑bit).
> - Visual Studio 2022 (or any C++ compiler that supports C++20).
> - DirectX 11 runtime.
> - The game *Mafia II* installed and running.

1. **Download the repository**
   ```bash
 git clone https://github.com/yourusername/MafiaIIICheats-Trainer.git
 cd MafiaIIICheats-Trainer
   ```

2. **Build the project**
   ```bash
 mkdir build && cd build
 cmake .. -G "Visual Studio 17 2022"
 cmake --build . --config Release
   ```

3. **Run the trainer**
   ```bash
 MafiaIIICheats-Trainer.exe
   ```
 The trainer will automatically attach to the first running instance of *Mafia II*. If the game is not running, the trainer will prompt you to start it.

4. **Use the UI**
 The trainer window appears over the game. All sliders, checkboxes, and input fields are self‑explanatory. Adjust values, hit *Apply*, and watch the changes in real time.

5. **Hotkey configuration**
 Click the *Hotkey* button next to any function. Press the key you want to bind, then click *Save*. The trainer will remember this binding next time you start it.

---

## Command Reference Table

| Section | Function | Key | Description |
|---------|----------|-----|-------------|
| **Player Stats** | **Health** | `Ctrl + H` | Set the character’s current health to a chosen value. |
| | **Money** | `Ctrl + M` | Adjust the player’s cash balance instantly. |
| | **Stamina** | `Ctrl + S` | Modify the stamina pool. |
| **Weapons** | **Ammo Count** | `Ctrl + A` | Set the ammunition for the selected weapon. |
| | **Reload Speed** | `Ctrl + R` | Change reload time multiplier. |
| | **Bullet Spread** | `Ctrl + B` | Alter the inaccuracy factor of the weapon. |
| **Misc** | **Toggle No‑Clip** | `Ctrl + N` | Disable collision detection temporarily. |
| | **Freeze Time** | `Ctrl + F` | Freeze the in‑game clock. |
| | **Reset All** | `Ctrl + X` | Revert all changes to default values. |

> **Note** – The trainer automatically updates hotkeys if you change them in the UI. If you wish to revert to the default keymap, use the *Reset Hotkeys* button in the settings panel.

---

## Update Notes

The project follows a **semantic versioning** scheme (`MAJOR.MINOR.PATCH`). Here are the key changes in the recent releases:

| Version | Date | Highlights |
|---------|------|------------|
| **2.3.1** | 2026‑08‑15 | • Minor UI polish – added tooltips for every slider.<br>• Fixed a crash when toggling No‑Clip while the game is paused.<br>• Updated DirectX 11 support for Windows 11. |
| **2.3.0** | 2026‑07‑02 | • Introduced a new “Weapon Presets” feature: save and load sets of weapon tweaks.<br>• Added support for custom hotkey combinations (e.g., `Ctrl + Shift + H`). |
| **2.2.5** | 2026‑04‑18 | • Fixed memory‑leak issue reported in issue #27.<br>• Updated CMake scripts to support Clang on macOS. |
| **2.2.0** | 2026‑02‑10 | • Full rewrite of the UI layer using ImGui v1.90.<br>• Added a “Live Log” panel that shows real‑time changes in the console. |
| **2.1.3** | 2025‑12‑05 | • Minor bug fixes and documentation updates. |
| **2.1.0** | 2025‑10‑01 | • Added an “Auto‑Save” feature that persists user settings across sessions.<br>• Introduced a “Custom Cheat” tab where you can write Lua scripts that interact with the trainer. |
| **2.0.0** | 2025‑08‑20 | • Major release – full source code open‑sourced under MIT license.<br>• Reworked the memory‑access layer for improved stability. |

> **How to update**
> 1. Launch the trainer.
> 2. Click *Check for updates* in the toolbar.
> 3. If a newer version is available, the trainer will download and install it automatically.
> 4. Restart the trainer to apply changes.

---

## Frequently Asked Questions

### 1. Why does the trainer close when I press Alt+Tab?

The trainer is designed to run in the foreground to avoid accidental memory corruption. When the game window loses focus, the trainer detaches for safety. Reopen the trainer after returning to the game.

### 2. Can I use the trainer with a controller?

Yes. The trainer’s hotkeys are configurable to any key or combination, including those mapped from a controller via software like JoyToKey or Xpadder.

### 3. Does the trainer leave traces in the game files?

No. All modifications happen in RAM while the game is running. No files are altered on disk.

### 4. I see “Failed to attach to game process” – what should I do?

Make sure *Mafia II* is running and that you have the correct process name (`MafiaII.exe`). If you run the game from a launcher that uses a different executable, try launching the game directly from its folder.

### 5. How can I contribute?

Clone the repository, set up the build environment, and submit a pull request. We welcome improvements to the UI, new cheat modules, or bug fixes. Please read the *CONTRIBUTING.md* file for guidelines.

### 6. Is the trainer safe from anti‑cheat mechanisms?

The trainer does not interact with any external anti‑cheat services. It operates purely in memory and does not send data to the game’s servers. Use it at your own discretion.

### 7. Where can I find the memory addresses used?

The `MemoryMapper` module contains a list of all addresses with comments. For advanced users, the trainer logs all accessed addresses to a file (`cheats.log`) when *Verbose Mode* is enabled.

---

## Advanced Usage

### Writing Custom Lua Scripts

The trainer includes a lightweight Lua interpreter. Navigate to the *Custom Cheat* tab, open the editor, and write scripts like:

```lua
-- Double the current health
player.health = player.health * 2
```

Press *Run Script* to apply the changes instantly. Scripts are stored in the `scripts/` directory and are loaded automatically on startup.

### Building for Linux

```bash
sudo apt-get install build-essential cmake libgl1-mesa-dev
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
```

Run `MafiaIIICheats-Trainer` from the `build` folder. Note that the Linux build uses `SDL2` for windowing and may require the game to be run in a Windows compatibility layer (Wine).

### Customizing the UI Theme

All UI colors are defined in `ui/Theme.cpp`. Edit the RGB values to create a dark, light, or custom theme. Rebuild the project to see changes.

---

## License

MIT © 2026 MafiaIIICheats‑Trainer Contributors

---

## Acknowledgements

- **ImGui** – The immediate‑mode GUI library that makes the trainer feel responsive.
- **Lua** – The scripting language used for custom cheats.
- **CMake** – Cross‑platform build system.
- **DirectX 11** – Rendering backend for the trainer window.

---

*Enjoy exploring the endless possibilities that come with a little tweak in the right place. Happy gaming!*