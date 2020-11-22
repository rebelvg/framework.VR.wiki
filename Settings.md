## Loadouts

https://github.com/rebelvg/framework.VR/tree/master/mission/loadouts

### Structure

```sqf
classesArray = ["class1", "class2", "class3"];
fashionArray = ["uniform", "vest", "headgear", "backpack", "goggles"];
weaponArray1 = ["rifle1", [["mag1", number], ["mag2", number]], ["device1", "device2"]];
weaponArray2 = ["rifle2", [["mag1", number], ["mag2", number]], ["device1", "device2"]];
handgunArray1 = ["handgun", [["mag", number]], ["device"]];
weaponsArray = [weaponArray1, handgunArray1];
eqpArray = [classesArray, [fashionArray, weaponsArray]];
```

## Settings File

https://github.com/rebelvg/framework.VR/blob/master/mission/fn_settings.sqf

### KLPQ Framework

- `klpq_framework_enable` - bool, enables framework.
- `mf_customEnemyLoadouts` - bool, custom loadouts for non-playable units.
- `mf_onlyPilotsCanFly` - bool, forbids taking off by non-pilots.
- `mf_forceSideNVGs` - array, forces NVGs for selected sides (WEST, EAST, RESISTANCE, CIVILIAN), non-playable units only.
- `mf_forceVirtualArsenal` - bool, makes virtual arsenal available on the ammo box in multiplayer.
- `mf_addParadropOption` - bool, adds paradrop to friendlies option to the ammo box.

### KLPQ Menu

- `murshun_spectator_enable` - bool, enables spectator.

### Mods

- https://github.com/rebelvg/murshun_easywayout
- https://github.com/rebelvg/klpq_musicRadio
