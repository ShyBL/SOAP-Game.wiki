# Player and Interaction

## Primary Components

- `Assets/Game/Scripts/GameManager.cs`
- `Assets/Game/Scripts/PlayerInteractionController.cs`
- `Assets/Game/Scripts/IInteractable.cs`
- `Assets/Player.prefab`
- `Assets/InputSystem_Actions.inputactions`

## Game Manager

`GameManager.cs` is a central gameplay entry point. It is attached as a MonoBehaviour and should coordinate only game-wide behavior.

## Input

The project uses Unity’s Input System. Input actions are authored in `Assets/InputSystem_Actions.inputactions` and connected to scripts or serialized input references.

## Interaction

`IInteractable.cs` defines the interaction contract used by player-facing interactive objects.

`PlayerInteractionController.cs` checks for interaction targets and invokes the appropriate interface behavior.

## Adding an Interactable

1. Create or select a prefab.
2. Implement `IInteractable`.
3. Expose interaction prompts or UI through serialized fields.
4. Register or detect the object through the interaction controller.
5. Test keyboard, gamepad, and mouse behavior as required.