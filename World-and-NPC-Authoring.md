# World and NPC Authoring

## World Authoring Window

The menu entry `SOAP/World Authoring Window` opens a four-pane authoring tool:

- Placement
- Enemies
- Items
- Loot tables

## World Settings

`WorldAuthoringSettings` defines shared dependencies:

- Default quest channel
- Quest giver registry
- Inventory
- Item database
- Pickup prefab
- Enemy template
- Item pickup template
- Placement templates
- Asset folders

## Placement Templates

`PlacementTemplateSO` describes:

- Display name
- Prefab
- Scene container
- Components to ensure
- Serialized field bindings
- Value sources

`PlacementWiring.Place()`:

1. Instantiates the prefab
2. Names and parents the instance
3. Adds missing components
4. Resolves template sources
5. Writes serialized fields
6. Registers an undo operation

## NPC Authoring

`NpcAuthoringWindow` manages `NpcQuestGiver` assets and the `QuestGiverRegistry`.

`NpcSceneSetup.SpawnNpcInScene()`:

- Instantiates the master NPC prefab
- Names it
- Adds it beneath an `NPCs` container
- Wires quest giver zones
- Wires map markers
- Selects the spawned object

## Default World Prefabs

`WorldAuthoringDefaults.CreateDefaults()` creates:

- Rescue zone
- Item pickup
- Quest scroll
- Discovery zone
- Echo zone
- Rescue, pickup, enemy, quest, discovery, and echo templates