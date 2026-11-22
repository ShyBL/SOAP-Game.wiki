# Player and Interaction

## Primary Classes

- `IInteractable`
- `PlayerInteractionController`
- `InteractableZone`
- `QuestGiverZone`

## IInteractable Contract

Every interactable implements:

- `CanInteract(GameObject)`
- `Interact(GameObject)`
- `InteractionPrompt`

## Range Registration

A zone derived from `InteractableZone` registers itself with `PlayerInteractionController` in `OnRangeEnter`.

It unregisters in `OnRangeExit`.

Only one interactable is tracked at a time.

`HasValidInteractable()` also removes inactive or destroyed components.

## Input

`PlayerInteractionController` listens to an `InputActionReference` named in the Inspector.

When the action is performed:

1. The current interactable is validated.
2. `CanInteract()` is checked.
3. `Interact(gameObject)` is invoked.

## Implementing an Interactable

1. Inherit `InteractableZone`.
2. Implement `CanInteract`.
3. Implement `Interact`.
4. Implement `InteractionPrompt`.
5. Attach a trigger collider.
6. Assign the interaction range and references.
7. Optionally support persistent save state.

Examples include:

- Survivor rescue
- Quest offering
- Quest turn-in
- Quest item pickup
- Item pickup
- Portal interaction