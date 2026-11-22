# Audio

## AudioManager

`AudioManager`:

- Is persistent
- Has `DefaultExecutionOrder(-99)`
- Creates an `AudioSource` for every `Sound`
- Routes sources to mixer groups
- Prevents duplicate playback
- Stops unrelated scene sounds
- Responds to scene-load events

## Sound Data

`Sound` is a serializable data class containing:

- Name
- Audio clip
- Mixer group
- Volume
- Pitch
- Loop setting
- Runtime `AudioSource`

## Scene Sound Behavior

Scene loading is mapped to named sounds:

- Loading scene: `Menu`
- `Shy` scene: `Background`

When another scene sound is playing, `AudioManager` stops it unless it matches the target sound.

## Mixer

The mixer exposes:

- `MasterVolume`
- `BackgroundVolume`

Volume values are normalized from `1–100` to decibels.