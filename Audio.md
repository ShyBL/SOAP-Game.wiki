# Audio

## Location

- `Assets/Game/Scripts/Audio/`
- `Assets/Game/Scripts/ArisiaAudioMixer.mixer`
- Audio project settings
- Audio assets under `Assets/Game/Art/` or other asset folders

## Responsibilities

The audio layer controls:

- Master, music, effects, and voice buses
- Sound playback
- Mixer parameters
- Volume settings
- Audio event responses
- Scene-specific audio state

## Mixer

`ArisiaAudioMixer.mixer` is the project’s named Unity audio mixer. Exposed mixer parameters should correspond to controlled settings fields.

## Settings Integration

`SettingsManager.cs` should update mixer parameters or audio listener settings through serialized mixer and volume references.