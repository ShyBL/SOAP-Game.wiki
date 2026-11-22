# Runtime Flow

## Typical Systems Sequence

```text
Player Input
    ↓
Interaction or Gameplay Controller
    ↓
SOAP event/channel
    ↓
Listening system updates state on variables
    ↓
Scene, UI, data, or save state changes
```

## System Responsibilities

* Managers coordinate global application behavior.
* Controllers translate input and scene events into actions.
* Scriptable Objects store reusable definitions and shared values.
* SOAP channels distribute notifications without direct controller dependencies.
* Save systems persist serializable runtime state.