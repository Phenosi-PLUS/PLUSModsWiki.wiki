# Functions

### 230mm HE Rocket / Rocket barrage
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "R_230mm_HE".
radius: Number - (Optional, default 100) radius of target area in meters
rounds: Number - (Optional, default 10) number of rounds to be fired
delay: Array or Number - (Optional, default 1) delay between rounds
conditionEnd: Code - (Optional, default { false }) Condition to end bombardment before all rounds are fired``
safezone: Number - (Optional, default 0) Safezone radius - minimal distance from the target position where shells may be directed at
alt: Number - (Optional, default 2000) Altitude where the shell will be created
speed: Number - (Optional, default 150) Descending velocity, in m/s. Default is 150, if you use flare as ammo, set it to lower value (1-5) to let it fall down slowly
```

_EXAMPLES_
```sqf
CODE: [target, "R_230mm_HE", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "R_230mm_HE", 1, 1, 10, {false}, 0, 2000, 150] spawn BIS_fnc_fireSupportVirtual;
```

### 122mm Artillery Rocket / Rocket barrage
_SYNTAX_

```sqf
_posistion : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_amount: Number - (Optional, default 12) number of rockets to be fired
_radius: Number - (Optional, default 100) radius of target area in meters
```

_EXAMPLES_
```sqf
CODE: [_position,_amount,_radius] call PHAN_fnc_122mm_Artillery_Rocket;
```

```sqf
EXAMPLE:
_position = (getpos MissionPlacedOBJ);
[_position,12,100] call PHAN_fnc_122mm_Artillery_Rocket;
```
```sqf
Single rocket EXAMPLE: 
[_position,1,2] call PHAN_fnc_122mm_Artillery_Rocket;
```

### 82mm Mortar Barrage
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "Sh_82mm_AMOS".
radius: Number - (Optional, default 100) radius of target area in meters
rounds: Number - (Optional, default 10) number of rounds to be fired
delay: Array or Number - (Optional, default 1) delay between rounds
conditionEnd: Code - (Optional, default { false }) Condition to end bombardment before all rounds are fired``
safezone: Number - (Optional, default 0) Safezone radius - minimal distance from the target position where shells may be directed at
alt: Number - (Optional, default 2000) Altitude where the shell will be created
speed: Number - (Optional, default 150) Descending velocity, in m/s. Default is 150, if you use flare as ammo, set it to lower value (1-5) to let it fall down slowly
```

_EXAMPLES_
```sqf
CODE: [target, "Sh_82mm_AMOS", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "Sh_82mm_AMOS", _Radius, _Amount, _Interval, {false}, 0, 750, 150] spawn BIS_fnc_fireSupportVirtual;
```

### 155mm Howitzer Barrage
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "Sh_155mm_AMOS".
radius: Number - (Optional, default 100) radius of target area in meters
rounds: Number - (Optional, default 10) number of rounds to be fired
delay: Array or Number - (Optional, default 1) delay between rounds
conditionEnd: Code - (Optional, default { false }) Condition to end bombardment before all rounds are fired``
safezone: Number - (Optional, default 0) Safezone radius - minimal distance from the target position where shells may be directed at
alt: Number - (Optional, default 2000) Altitude where the shell will be created
speed: Number - (Optional, default 150) Descending velocity, in m/s. Default is 150, if you use flare as ammo, set it to lower value (1-5) to let it fall down slowly
```

_EXAMPLES_
```sqf
CODE: [target, "Sh_155mm_AMOS", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "Sh_155mm_AMOS", _Radius, _Amount, _Interval, {false}, 0, 750, 150] spawn BIS_fnc_fireSupportVirtual;
```

### Smoke Shell (White)
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "Smoke_82mm_AMOS_White".
radius: Number - (Optional, default 100) radius of target area in meters
rounds: Number - (Optional, default 10) number of rounds to be fired
delay: Array or Number - (Optional, default 1) delay between rounds
conditionEnd: Code - (Optional, default { false }) Condition to end bombardment before all rounds are fired``
safezone: Number - (Optional, default 0) Safezone radius - minimal distance from the target position where shells may be directed at
alt: Number - (Optional, default 2000) Altitude where the shell will be created
speed: Number - (Optional, default 150) Descending velocity, in m/s. Default is 150, if you use flare as ammo, set it to lower value (1-5) to let it fall down slowly
```

_EXAMPLES_
```sqf
CODE: [target, "Smoke_82mm_AMOS_White", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "Smoke_82mm_AMOS_White", _Radius, _Amount, 3, {false}, 0, 750, 150] spawn BIS_fnc_fireSupportVirtual;
```

