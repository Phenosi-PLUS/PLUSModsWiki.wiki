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
`4` --> **Tier 5** (Nova gas): Instantly infectious without full coverage (REQUIRES: WebKnight's Zombies and Creatures <steam://openurl/https://steamcommunity.com/sharedfiles/filedetails/?id=2789152015>).

    - Counter: AOTA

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