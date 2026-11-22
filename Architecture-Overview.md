# Architecture Overview

SOAP-Game is organized around three architectural ideas:

1. Unity scenes and prefabs assemble runtime objects.
2. ScriptableObjects define configuration and shared runtime state.
3. Events, direct references, and UnityEvents connect individual systems.

## Major Areas

| Area | Responsibility |
|---|---|
| `Assets/Game/Scripts/` | Gameplay systems and scene components |
| `Assets/SOAP/` | Shared event, variable, quest, save, and editor framework |
| `Assets/Game/SO/` | Game-authored configuration |
| `Assets/Scenes/` | Unity scenes |
| `Assets/Game/Prefabs/` | Reusable gameplay prefabs |
| `Packages/` | Package dependencies |
| `ProjectSettings/` | Unity configuration |

## Architectural Patterns

### ScriptableObjects

ScriptableObjects contain item definitions, weapons, equipment, quests, objectives, NPC data, channels, variables, and loot tables.

They do not all represent persistent state. Some contain immutable configuration, while others hold runtime values that are reset or saved.

### MonoBehaviours

MonoBehaviours connect ScriptableObjects to scenes. Examples include:

- `GameManager`
- `PlayerInteractionController`
- `InventoryPanelController`
- `QuestManager`
- `SceneLoader`
- `Hitbox`
- `Hurtbox`

### Events

The SOAP framework uses `GameChannel` for both structural topic events and content-specific string event IDs.

### Direct References

Inventory, equipment, combat, UI, and editor tools use serialized references where direct ownership is clearer than event communication.

### Persistence

The project has two save mechanisms:

- `SaveManager` stores general player and audio data in `Game.save`.
- SOAP `SaveSystem` stores keyed quest, inventory, equipment, pickup, and variable values in `save_data.json`.

## High-Level Flow

```text
Unity startup
    ↓
Save and audio initialization
    ↓
Scene group loading
    ↓
Manager and ScriptableObject initialization
    ↓
Player input and gameplay events
    ↓
Quest, inventory, combat, UI, and persistence systems
```