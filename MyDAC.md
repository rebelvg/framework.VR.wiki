# Triggers

### Settings
* Assign a variable for the trigger.
* Set size and shape of the trigger in the editor (used as zone boundaries).

***

# Zones

### Functions
```sqf
[z1, [true], ["EAST", "NORMAL"]] call klpq_myDac_fnc_createZone;
[z1] call klpq_myDac_fnc_disableZone;
[z1] call klpq_myDac_fnc_enableZone;
```

### Arguments
* Trigger.
* Start activated.
* Side.
* Behavior.

***

# Populate Zone

### Functions
```sqf
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddWhl;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddTrc;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddAir;
[z1, [3, 0, 10]] call klpq_myDac_fnc_zoneAddNvl;
```

### Notes
* Wheeled use only roads.
* Naval use only water surface (obviously).

### Arguments
* Number of groups.
* Number of units per group (for vehicles specifies number of units in cargo positions, crew positions are always filled).
* Waypoints per group.

***

# Camps

### Functions
```sqf
[c1, [true], [10, 10, 10, 10, 10], [z1, z2, z3, z4, z5]] call klpq_myDac_fnc_createCamp;
[c1] call klpq_myDac_fnc_disableCamp;
[c1] call klpq_myDac_fnc_enableCamp;
```

### Arguments
* Trigger.
* Start activated.
* Array of numbers of available respawns [INF, WHL, TRC, AIR, NVL].
* Array of connected zones.
