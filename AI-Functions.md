# Infantry

***

## `kf_fnc_ai_createGroup`

### Arguments
* Position - in-game coordinates.
* Side - any side from **KF_AI** units class.
* Count - how many units to spawn with the squad leader.
* Skill - any skill from **KF_AI** behavior class.

### Returns
* Group - group type.

### Example
`_grp = [getMarkerPos "marker", "EAST", 5, "LOW"] call kf_fnc_ai_createGroup;`

***

## `kf_fnc_ai_infantryAttack`

### Arguments
* Group - group type.
* Position - where units should go to.
* Radius - random radius of waypoint placement.


### Returns
* Group - group type.

### Example
`[_grp, getMarkerPos "marker", 30] call kf_fnc_ai_infantryAttack;`
