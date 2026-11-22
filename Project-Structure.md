# Project Structure

## Repository Root

| Path | Purpose |
|---|---|
| `Assets/` | Project assets, scripts, scenes, and prefabs |
| `Packages/` | Unity package manifest and package lock |
| `ProjectSettings/` | Unity editor, graphics, physics, input, and build settings |
| `.plastic/` | Plastic SCM metadata |
| `.gitattributes` | Git attributes |
| `.vsconfig` | Visual Studio configuration |
| `ignore.conf` | Repository ignore configuration |

## Gameplay Scripts

`Assets/Game/Scripts/` contains the primary game systems:

- `Audio/`
- `Combat/`
- `Inventory/`
- `Map/`
- `Quest/`
- `Save/`
- `SceneLoading/`
- `Editor/`
- `GameManager.cs`
- `IInteractable.cs`
- `PlayerInteractionController.cs`
- `SettingsManager.cs`

## SOAP Framework

`Assets/SOAP/` contains reusable framework code:

- `Events/` — channels, topics, responders
- `Global Variables/` — ScriptableObject values and lists
- `Saved Variables/` — persisted primitive variables
- `Quest/` — quest runtime and data assets
- `Utility/` — references and creation attributes
- `Editor/` — custom inspectors and property drawers
- `Samples/` — framework examples
- `CollisionHandler.cs`
- `FloatChannelRaiser.cs`
- `FloatCollisionHandler.cs`
- `SaveSystem.cs`

## Other Important Assets

- `Assets/Game/SO/` — authored game assets
- `Assets/Player.prefab`
- `Assets/InputSystem_Actions.inputactions`
- `Assets/Scenes/`
- `Assets/AddressableAssetsData/`
- `Assets/Settings/`
- `Assets/Game/Prefabs/`
- `Assets/Game/Art/`