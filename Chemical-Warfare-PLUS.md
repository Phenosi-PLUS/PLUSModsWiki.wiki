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
_Radius: VALUE - Radius the Gas will spread across
_Lifetime: VALUE - How long the mist should linger in seconds
_ChemicalIndex: VALUE - SEE **Chemical index**
_Thickness: VALUE - The thickness of the mist (Min. 1, to Max. 3)
_verticleSpread: VALUE -Leave at 2, doesn't change anything for your purposes.

_Note_: You best leave _verticleSpread at `2 and _Thickness at `1`
```

_EXAMPLES_
```sqf
CODE: [_position, _Radius, _Lifetime, _ChemicalIndex, _verticleSpread, _Thickness] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

```sqf
EXAMPLE: 
_GasPos= (getPosATL MissionPlacedOBJ) vectorAdd [0,0,3];
[_GasPos, 15, 60, 1, 2, 1] remoteExec ["CBRN_fnc_spawnMist", 0, true];
```

### Remove Exposure
_SYNTAX_

```sqf
unit : [Object] or [Unit] - Unit that needs to have the exposure to Chemical Weapons removed.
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