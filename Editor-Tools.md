# Editor Tools

## ScriptableObject Creation

`[SOCreate]` adds a Create button to missing ScriptableObject fields.

It supports:

- Direct ScriptableObject references
- Arrays and lists
- Abstract types
- Automatic subtype menus
- Meaningful asset naming

Naming context interfaces provide quest and objective prefixes.

## Event ID Tooling

`EventIdFieldAttribute` shows a text field plus a dropdown of IDs found in `QuestObjectiveSO` assets.

This reduces string mismatches between objectives and trigger scripts.

## Channel Inspection

`GameChannelDrawer` shows:

- Scene references in Edit Mode
- Active topic subscribers in Play Mode
- Active string-event subscribers in Play Mode
- Subscriber component and method names

## Variable Inspection

Custom inspectors display:

- Initial value
- Runtime current value
- Previous value
- Reset mode
- Clamping
- Debug logging
- Reset button in Play Mode

## List Inspection

The generic ScriptableList inspector:

- Displays description and tag
- Shows reset behavior
- Displays runtime contents
- Warns for static authored lists
- Supports clearing at runtime

## Scene Loading

`SceneLoaderEditor` provides Play Mode buttons for loading scene groups `0` and `1`.