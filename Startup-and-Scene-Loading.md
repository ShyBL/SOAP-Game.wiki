# Startup and Scene Loading

## Persistent Managers

The startup architecture uses persistent singleton MonoBehaviours:

- `GameManager`
- `SaveManager`
- `AudioManager`
- `SceneLoader`
- `QuestManager`

Each manager destroys duplicate instances and calls `DontDestroyOnLoad`.

## Startup Sequence

`GameManager.Start()` performs:

1. General save load
2. Audio mixer volume load
3. Initial scene-group load

## Scene Groups

`SceneGroup` contains a named collection of `SceneData`.

Every scene entry specifies:

- Scene reference
- Scene name
- `SceneType`

Supported scene types include:

- `ActiveScene`
- `MainMenu`
- `UserInterface`
- `HUD`
- `Cinematic`
- `Environment`
- `Tooling`

## Regular and Addressable Scenes

`SceneGroupManager` can load scenes through either:

- Unity additive `LoadSceneMode.Additive`
- Unity Addressables scene handles

## Loading Behavior

`SceneLoader`:

- Displays a loading canvas and camera
- Sends progress to `LoadingProgress`
- Updates the loading bar in `Update()`
- Calls `SceneGroupManager.LoadScenes()`
- Hides the loading UI after completion

## Scene Unloading

Before loading a new group, `SceneGroupManager` unloads loaded scenes except:

- The active scene
- The Bootstrapper scene
- Scenes not owned by the current loading group