### Rods From God
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_Radius : Effective Range of the Rods from God in Meters
```

_EXAMPLES_
```sqf
CODE: [_pos,_Radius] call PHAN_fnc_RodsFromGod;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos,100] call PHAN_fnc_RodsFromGod;
```

### Napalm Bomb
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_Napalm_Bomb;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_Napalm_Bomb;
```

### JDAM
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_range : Range of destruction for the JDAM in Meters
_crater : True or False - Enable Crater?
```

_EXAMPLES_
```sqf
CODE: [_pos,_range,_crater] call PHAN_fnc_JDAM;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos,250,true] call PHAN_fnc_JDAM;
```

### Fireworks
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_duration : seconds - how long the fireworks show should go for
```

_EXAMPLES_
```sqf
CODE: [_pos, _duration] call PHAN_fnc_Fireworks;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos, 60] call PHAN_fnc_Fireworks;
```
### Cruise Missile
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_230mm_Venator_Cruise_Missile;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_230mm_Venator_Cruise_Missile;
```

### 230mm Heat Seaking Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_230mm_Heat_Seeking;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_230mm_Heat_Seeking;
```

### 230mm Mine / Rocket UXO
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_230mm_Mine;
```

### 230mm Armour Piercing Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_230mm_Armour_Piercing;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_230mm_Armour_Piercing;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_230mm_Mine;
```

### 230mm Buckshot Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_230mm_Buckshot;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_230mm_Buckshot;
```

### 230mm Fletchette Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHAN_fnc_230mm_Fletchette;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_230mm_Fletchette;
```

