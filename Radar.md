# Radar

The **Radar** block is a ComputerCraft peripheral that detects Valkyrien Skies ships, entities, and players within range, filtered by line of sight.

## Connecting

Place the radar adjacent to a ComputerCraft computer or turtle. Use the CC API to find it:

```lua
local radar = peripheral.find("vs_ew_radar")
```

The peripheral type string is `vs_ew_radar`.

## Methods

### `scan([radius])`

Scans for all targets (ships, entities, and players) within the given radius.

- **radius** (optional, number) — scan range in blocks. Defaults to the server maximum. Clamped to `maxRadarScanRadius`.
- **returns** — list of tables, one per detected target.

### `scanForShips([radius])`

Scans for Valkyrien Skies ships only.

- Same parameters and return type as `scan`, but results contain only ships.

### `scanForEntities([radius])`

Scans for non-player entities only.

### `scanForPlayers([radius])`

Scans for players only.

### `getConfigInfo()`

Returns a table with server configuration details:

| Field | Description |
|-------|-------------|
| `max_radius` | Maximum allowed scan radius |
| `line_of_sight_required` | Always `true` |
| `line_of_sight_mode` | `"center_ray"` |
| `ship_line_of_sight_uses_vs_clip_include_ships` | Always `true` |

## Result Fields

### Ship results

| Field | Type | Description |
|-------|------|-------------|
| `is_ship` | boolean | Always `true` |
| `id` | any | VS ship identifier |
| `slug` | string | Ship slug name (if available) |
| `pos` | table | `{x, y, z}` world position |
| `velocity` | table | `{x, y, z}` velocity in blocks/tick |
| `size` | table | `{x, y, z}` bounding box dimensions |
| `mass` | number | Ship mass (if available) |
| `distance` | number | Distance from radar in blocks |
| `line_of_sight` | boolean | Always `true` (filtered before return) |

### Entity/Player results

| Field | Type | Description |
|-------|------|-------------|
| `is_entity` | boolean | Always `true` |
| `is_player` | boolean | `true` if the target is a player |
| `id` | number | Entity ID |
| `uuid` | string | Entity UUID |
| `name` | string | Display name |
| `type` | string | Entity type registry name |
| `pos` | table | `{x, y, z}` world position |
| `velocity` | table | `{x, y, z}` velocity |
| `distance` | number | Distance from radar in blocks |
| `line_of_sight` | boolean | Always `true` (filtered before return) |

## Behavior

- **Line of sight** is checked from the radar's world-space position to each target's center.
- Ships, blocks, and other obstacles between the radar and the target block detection.
- The scan radius is clamped to the server-configured `maxRadarScanRadius` (default 2048).
- Radii must be finite and non-negative.
- Only targets with clear line of sight are included in results.
