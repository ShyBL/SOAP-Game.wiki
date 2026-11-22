# Combat

## Location

Combat scripts and assets are stored in:

- `Assets/Game/Scripts/Combat/`
- `Assets/Game/SO/Combat/`
- `Assets/SOAP/` collision and float handlers

## Likely Responsibilities

A combat implementation may include:

- Weapon definitions
- Damage and collision handling
- Health or resource variables
- Target detection
- Combat events
- Player and enemy status changes
- Physics and trigger responses

## Collision Integration

`CollisionHandler.cs` and `FloatCollisionHandler.cs` in `Assets/SOAP/` provide reusable MonoBehaviour behavior for processing collisions and forwarding values or events.

Before modifying combat behavior, identify:

1. Which component owns health or damage.
2. Whether values are stored in ScriptableObjects or MonoBehaviours.
3. Which collision layer triggers damage.
4. Which SOAP channel raises the event.
5. Which systems listen for the event.