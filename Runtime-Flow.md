# Runtime Flow

## Scene Startup

1. Unity loads the configured entry scene.
2. Scene objects instantiate their serialized components.
3. ScriptableObject and SOAP assets become available through Unity references.
4. Managers initialize and establish their runtime state.
5. Scene systems register listeners or perform initial setup.
6. Player input and system events begin interacting.

## Typical System Sequence

```text
Player input
    ↓
Interaction or gameplay controller
    ↓
SOAP event/channel or direct system call
    ↓
Listening system updates state
    ↓
Scene, UI, data, or save state changes
```text

## System Responsibilities

* Managers coordinate global application behavior.
* Controllers translate input and scene events into actions.
* ScriptableObjects store reusable definitions and shared values.
* SOAP channels distribute notifications without direct controller dependencies.
* Save systems persist serializable runtime state.
* Scene-loading systems control transitions and Addressables assets.