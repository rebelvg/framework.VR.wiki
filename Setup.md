Reset units positions in editor.

```sqf
// fix units positions, select units, run script in the console

private _groupLeaders = get3DENSelected "object" select {_x == leader _x};

[0, 0, 0] params ["_xPos", "_yPos", "_zPos"];

{
  private _groupLeader = _x;
  private _firstIndex = _forEachIndex;

  {
    private _groupUnit = _x;
    private _secondIndex = _forEachIndex;

    _groupUnit setPos [_xPos + _firstIndex, _yPos - _secondIndex, _zPos];
  } forEach (units group _groupLeader);
} forEach _groupLeaders;
```

```sqf
// fix objects positions, select objects, run script in the console

private _allObjects = [(get3DENSelected "object"), [], {sizeOf typeOf _x}, "ASCEND"] call BIS_fnc_sortBy;

[0, 10, 0] params ["_xPos", "_yPos", "_zPos"];

{
  private _object = _x;
  private _firstIndex = _forEachIndex;

  _object setPos [_xPos + _firstIndex * 3, _yPos, _zPos];
} forEach _allObjects;
```
