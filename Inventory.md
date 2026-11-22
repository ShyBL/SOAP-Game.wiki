# Inventory

## Core Components

- `ItemDefinitionSO`
- `MiscItemSO`
- `ArmorItemSO`
- `WeaponItemSO`
- `EquipmentItemSO`
- `ItemDatabaseSO`
- `InventorySO`
- `EquipmentSO`
- `InventoryOperations`
- `InventoryPanelController`
- `ItemPickup`
- `LootTableSO`
- `LootDropper`

## Items

`ItemDefinitionSO` provides:

- Stable `ItemId`
- Display name
- Description
- Icon
- Maximum stack size
- World prefab
- Tooltip lines

The item ID is generated when the asset is validated and must not contain `:` or `|`.

Concrete item types include:

- `MiscItemSO`
- `ArmorItemSO`
- `WeaponItemSO`

## Inventory

`InventorySO` owns a fixed array of `ItemStack` values.

It supports:

- Stacking
- Topping existing stacks
- Removing items
- Finding empty slots
- Counting items
- Clearing contents
- JSON save and load

Items are resolved from `ItemDatabaseSO` using stable item IDs.

## Equipment

`EquipmentSO` owns one array entry per equipment slot.

Default slots include:

- Head
- Amulet
- Chest
- Hands
- Belt
- Feet
- Rings
- Main hand
- Off hand

Equipment stat totals use `StatModifier.StatId`, such as `armor` or `max_health`.

## Inventory Operations

`InventoryOperations` centralizes all container movement rules.

It supports:

- Inventory-to-inventory stack merges
- Slot swaps
- Inventory-to-equipment moves
- Equipment-to-inventory moves
- Right-click or double-click quick movement
- Two-handed weapon off-hand eviction
- All-or-nothing move validation

## UI

`InventoryPanelController`:

- Binds inventory and equipment slots
- Watches `Changed` events
- Toggles the panel
- Captures or restores the cursor
- Handles dragging and dropping
- Handles right-click and double-click actions
- Displays item tooltips

## Pickups

`ItemPickup` can:

- Fill the inventory on contact
- Require player interaction
- Place the remainder back in the world
- Persist a collected state
- Raise a quest event ID
- Spawn a world visual from `WorldPrefab`

## Loot

`LootTableSO` independently rolls each loot entry.

`LootDropper` instantiates pickup prefabs, scatters them, and optionally snaps drops to terrain.