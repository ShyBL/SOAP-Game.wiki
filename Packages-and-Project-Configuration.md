# Packages and Project Configuration

## Unity Version

- Unity: `2022.3.62f3`
- Revision: `96770f904ca7`

## Key Packages

| Package | Version |
|---|---|
| Addressables | `1.22.3` |
| AI Navigation | `1.1.7` |
| Cinemachine | `2.10.3` |
| Input System | `1.14.0` |
| Universal Render Pipeline | `14.0.12` |
| Shader Graph | `14.0.12` |
| Splines | `2.8.4` |
| Post Processing | `3.5.0` |
| TextMeshPro | `3.0.7` |
| Timeline | `1.7.7` |
| Visual Scripting | `1.9.4` |
| Test Framework | `1.1.33` |

## Eflatun Scene Reference

The project uses:

```text
com.eflatun.scenereference
https://github.com/starikcetin/Eflatun.SceneReference.git#5.0.0
```
This package provides scene references that support regular and Addressable scene states.

## Render Pipeline

The project uses the Universal Render Pipeline.

Related assets include:

* `Assets/Settings/`
* `Assets/UniversalRenderPipelineGlobalSettings.asset`
* `ProjectSettings/GraphicsSettings.asset`
* `ProjectSettings/ShaderGraphSettings.asset`
* `ProjectSettings/QualitySettings.asset`

## Input

Player and UI input actions are configured in `Assets/InputSystem_Actions.inputactions`.

Scripts that read input include:

- `PlayerInteractionController`
- `InventoryPanelController`

`PlayerInteractionController` subscribes to an `InputActionReference` for the Interact action.

`InventoryPanelController` subscribes to an `InputActionReference` for opening or closing the inventory.

When editing input bindings, update both the Input Actions asset and any serialized `InputActionReference` fields in scene components.

## Addressables

Unity Addressables is enabled through `Packages/manifest.json`.

Addressable configuration is stored under `Assets/AddressableAssetsData/`.

`SceneGroupManager` supports Addressable scene handles alongside regular additive scenes.

## AI and Navigation

Unity AI Navigation `1.1.7` provides:

- `NavMeshAgent`
- NavMesh sampling
- Navigation areas
- Agent movement and stopping distances

NPC movement strategies require a valid NavMesh and an assigned `PointArea`.

## Cinemachine

Cinemachine `2.10.3` provides virtual camera priority blending.

`NpcInteractionCamera` changes the NPC virtual camera priority between:

- `defaultPriority`
- `activePriority`

Cinemachine handles the camera blend.

## TextMeshPro

TextMeshPro `3.0.7` is used throughout the game UI.

It is used by:

- Inventory slot counts
- Item tooltips
- Quest offer and turn-in panels
- Quest journal entries
- Objective trackers
- Settings labels
- Loading and HUD text

## Project Version Control

Plastic SCM metadata is present in `.plastic/`.

Changes to Unity assets should preserve `.meta` files so Unity GUID references remain intact.