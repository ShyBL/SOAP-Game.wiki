# Inventory

## Location

- `Assets/Game/Scripts/Inventory/`
- Inventory-prefixed assets under `Assets/Game/`
- Weapon definitions under `Assets/Game/SO/`

## Responsibilities

The inventory system should define:

- Item storage
- Stack limits
- Item pickup and removal
- Equipment or weapon selection
- UI synchronization
- Persistence when saving is enabled
- Interaction with combat and quests

## Recommended Ownership

Keep item definitions as ScriptableObjects and runtime inventory state as scene or save-owned data.

For example:

- Definition: weapon asset, item asset, rarity metadata
- Runtime state: owned quantity, equipped item, inventory slot
- Persistence: stable item identifier and quantity
- Communication: inventory-changed event