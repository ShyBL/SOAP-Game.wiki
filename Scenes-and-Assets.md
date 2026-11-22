# Scenes and Assets

## Scenes

Unity scenes are stored primarily in:

- `Assets/Scenes/`
- `Assets/my arisia.unity`
- Other scene assets referenced in project settings or Addressables

The scene entry list is configured in `ProjectSettings/EditorBuildSettings.asset`.

## Prefabs

Prefabs and reusable scene objects include:

- `Assets/Player.prefab`
- `Assets/Game/Prefabs/`
- NPC, combat, inventory, UI, and world prefabs under `Assets/`

## Addressables

The project includes Unity Addressables. Addressable configuration is located in:

- `Assets/AddressableAssetsData/`
- `Assets/Game/` and package assets with Addressable references
- `ProjectSettings/AddressableAssetSettings.asset`, if present

## Asset Organization

Unity assets are grouped by purpose:

- `ANIMATION/` — animations
- `Game/Art/` — game art
- `Game/Prefabs/` — gameplay prefabs
- `Game/Scripts/` — gameplay code
- `Game/SO/` — ScriptableObjects
- `Settings/` — project and render settings
- `Scenes/` — Unity scenes
- Third-party package folders remain isolated