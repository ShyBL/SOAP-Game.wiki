# Quests

## Core Data

- `QuestDefinitionSO`
- `QuestObjectiveSO`
- `CountUpObjectiveSO`
- `BoolFlagObjectiveSO`
- `QuestManager`
- `NpcQuestGiver`
- `QuestGiverRegistry`
- `QuestGiverFactory`

## Quest Assets

`QuestDefinitionSO` defines:

- Quest identity
- Description
- Ordered objectives
- Active/completed/turned-in state variables
- Prerequisites
- XP and gold rewards
- Additional reward text
- Reward items

## Objective Assets

`QuestObjectiveSO` defines:

- String `EventId`
- Display label
- Stable `ObjectiveId`
- Quest ownership
- Progress text
- Save/load behavior

Concrete objective types are:

- `CountUpObjectiveSO`
- `BoolFlagObjectiveSO`

## Ordered Progression

Objectives are completed in array order.

`QuestDefinitionSO.CurrentObjective` returns the first incomplete objective.

`QuestManager.Dispatch()` advances only the current objective.

Later objectives are locked until earlier ones complete.

## Quest Runtime

`QuestManager`:

- Runs independently of scene switches
- Builds string-ID bindings at runtime
- Subscribes to content event IDs
- Checks active and incomplete state
- Routes events to the current objective
- Raises `QuestObjectiveUpdated`
- Sets `QuestComplete`
- Raises `QuestCompleted` with the quest payload
- Saves quest progress periodically and on acceptance/completion

## Quest Lifecycle Events

| GameTopic | Meaning |
|---|---|
| `QuestOffered` | An NPC offered a quest |
| `QuestAccepted` | The player accepted it |
| `QuestDeclined` | The player declined it |
| `QuestObjectiveUpdated` | An objective changed |
| `QuestCompleted` | All objectives completed |
| `QuestTurnedIn` | The player handed in the quest |

## Content Events

World triggers raise free-form string event IDs.

Examples include:

- Survivor rescue
- Enemy defeat
- Echo discovery
- Quest item collection
- Boss defeat
- Portal sealing

## UI

Quest UI includes:

- `QuestOfferPanel`
- `QuestOfferUIController`
- `QuestTurnInPanel`
- `QuestTurnInUIController`
- `QuestJournalUI`
- `QuestJournalEntry`
- `QuestObjectiveLine`

The journal tracks multiple accepted quests and refreshes objective progress.

## Rewards

`RewardDispenser` grants XP and gold.

`QuestRewardGranter` grants item rewards from `QuestDefinitionSO.RewardItems`.

If the backpack cannot hold everything, `ItemGrantUtility` creates world pickups at the configured overflow point.