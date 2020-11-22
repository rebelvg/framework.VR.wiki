# Notes

- KF_AI.hpp changes are applied only after you return to the editor and then start the mission again.

# Triggers

### Settings

- Assign a variable for the trigger.
- Set size and shape of the trigger in the editor (used as zone boundaries).

---

# Zones

### Functions

```sqf
[z1, [true], ["EAST", "NORMAL"]] call klpq_myDac_fnc_createZone;
[z1] call klpq_myDac_fnc_disableZone;
[z1] call klpq_myDac_fnc_enableZone;
```

### Arguments

- Trigger.
- Start activated.
- Side.
- Behavior.

---

# Populate Zone

### Functions

```sqf
[z1, [3, 5, 10]] call klpq_myDac_fnc_zoneAddInf;
[z1, [3, 5, 10], [false?]] call klpq_myDac_fnc_zoneAddInf;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddWhl;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddTrc;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddAir;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddNvl;
```

### Arguments

- Trigger.
- Number of groups.
- Number of units per group (for vehicles specifies number of units in turret and cargo positions, set as a multiplier with values ranging from 0..2, where values 0..1 represent number of positions to fill in turret positions and values 1..2 represent number of positions to fill in cargo positions).
- Waypoints per group.
- Optional, Start empty (populate the zone using connected camps).

### Notes

- Wheeled use only roads.
- Naval use only water surface (obviously).

---

# Camps

### Functions

```sqf
[c1, [true], [], [z1]] call klpq_myDac_fnc_createCamp;
[c1, [true], [10, 10, 10, 10, 10], [z1]] call klpq_myDac_fnc_createCamp;
[c1, [true, 150?, 20?], [10, 10, 10, 10, 10], [z1]] call klpq_myDac_fnc_createCamp;

[c1, 10] call klpq_myDac_fnc_campAddInf;
[c1, 10] call klpq_myDac_fnc_campAddWhl;
[c1, 10] call klpq_myDac_fnc_campAddTrc;
[c1, 10] call klpq_myDac_fnc_campAddAir;
[c1, 10] call klpq_myDac_fnc_campAddNvl;

[c1] call klpq_myDac_fnc_disableCamp;
[c1] call klpq_myDac_fnc_enableCamp;
```

### Arguments

- Trigger.
- Start activated.
- Optional, Camp radius (if players are closer to the camp than this distance the camp will stop spawning units).
- Optional, Respawn timeout.
- Array of numbers of available respawns [INF, WHL, TRC, AIR, NVL].
- Array of connected zones.
