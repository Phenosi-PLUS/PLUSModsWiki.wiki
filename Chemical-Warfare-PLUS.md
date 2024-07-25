### CS GAS
_SYNTAX_

```sqf
MissionPlacedOBJ : [Position], [Object] or [String] - Target position, can be object, position or marker name
Radius: VALUE - Radius the Gas will spread across (Min. 1, to Max. 60)
Lifetime: VALUE - How long the mist should linger in seconds (Min. 1, to Max. 30)
Thickness: VALUE - The thickness of the mist (Min. 1, to Max. 3)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ , _Radius, _Lifetime, 0, 2, _Thickness] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

```sqf
EXAMPLE: [MissionPlacedOBJ , 25, 60, 0, 2, 1] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

### Asphyxiant Gas
_SYNTAX_

```sqf
MissionPlacedOBJ : [Position], [Object] or [String] - Target position, can be object, position or marker name
Radius: VALUE - Radius the Gas will spread across (Min. 1, to Max. 60)
Lifetime: VALUE - How long the mist should linger in seconds (Min. 1, to Max. 30)
Thickness: VALUE - The thickness of the mist (Min. 1, to Max. 3)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ , _Radius, _Lifetime, 1, 2, _Thickness] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

```sqf
EXAMPLE: [MissionPlacedOBJ , 25, 60, 1, 2, 1] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

### Nerve agent
_SYNTAX_

```sqf
MissionPlacedOBJ : [Position], [Object] or [String] - Target position, can be object, position or marker name
Radius: VALUE - Radius the Gas will spread across (Min. 1, to Max. 60)
Lifetime: VALUE - How long the mist should linger in seconds (Min. 1, to Max. 30)
Thickness: VALUE - The thickness of the mist (Min. 1, to Max. 3)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ , _Radius, _Lifetime, 2, 2, _Thickness] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

```sqf
EXAMPLE: [MissionPlacedOBJ , 25, 60, 2, 2, 1] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

### Remove Exposure
_SYNTAX_

```sqf
unit : [Object] or [Unit] - Unit that needs to have the exposure to Chemical Weapons removed.
```

_EXAMPLES_
```sqf
CODE: ["CBRN_unitExposureLevelChanged", [unit, 0], unit] remoteExec ["CBA_fnc_targetEvent", 0, true];
```

```sqf
EXAMPLE: 
Place a unit and call his Variable name `Miller`.

Run this code.
["CBRN_unitExposureLevelChanged", [Miller, 0], Miller] remoteExec ["CBA_fnc_targetEvent", 0, true];