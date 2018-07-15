### Boxes
Sides - **WEST**, **EAST**, **RESISTANCE**, **CIVILIAN**.
- `0 = [this, WEST] spawn mf_fnc_fillBox;`
- `0 = [this] spawn mf_fnc_fillBoxMedical;`

### Vehicle Respawn
Sides - **WEST**, **EAST**, **RESISTANCE**, **CIVILIAN**.
- `0 = [this, WEST] spawn mf_fnc_addVehicleRespawn;`
- `0 = [this] spawn mf_fnc_addVehicleRespawn;`

### Music Radio
- `0 = [this] call mf_fnc_addMusicRadio;` - adds music radio to an object.

### Spectator Revive
- `[POS] call murshun_spectator_reviveAllPlayers_fnc;`
- `[] call murshun_spectator_reviveAllPlayers_fnc;`
