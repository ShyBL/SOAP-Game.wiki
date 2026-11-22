# Combat

## Core Classes

- `HitData`
- `Hitbox`
- `Hurtbox`
- `WeaponDataSO`
- `Hurtbox.OnHitReceived`
- `EquipmentWeaponBridge`
- `EquipmentSO`
- `WeaponItemSO`

## Weapon Data

`WeaponDataSO` contains weapon identity, icon, category, and light attack damage.

It is separate from `WeaponItemSO`, which provides inventory-facing behavior.

## Hit Pipeline

```text
Hitbox activated
    ↓
Trigger overlap with Hurtbox
    ↓
Hitbox deduplicates the Hurtbox for the swing
    ↓
HitData is created
    ↓
Hurtbox.ReceiveHit
    ↓
OnHitReceived is raised
    ↓
Health or combat system consumes the damage
```

## HitData
`HitData` carries:

* The hitbox GameObject
* The attacker root
* The equipped `WeaponDataSO`
* The world-space hit point

## Hitbox
`Hitbox`:

* Requires a `Collider`
* Forces the collider to be a trigger
* Starts disabled
* Activates during a swing
* Deactivates after the swing
* Records `Hurtbox` contacts already processed during that swing

## Hurtbox
`Hurtbox`:

* Represents a body or destructible target
* Requires a physical collider
* Fires `OnHitReceived<float>` with the weapon’s damage
* Does not apply health itself

## Self-Hit Prevention
Faction matching is intended to be handled through Unity Physics collision layers.

Example layers:
* `PlayerHitbox`
* `PlayerHurtbox`
* `EnemyHitbox`
* `EnemyHurtbox`

Player hitboxes should not collide with player hurtboxes, and enemy hitboxes should not collide with enemy hurtboxes.

## Equipment Integration
`EquipmentSO.EquippedWeapon` provides the main-hand weapon data.

`EquipmentWeaponBridge` publishes weapon changes to combat and health components through `UnityEvent<WeaponDataSO>`.