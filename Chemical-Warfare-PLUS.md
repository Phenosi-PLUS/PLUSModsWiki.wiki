### Chemical index
AOTA = **A**ll **o**f **t**he **a**bove

`0` --> **Tier 1** (CS gas): Non-lethal, prolonged exposure can knock you out.

    - Counter: Facewear that covers your face.
`1` --> **Tier 2** (Asphyxiant gas): Damaging and potentially lethal.

    - Counter: Gas mask with a filter. Use First Aid Kit or ATNAA (ACE).
`2` --> **Tier 3** (Nerve agent): Instantly lethal without full coverage.

    - Counter: AOTA and a sealed CBRN suit.
`3` --> **Tier 4** (Blister agent): Instantly lethal without full coverage (burn wounds).

    - Counter: AOTA
`4` --> **Tier 5** (Nova gas): Instantly infectious without full coverage (REQUIRES: WebKnight's Zombies and Creatures).

    - Counter: AOTA

### Spawn Mist area
_SYNTAX_

```sqf
_position: [Position] of an object placed in the mission.
_Radius: VALUE - Radius the Gas will spread across (meters)
_Lifetime: VALUE - How long the mist should linger in seconds
_ChemicalIndex: VALUE - SEE **Chemical index**
_Thickness: VALUE - The thickness of the mist (Min. 1, to Max. 3)
_verticleSpread: VALUE - Leave at -0.1, doesn't change anything for your purposes.

Note: You best leave _verticleSpread at `-0.1 and _Thickness at `1`!
```

_EXAMPLES_
```sqf
CODE: [_position, _Radius, _Lifetime, _ChemicalIndex, _verticleSpread, _Thickness] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

```sqf
EXAMPLE: 
_GasPos= (getPosATL MissionPlacedOBJ) vectorAdd [0,0,1];
[_GasPos, 15, 60, 1, 2, 1] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

### Chemical Leak
_SYNTAX_

```sqf
_Object: An object/unit/vehicle placed in the mission.
_Radius: VALUE - Radius the Gas will spread across
_Lifetime: VALUE - _**Should Always be `20`, Leak will continue indefinitely until Sealed!**_
_Thickness: VALUE - The thickness of the mist (Min. 1, to Max. 3)
_ChemicalIndex: VALUE - SEE **Chemical index**
_isSealable: BOOLEAN - if you want the object/unit/vehicle to sealable with a 'Sealant Tube' item. SET this to **TRUE**

Note: You best leave _Thickness at `1`!.
```

_EXAMPLES_
```sqf
CODE: [_Object, _radius, _lifetime, _thickness, _ChemicalIndex, _isSealable] spawn CBRN_Fnc_ChemicalLeak;
```

```sqf
EXAMPLE: 
[MissionPlacedOBJ, 25, (20), 1, 1, true] spawn CBRN_Fnc_ChemicalLeak;
```

### Remove Exposure (reset)
_SYNTAX_

```sqf
_unit : [Object] or [Unit] - Unit that needs to have the exposure to Chemical Weapons removed.
```

_EXAMPLES_
```sqf
CODE: 			
_unit setVariable ["CBRN_exposure", 0, true];
["CBRN_unitExposureLevelChanged", [_unit , 0], _unit ] remoteExec ["CBA_fnc_targetEvent", 0, true];
```

```sqf
EXAMPLE: 
Place a unit and call his Variable name `Miller`.

Run this code.
Miller setVariable ["CBRN_exposure", 0, true];
["CBRN_unitExposureLevelChanged", [Miller, 0], Miller] remoteExec ["CBA_fnc_targetEvent", 0, true];
```

### Make Immune (Toggle)
_SYNTAX_

```sqf
_unit : [Object] or [Unit] - Unit that needs to have the exposure to Chemical Weapons removed.
_State : BOOLEAN - true or false, toggle immunity with it.
```

_EXAMPLES_
```sqf
CODE: 			
[_unit, _State] call CBRN_fnc_makeImmune;
```

```sqf
EXAMPLE: 
Place a unit and call his Variable name `Miller`.

Run this code.
//To make Miller immune
[Miller, true] call CBRN_fnc_makeImmune;

//To Remove Miller's immunity
[Miller, false] call CBRN_fnc_makeImmune;
```