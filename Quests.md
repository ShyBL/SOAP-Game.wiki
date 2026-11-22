# Quests

## Location

- `Assets/Game/Scripts/Quest/`
- `Assets/Game/SO/Quest/`
- `Assets/SOAP/Quest/`

## Responsibilities

Quest assets and scripts coordinate objectives, quest progression, and completion state.

A quest implementation should track:

- Quest identifier
- Current stage
- Objectives
- Completion conditions
- Required items or targets
- Rewards
- Save state
- Triggered events

## Existing Data

The repository contains `Quest_MQ001_GameChannel.asset`, indicating that quest state is connected to a game channel.

## Data and Runtime Separation

A quest asset may describe quest configuration, while runtime state records progress. Avoid overwriting a shared quest definition directly unless that asset is explicitly intended to hold mutable state.

## Common Flow

```text
World event occurs
    ↓
Quest objective listener receives event
    ↓
Objective progress updates
    ↓
Quest completion state changes
    ↓
Reward or scene system responds
```