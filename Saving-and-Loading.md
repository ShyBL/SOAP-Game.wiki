# Saving and Loading

## Save Mechanisms

SOAP-Game uses two independent save mechanisms.

### Game Save

`SaveManager` persists general player and game settings.

File:

```text
<Application.persistentDataPath>/Game.save
```

Persisted fields:
`currentLevel`
`masterVolume`
`backgroundVolume`

## SOAP Keyed Save
`SaveSystem` persists keyed values.

File:
```text
<Application.persistentDataPath>/save_data.json
```
It contains an array of string keys and string values.

## SOAP Save API

* `Set(key, value)` stages a value in memory.
* `Flush()` writes staged values to disk.
* `RequestSave(key, value)` stages a value and immediately flushes.
* `RequestLoad(key)` retrieves a saved value.
* `Clear()` deletes the keyed save file.

Use `Set()` followed by one `Flush()` for bulk save operations.

## Saved Variables
SavedIntVariable and SavedFloatVariable persist primitive values through SOAP `SaveSystem`.

## Inventory and Equipment
`InventorySO` and `EquipmentSO` serialize runtime state using stable IDs.

Saved inventory entries include:

* Slot index
* Item ID
* Stack count

Equipment entries include:

* Slot index
* Equipment item ID

No save is loaded without a valid `ItemDatabaseSO`.

## Quests
`QuestManager` stages:

* Quest active state
* Quest complete state
* Turned-in state
* Objective values

Keys include the quest ID and objective ID.

Progress is loaded during `OnEnable`.

## One-Shot World Objects
Pickup and survivor components use persisted flags such as:

* `pickup_{persistentId}`
* `rescue_{persistentId}`

Quest rewards use keys derived from the quest ID.

