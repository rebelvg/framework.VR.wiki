# Infantry

### Functions
* `_grp = [POS, SIDE, COUNT, SKILL] call kf_fnc_ai_createGroup;`
* `[_grp, POS, RADIUS] call kf_fnc_ai_infantryAttack;`
* `[_grp, POS, RADIUS] call kf_fnc_ai_infantryDefend;`
* `[_grp, POS, RADIUS, WP_COUNT] call kf_fnc_ai_infantryPatrol;`
* `_grp = [POS, SIDE, RADIUS, COUNT, SKILL, THRESHOLD, STANCES] call kf_fnc_ai_infantryBunker;`

### Arguments
* `POS` - in-game coordinates. Example - `getMarkerPos "marker"`.
* `SIDE` - any side from **KF_AI** units class.
* `COUNT` - unit count.
* `SKILL` - any skill from **KF_AI** behavior class.
* `THRESHOLD` - max units per building.
* `STANCES` - array of stances for randomization. Example - `["DOWN", "MIDDLE", "UP", "AUTO"]`.

### Returns
* `_grp` - group type.
