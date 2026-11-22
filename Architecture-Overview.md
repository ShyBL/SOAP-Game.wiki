# Architecture Overview

SOAP-Game is a Unity project organized around reusable scripts, Unity scenes and prefabs, ScriptableObjects, and an event-driven SOAP framework.

## Major Components

- **Unity scene and prefab layer:** `Assets/Scenes`, `Assets/Game/Prefabs`, and root-level scene or prefab assets
- **Gameplay scripts:** `Assets/Game/Scripts`
- **SOAP framework:** `Assets/SOAP`
- **Game configuration:** `Assets/Game/SO`
- **Project settings:** `ProjectSettings`
- **Packages:** `Packages/manifest.json`

## Architectural Direction

The repository separates code from authored data:

1. Scripts implement behavior.
2. ScriptableObjects store or expose game data.
3. SOAP channels and events communicate changes between systems.
4. Unity scenes and prefabs assemble and connect the systems.

## Core Systems

- Player and interaction
- Combat
- Inventory
- Quests
- Map and navigation
- Saving and loading
- Audio
- Settings
- Scene loading
- Addressable asset management