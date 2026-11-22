# Runtime Flow

## Startup

`GameManager` initializes the global save and scene-loading flow:

1. `SaveManager.Load()` restores general player and audio data.
2. `AudioManager.LoadVolumeFromPlayerData()` applies the mixer settings.
3. `SceneLoader` loads scene group `0`.

Both `SceneLoader` and `AudioManager` persist across scene loads.

## ScriptableObject Activation

Many variables and quest assets implement Unity ScriptableObject lifecycle methods.

Typical behavior:

- Runtime values begin from `initialValue`.
- Values reset according to `ValueReset`.
- Scene-load resets remove state left by the previous full scene load.
- Saved variable types load keyed values from the SOAP save system.
- Lists clear or preserve their contents according to their reset mode.

## Player Input

The player can interact through `PlayerInteractionController`.

```text
Player enters trigger
    ↓
InteractableZone registers IInteractable
    ↓
Input System Interact action is performed
    ↓
CanInteract() is checked
    ↓
Interact() executes
    ↓
System state or channel event changes
```

## Quest Events

```text
Trigger component raises EventId
    ↓
GameChannel receives string event
    ↓
QuestManager dispatches to quest bindings
    ↓
Current ordered objective advances
    ↓
QuestObjectiveUpdated is raised
    ↓
Quest completion or UI refresh occurs
```

## Inventory Updates

```text
Pickup, loot, or UI operation
    ↓
InventorySO or EquipmentSO mutates
    ↓
Changed event fires
    ↓
Inventory UI refreshes
    ↓
SaveSystem persists JSON state
```