# Getting Started

## Requirements

Install these mods alongside VS: Electronic Warfare:

- **CC:Tweaked** 1.113.1 or newer
- **Valkyrien Skies** 2.3.0-beta.5 or newer
- **Distant Horizons** (optional — improves long-range radar performance)

## Installation

1. Build the mod jar or download a release.
2. Place `vs_electronic_warfare-<version>.jar` in your Forge `mods` folder.
3. Launch Minecraft and verify all required mods load without errors.

## First Use

1. Place a **Radar** block in the world.
2. Connect a **ComputerCraft computer** or **turtle** next to it.
3. Run `peripheral.find("vs_ew_radar")` in the CC terminal to confirm the radar is detected.
4. Call `radar.scan()` to perform a radar sweep.

## Notes

- The radar requires **line of sight** to detect targets.
- The default maximum scan radius is **2048 blocks**, configurable on the server.
- Radar scans execute on the server main thread — avoid extremely frequent calls.
