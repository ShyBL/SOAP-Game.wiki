# Project Structure

## Repository Root

| Path | Purpose |
|---|---|
| `Assets/` | Scenes, scripts, prefabs, art, audio, UI, and game configuration |
| `Packages/` | Unity Package Manager manifest and resolved package versions |
| `ProjectSettings/` | Unity editor, rendering, input, physics, and build settings |
| `.plastic/` | Unity Plastic SCM metadata |
| `.gitattributes` | Git line-ending and repository file attributes |
| `.vsconfig` | Visual Studio component configuration |
| `ignore.conf` | Repository-specific ignore configuration |

## Gameplay Structure

- `Assets/Game/Scripts/` — primary gameplay scripts
- `Assets/Game/Scripts/Combat/` — combat behavior
- `Assets/Game/Scripts/Inventory/` — inventory behavior
- `Assets/Game/Scripts/Map/` — map behavior
- `Assets/Game/Scripts/Quest/` — quest behavior
- `Assets/Game/Scripts/Save/` — save behavior
- `Assets/Game/Scripts/SceneLoading/` — scene transitions
- `Assets/Game/Scripts/Audio/` — audio behavior
- `Assets/Game/SO/` — authored game data

## SOAP Structure

`Assets/SOAP/` contains reusable state, event, collision, save, text, and variable utilities.

Key areas include:

- `Events/` — event assets and channel behavior
- `Global Variables/` — shared runtime variables
- `Saved Variables/` — variables intended to participate in saving
- `Quest/` — SOAP quest assets
- `Utility/` — framework support utilities
- `Editor/` — custom Unity editor integration
- `Samples/` — framework examples