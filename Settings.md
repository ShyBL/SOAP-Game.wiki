# Settings

## SettingsManager

`SettingsManager` owns the Settings panel’s audio controls.

It reads `GameData` and updates:

- Master volume
- Background volume
- Slider labels
- Audio mixer parameters
- Saved `GameData`

Every volume change calls `SaveManager.Save()`.

## Data Ownership

- `GameData` owns the live in-session volume values.
- `SaveManager` writes and restores those values in `Game.save`.
- `AudioManager` applies the live values to the mixer.
- `SettingsManager` is a view/controller for changing the values.

## Project Settings

Other engine settings are stored in `ProjectSettings/`, including:

- Audio
- Graphics
- Input
- Physics
- Quality
- Package management
- Shader Graph
- URP
- XR
- Version control