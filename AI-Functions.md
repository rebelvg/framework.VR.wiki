# Infantry

### Functions

```sqf
_grp = [POS, SIDE, COUNT, SKILL] call kf_fnc_ai_createGroup;
[_grp, POS, RADIUS] call kf_fnc_ai_infantryAttack;
[_grp, POS, RADIUS] call kf_fnc_ai_infantryDefend;
[_grp, POS, RADIUS, WP_COUNT] call kf_fnc_ai_infantryPatrol;

_grp = [POS, SIDE, RADIUS, COUNT, SKILL, THRESHOLD, STANCES] call kf_fnc_ai_infantryBunker;
```

### Arguments

- `POS` - in-game coordinates. `getMarkerPos "marker"`.
- `SIDE` - any side from **KF_AI** units class.
- `COUNT` - unit count.
- `SKILL` - any skill from **KF_AI** behavior class.
- `RADIUS` - random radius of waypoint placement.
- `WP_COUNT` - number of waypoints to place.
- `THRESHOLD` - max units per building.
- `STANCES` - array of stances for randomization. `["AUTO", "DOWN", "MIDDLE", "UP"]`.

### Returns

- `_grp` - group type.

---

# Vehicles

## Functions

```sqf
_veh = [POS, "EAST", SKILL, TURRET_POSITIONS] call kf_fnc_ai_createWheeledVehicleGroup;
_veh = [POS, "EAST", SKILL, TURRET_POSITIONS] call kf_fnc_ai_createArmoredVehicleGroup;
[_veh, POS, RADIUS] call kf_fnc_ai_vehicleAttack;
```

### Arguments

- `TURRET_POSITIONS` - how many turret positions to fill (set as a multiplier with values ranging from 0..1).

### Returns

- `_veh` - object type.

---

# Air Vehicles

## Functions

```sqf
_veh = [POS, "EAST", SKILL, FLY_HEIGHT] call kf_fnc_ai_createAirVehicleGroup;
[_veh, POS, RADIUS, WP_COUNT] call kf_fnc_ai_airPatrol;
```

---

# Mortars

## Functions

```sqf
[POS, COUNT, INTERVAL, RADIUS, AMMO, HEIGHT] call kf_fnc_ai_mortarAttack;
```

### Arguments

- `AMMO` - ammo class. `"Sh_82mm_AMOS"`.
