# Data and Event Communication

## Communication Mechanisms

### Serialized references

Used when one component owns or directly depends on another component or asset.

Examples:

- `ItemPickup` references `InventorySO`
- `EquipmentWeaponBridge` references `EquipmentSO`
- `QuestManager` references `QuestDefinitionSO` assets
- `SceneLoader` references scene groups

### UnityEvents

Used for Inspector-wired actions:

- Pickup collected
- Reward granted
- Quest objective trigger entered
- Volume slider changed
- Panel opened or closed

### SOAP channels

`GameChannel` is a ScriptableObject that distributes runtime events.

A channel supports two event types:

- `GameTopic` enum events
- Free-form string event IDs

## Structural Topic Events

`GameTopic` contains framework-level lifecycle events such as:

- `QuestObjectiveUpdated`
- `QuestCompleted`
- `QuestOffered`
- `QuestAccepted`
- `QuestDeclined`
- `QuestTurnedIn`
- `PlayerStamina`
- `EnemyHealth`

These events are raised regardless of the specific quest or content instance.

## Content Events

Trigger scripts raise string IDs such as:

- `survivor_rescued`
- `enemy_killed`
- `echo_discovered`
- `heart_collected`
- `boss_defeated`
- `portal_sealed`

String IDs should match `QuestObjectiveSO.EventId`.

The `[EventIdField]` drawer provides a dropdown of known objective IDs.

## Responders

Concrete `TopicResponder<T>` subclasses exist for:

- `bool`
- `float`
- `int`
- `string`
- `QuestDefinitionSO`

A responder can invoke:

- A typed UnityEvent
- A payload-independent UnityEvent

## Variables

Primitive ScriptableObject variables include:

- `BoolVariable`
- `FloatVariable`
- `IntVariable`
- `StringVariable`
- `Vector3Variable`

Each stores initial, current, and previous values and may reset on application start or full scene load.

`VariableReference<T>`-style classes allow a field to use either:

- A local serialized value
- A referenced ScriptableObject variable