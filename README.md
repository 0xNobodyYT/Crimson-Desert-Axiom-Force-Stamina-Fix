# Crimson Desert Axiom Force Stamina Fix

BAT-only preset installers for Axiom Force stamina on the current Crimson Desert build.

Current stock on this build:

- `100 / 100`

Included presets:

- `25 / 25` preset
  - actual stored values on this build: `24.009 / 23.98`
- `50 / 50` preset
  - actual stored values on this build: `48.931 / 48.88`

BAT preset folders:

- one install BAT
- one uninstall BAT
- `README.txt`

JSON Mod Manager preset folders:

- `json-preset-25-25`
- `json-preset-50-50`

These patch only 2 guarded offsets inside `gamedata/skill.pabgb`:

- `Skill_Rope_AirPull`
- `Skill_Rope_AirSwing`

Important:

- Close Crimson Desert before running the BAT files.
- These are BAT-only packages. No EXE and no DLL are required.
- These presets replace the full compressed `skill.pabgb` entry inside `0008\0.paz` for this game build.
- That means they can overwrite other mods that also live inside `skill.pabgb`.
- The JSON Mod Manager presets are the safer/smaller format when you want manager-based installs instead of BAT-based whole-entry replacement.
