# Settings

## Location

- `Assets/Game/Scripts/SettingsManager.cs`
- `ProjectSettings/`
- Unity URP, Audio, Input, Quality, and Graphics settings

## Responsibilities

The settings system manages user preferences such as:

- Volume
- Graphics or quality level
- Resolution
- Fullscreen state
- Input bindings
- Accessibility options

## Persistence

Settings that must survive a restart should be saved outside mutable scene state, typically with Unity settings APIs or a dedicated settings file.

## Runtime Updates

Settings should update systems without restarting where possible:

- Volume updates the audio mixer.
- Quality updates render settings.
- Resolution updates the screen configuration.
- Input updates the Input System bindings.