### Training Munitions
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
[_pos] call PHAN_fnc_82mm_Training_Shell;
[_pos] call PHAN_fnc_105mm_Training_Shell;
[_pos] call PHAN_fnc_230mm_Training_Rocket;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHAN_fnc_82mm_Training_Shell; //OR
[_pos] call PHAN_fnc_105mm_Training_Shell; //OR
[_pos] call PHAN_fnc_230mm_Training_Rocket;
```

### Variable Nuke (Freestyle's nuke)

Provided by the bundled `FreestylesNuclearBombs` PBO, which ships with this mod. The Zeus module and function registration are handled by that PBO. The syntax below is for calling the function directly from SQF.

_SYNTAX_

```sqf
MissionPlacedOBJ : [Position], [Object] or [String] - Target position, can be object, position or marker name
Yield (kT): VALUE - strength of the blast in kilotons of TNT equivalent (Min. 0.1, to Max. 250Kt)
Debug : True or False - Spawn debug markers and information (Default: False)
Crater: True or False - Generate a crater (Default: true)
Blast Wave: True or False -Damaging blast wave (Default: true)
Direct radiation: True or False - Thermal and Nuclear radiation (Default: true)
Smoke Spikes: True or False - Smoke Spike effects (Default: true)
Dust Wave: True or False - expanding dust wave effect (Default: true)
Sound: True or False - Sound and Screenshake effects(Default: true)
Fireball: True or False - fireball and light effects (Default: true)
Condensation Rings: True or False - Condensation Rings are spawned, IF weather is humid enough (Default: true)
Lingering Smoke: True or False - Lingering Smoke around blast site (Default: true)
Mushroom Cloud: True or False - Mushroom Cloud rising above the blast (Default: true)
Fire Probability: VALUE - Probability that fires errupt, set to -1 to disable (min. -1, to Max. 1)
Radiation Duration: VALUE - Duration of radiation around blast in minutes, set to -1 to disable (Min. 1, to Max. 120)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ, _Yield, _Debug, [_Crater, _BlastWave, _Directradiation, _SmokeSpikes, _DustWave, _Sound, _fireball, _CondensationRings, _LingeringSmoke, _MushroomCloud], _fireProbability, _radiationDuration] remoteExec ["PHAN_freestylesNuclearBlast_fnc_initBlast", 2];
```

```sqf
EXAMPLE:  [MissionPlacedOBJ, 5, false, [true, true, true, true, true, true, true, true, true, true], 0.1, 120] remoteExec ["PHAN_freestylesNuclearBlast_fnc_initBlast", 2];
```

### ALIAS's Nuke
_SYNTAX_

```sqf
MissionPlacedOBJ : [Position], [Object] or [String] - Target position, can be object, position or marker name
Radius: VALUE - Area where damage and radiation will be effective in meters, IF RADIUS IS 0 THEN DAMAGE IS DISABLED! (Min. 0, to Max. 12000)
Damage Buildings: Disable or enable buildings being damaged by the nuke (Default: True)
Weather effects: True or False - Disable or enable weather effects being created by the nuke (Default: true)
Radiation: True or False - Disable or enable radiation being created by the nuke (Default: true)
Fallout: True or False - Disable or enable fallout being created by the nuke (Default: true)
EMP range: VALUE - Meters, area where the EMP effect will be effective, IF RADIUS IS 0 THEN EMP IS DISABLED! (Min. 0, to Max. 10000)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ,_Radius,_Bdamage,_weatherEffect,_radiation,_fallout,_EMPrange] remoteExec ["PHAN_fnc_alias_nuke", 0, true];
```

```sqf
EXAMPLE: [MissionPlacedOBJ,1000,true,true,true,true,600] remoteExec ["PHAN_fnc_alias_nuke", 0, true];
```

### JDAM
_SYNTAX_

```sqf
MissionPlacedOBJ : [Position], [Object] or [String] - Target position, can be object, position or marker name
Range: VALUE - Range of destruction for the JDAM (Min. 0, to Max. 500)
Crater: True or False - Enable the creation of a Crater? (Default: True)
Damage: True or False - Damage toggle (Default: True)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ,50,true,true] remoteExec ["PHAN_fnc_alias_bomb_ini", 0, true];
```

```sqf
EXAMPLE: [MissionPlacedOBJ,50,true,true] remoteExec ["PHAN_fnc_alias_bomb_ini", 0, true];
```

---

### Barrage Shape Dispatch

Shared dispatch function used by the 230mm, 82mm, and 155mm barrage modules. Can be called directly to fire a shaped barrage from any position.

_SYNTAX_

```sqf
_pos       : [Array] format [PositionAGLS]
_ammo      : String - ammo classname (e.g. "R_230mm_HE", "Sh_82mm_AMOS", "Sh_155mm_AMOS")
_sizeX     : Number - spread width in meters
_sizeY     : Number - spread depth in meters (used as line width for Creeping/Linear)
_areaRot   : Number - area rotation in degrees (used by Box shape)
_amount    : Number - rounds per gun
_guns      : Number - number of guns
_interval  : Number - seconds between rounds per gun
_shape     : Number - 0=Default (circular), 1=Creeping, 2=Linear, 3=Box
_heading   : Number - direction in degrees: 0=N, 45=NE, 90=E, 135=SE, 180=S, 225=SW, 270=W, 315=NW
_tot       : Bool   - Time on Target: staggers gun delays for rolling fire when true
_walkSteps : Number - Creeping shape: number of fire lines
_walkStep  : Number - Creeping shape: meters between each line
_soundDist : Number - sound audibility range in meters
_soundVol  : Number - sound volume
```

_EXAMPLES_
```sqf
CODE: [_pos, _ammo, _sizeX, _sizeY, _areaRot, _amount, _guns, _interval, _shape, _heading, _tot, _walkSteps, _walkStep, _soundDist, _soundVol] call PHAN_fnc_BarrageShapeDispatch;
```

```sqf
// Default circular 82mm barrage, 3 guns, TOT enabled
_pos = getPos MissionPlacedOBJ;
[_pos, "Sh_82mm_AMOS", 80, 80, 0, 5, 3, 5, 0, 0, true, 5, 30, 750, 150] call PHAN_fnc_BarrageShapeDispatch;
```

```sqf
// Creeping 155mm barrage advancing east, 5 lines, 40m apart
_pos = getPos MissionPlacedOBJ;
[_pos, "Sh_155mm_AMOS", 100, 60, 0, 3, 2, 7, 1, 90, false, 5, 40, 750, 150] call PHAN_fnc_BarrageShapeDispatch;
```

```sqf
// Linear 230mm barrage along a north-south axis
_pos = getPos MissionPlacedOBJ;
[_pos, "R_230mm_HE", 200, 30, 0, 8, 1, 3, 2, 0, false, 5, 30, 2000, 150] call PHAN_fnc_BarrageShapeDispatch;
```

---

### Smoke Shell Barrage (Colored)

Fires colored 82mm artillery smoke shells. The smoke uses artillery-weight smoke with the correct color. White smoke is the original `Smoke_82mm_AMOS_White`; colored variants are custom ammo classes.

**Available colored ammo classes:**
- `PHAN_Smoke_82mm_Red`
- `PHAN_Smoke_82mm_Green`
- `PHAN_Smoke_82mm_Yellow`
- `PHAN_Smoke_82mm_Blue`
- `PHAN_Smoke_82mm_Purple`
- `PHAN_Smoke_82mm_Orange`

All inherit from `Smoke_82mm_AMOS_White` and work identically with `BIS_fnc_fireSupportVirtual`.

_SYNTAX_

```sqf
target: [Position], [Object] or [String]
ammo:   String - one of the PHAN_Smoke_82mm_* classes listed above
radius: Number - spread radius in meters
rounds: Number - number of smoke shells
```

_EXAMPLES_
```sqf
CODE: [target, "PHAN_Smoke_82mm_Red", radius, rounds, 3, {false}, 0, 750, 150] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE:
_pos = getPos MissionPlacedOBJ;
[_pos, "PHAN_Smoke_82mm_Green", 30, 4, 3, {false}, 0, 750, 150] spawn BIS_fnc_fireSupportVirtual;
```

---

### Cluster / DPICM Strike

Fires artillery cluster shells or air-dropped CBU that air-burst and scatter bomblets over an area. Unexploded bomblets remain as UXO hazards.

_SYNTAX_

```sqf
_pos         : [Array] format [PositionAGLS]
_clusterType : Number - 0=155mm Artillery, 1=230mm MLRS, 2=Air-Dropped CBU
_dudRate     : Number - 0=None (clean), 1=Realistic (7% UXO), 2=Heavy (25% UXO)
_salvos      : Number - number of shells
_interval    : Number - seconds between shells
_radius      : Number - spread radius in meters
_shooter     : Object - shooter object for kill attribution (optional, use objNull if not needed)
```

**Ammo classes by type and dud rate:**

| Type | Realistic | Clean |
|---|---|---|
| 155mm | `Cluster_155mm_AMOS` | `PHAN_Cluster_155mm_Clean` |
| 230mm | `R_230mm_Cluster` | `PHAN_Cluster_230mm_Clean` |
| CBU | `BombCluster_01_Ammo_F` | `BombCluster_01_Ammo_F` |

_EXAMPLES_
```sqf
// 155mm artillery cluster, 2 salvos, realistic dud rate
_pos = getPos MissionPlacedOBJ;
private _sfx = call FSPLUS_fnc_SelectMortarSFX;
[_pos, "Cluster_155mm_AMOS", 80, 1, 0, {false}, 0, 750, 150, [_sfx]] spawn BIS_fnc_fireSupportVirtual;
[_pos, "Cluster_155mm_AMOS", 80, 1, 0, {false}, 5, 750, 150, [_sfx]] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
// Air-dropped CBU
_pos = getPos MissionPlacedOBJ;
private _cbu = createVehicle ["BombCluster_01_Ammo_F", _pos vectorAdd [0,0,100], [], 0, "CAN_COLLIDE"];
_cbu setVectorDir [0, 0, -1];
_cbu setVelocity [0, 0, -200];
```

---

### Thermobaric Strike

Two-stage fuel-air explosive. A `PHAN_FAE_Bomb` falls and detonates on impact, then after 0.6 seconds a secondary blast (`PHAN_FAE_SecondaryBlast*`) detonates at the same position for the overpressure wave. Both stages use the `PHAN_FAE_Fx` explosion effect.

**Secondary blast classes by size:**
- `PHAN_FAE_SecondaryBlast` - Light, indirectHitRange 20m
- `PHAN_FAE_SecondaryBlast_Standard` - Standard, indirectHitRange 30m
- `PHAN_FAE_SecondaryBlast_Heavy` - Heavy, indirectHitRange 45m

_SYNTAX_ (two-stage effect trigger)

```sqf
_position   : [Array] format [PositionAGLS] - impact position (use getPosASL of the bomb)
_blastRadius: Number - 20=Light, 30=Standard, 45=Heavy (selects secondary blast class)
```

_EXAMPLES_
```sqf
CODE: [_position, _blastRadius] spawn PHAN_fnc_Thermobaric_Bomb;
```

```sqf
// Spawn a FAE bomb and trigger the two-stage effect on impact
_pos = getPos MissionPlacedOBJ;
private _bomb = createVehicle ["PHAN_FAE_Bomb", _pos vectorAdd [0,0,500], [], 0, "CAN_COLLIDE"];
_bomb setVectorDir [0, 0, -1];
_bomb setVelocity [0, 0, -80];
[_bomb, 30] spawn {
    params ["_bomb", "_blastRadius"];
    waitUntil { !alive _bomb || isNull _bomb };
    private _impactPos = getPosASL _bomb;
    [_impactPos, _blastRadius] spawn PHAN_fnc_Thermobaric_Bomb;
};
```

---

## Deprecated

These entries are no longer active or have been superseded. Kept here for reference only.

---


### Smoke Shells (White) module - DEPRECATED

The dedicated white smoke Zeus module (`PHAN_fnc_ModuleSmokeWhite`, CBA setting `FSPLUS_Smoke_white`) is disabled by default and superseded by the **Smoke Shell Barrage** module, which covers white and all colored variants from a single module.

The underlying ammo class `Smoke_82mm_AMOS_White` and direct `BIS_fnc_fireSupportVirtual` calls with it still function correctly. Only the dedicated module is retired.

