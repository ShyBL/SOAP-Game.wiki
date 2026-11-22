# Map and Navigation

## Map Components

- `MapMarker`
- `MapAreaMarker`
- `NpcMapMarker`
- `MapMarkerRegistry`
- `CompassController`
- `MinimapController`

## Map Marker Registry

Every `MapMarker` registers itself in `MapMarkerRegistry.OnEnable()` and unregisters in `OnDisable()`.

The minimap and compass subscribe to registry changes.

## Point Markers

`MapMarker` provides:

- Icon
- World position
- Registration behavior

## Area Markers

`MapAreaMarker` represents a region with a world-space radius.

It can be used for survivor districts or other area-based indicators.

## Minimap

`MinimapController`:

- Uses the active terrain bounds
- Converts world positions to normalized UV coordinates
- Places the player icon
- Rotates the player icon
- Positions point markers
- Sizes area markers

## Compass

`CompassController`:

- Calculates bearing from player yaw
- Positions markers using signed angular delta
- Clips markers outside the field of view
- Widens area markers according to their angular radius

## NPC Markers

`NpcMapMarker` resolves the NPC through `QuestGiverRegistry`.

It swaps icons according to:

- Offerable quest
- Pending turn-in
- Default NPC state