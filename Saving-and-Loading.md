# Saving and Loading

## Location

- `Assets/Game/Scripts/Save/`
- `Assets/SOAP/SaveSystem.cs`
- `Assets/SOAP/Saved Variables/`
- Save-prefixed assets and serialized variables

## Responsibilities

The save system should handle:

- Serializable player state
- Quest and inventory state
- Shared variable values
- Scene state
- Save-slot selection
- Load and reset behavior
- Backward-compatible save updates

## SOAP Integration

`SaveSystem.cs` is a reusable component in the SOAP framework. Shared variables located in `Assets/SOAP/Saved Variables/` are intended to participate in persisted state.

## Recommended Save Fields

- Player position and health
- Inventory and equipment
- Quest progress
- World flags
- Settings, if settings are part of save data
- Scene or checkpoint identifier
- Save format or version