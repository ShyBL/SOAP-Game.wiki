# Quest Authoring

## Quest Authoring Window

The Unity menu entry `SOAP/Quest Authoring` opens the Quest Authoring window.

It provides:

- Quest search and selection
- Objective list ordering
- Inspector properties
- Quest creation and deletion
- Objective creation and deletion
- NPC assignment
- NPC spawning

## Quest Settings

`QuestAuthoringSettings` controls:

- Quest root folder
- Quest asset naming
- Objective asset naming

Supported templates include:

- `{QuestId}`
- `{ShortName}`

## Objective Creation

When adding an objective:

1. Select a quest.
2. Choose a concrete objective subtype.
3. Enter an objective name.
4. Create the asset.
5. Attach it to the quest objective array.

## Quest Deletion

Deleting a quest:

- Removes references from NPC quest lists
- Deletes its objective assets
- Deletes the quest asset

## NPC Setup

The lower pane shows whether the selected quest is offered by an NPC.

It supports:

- Creating and assigning a new NPC
- Assigning an existing NPC
- Spawning the assigned NPC

## Inspector Tooling

`SOCreateDrawer` allows [SOCreate] fields to:

- Create missing ScriptableObjects inline
- Select abstract subtype implementations
- Generate meaningful asset names
- Assign created assets to the owner
- Inspect the created asset inside the parent inspector