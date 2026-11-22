# Data and Event Communication

## ScriptableObject Data

Assets in `Assets/Game/SO/` provide configuration and shared game data. Examples include:

- `GameData.asset`
- `PlayerData.asset`
- `New Weapon.asset`
- Quest channel assets
- Combat assets
- NPC assets
- Game channel assets

ScriptableObject assets should be treated as Unity-authored configuration. Shared mutable ScriptableObjects can preserve runtime state, but persistence and reset behavior must be handled explicitly.

## SOAP Events and Channels

The `Assets/SOAP/` framework provides event channels and variable types. Examples include:

- `CollisionHandler.cs`
- `FloatCollisionHandler.cs`
- `FloatChannelRaiser.cs`
- `FloatChannelRaiserRegen.cs`
- `SetTextFromFloat.cs`
- `SaveSystem.cs`

## Communication Patterns

### Direct references

A component references another object or interface. This is simple and appropriate for tightly coupled behavior.

### Events

A component raises a channel event. Other components respond without needing direct references.

### Variable bindings

A UI or gameplay component reads or subscribes to a shared variable. This is useful for health, scores, quest state, and other observed values.

Prefer event communication when systems should remain independent.