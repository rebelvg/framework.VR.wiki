# Infantry

### Functions
* `GRP = [POS, SIDE, COUNT, SKILL] call kf_fnc_ai_createGroup;`
* `[GRP, POS, RADIUS] call kf_fnc_ai_infantryAttack;`
* `[GRP, POS, RADIUS] call kf_fnc_ai_infantryDefend;`
* `[GRP, POS, RADIUS, WP_COUNT] call kf_fnc_ai_infantryPatrol;`

### Arguments
* `POS` - in-game coordinates. Example - `getMarkerPos "marker"`.
* `SIDE` - any side from **KF_AI** units class.
* `COUNT` - unit count.
* `SKILL` - any skill from **KF_AI** behavior class.

### Returns
* `GRP` - group type.
