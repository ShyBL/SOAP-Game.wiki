# NPC and Movement

## NPC Data

- `Npc`
- `NpcQuestGiver`
- `QuestGiverRegistry`
- `QuestGiverFactory`

`NpcQuestGiver` inherits `Npc` and defines:

- NPC ID
- Display name
- Ordered quests

## Quest Giver Registry

`QuestGiverRegistry` resolves an `NpcId` to a `NpcQuestGiver` asset.

Scene zones normally store only an ID and registry reference.

## Offer and Turn-In

`QuestGiverFactory.GetNextOfferable()` finds the first offerable quest.

It considers:

- Prerequisites
- Active state
- Sequential order

`QuestGiverFactory.GetPendingTurnIn()` finds the first quest that is:

- Active
- Complete
- Not already turned in

`QuestOfferZone` raises `QuestOffered`.

`QuestTurnInZone` sets `QuestTurnedIn` and raises `QuestTurnedIn`.

## NPC Movement

The movement system is a strategy/context implementation.

Core classes:

- `INpcMovementStrategy`
- `NpcMovementStrategySO`
- `NpcMovementAgent`
- `NpcMovementContext`
- `PointArea`
- `PointOfInterest`
- `RouteDecision`
- `FlagDrivenRouteSO`
- `RandomWanderStrategySO`

## Movement Agent

`NpcMovementAgent`:

- Uses `NavMeshAgent`
- Asks a strategy for a `RouteDecision`
- Moves to the destination
- Dwells
- Applies arrival flags
- Requests a new decision

## Point Areas

`PointArea` groups tagged `PointOfInterest` objects.

It also defines a wander radius for random movement.

`PointOfInterest` provides:

- Tag
- Dwell duration
- Arrival UnityEvent

## Movement Strategies

`FlagDrivenRouteSO` evaluates ordered rules against per-NPC string flags.

`RandomWanderStrategySO` samples reachable NavMesh points inside the point area.

## NPC Animation

- `NpcAnimationController` mirrors movement into generic Speed and MotionSpeed parameters.
- `CreatureAnimationController` mirrors the creature Vertical and State animation parameters and supports optional Animator look-at IK.