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

### Variable Nuke (Freestyle's nuke)
_SYNTAX_

```sqf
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
CODE: [_pos, _Yield, _Debug, [_Crater, _BlastWave, _Directradiation, _SmokeSpikes, _DustWave, _Sound, _fireball, _CondensationRings, _LingeringSmoke, _MushroomCloud], _fireProbability, _radiationDuration] remoteExec ["PHAN_freestylesNuclearBlast_fnc_initBlast", 2];
```

```sqf
EXAMPLE:  [MissionPlacedOBJ, 5, false, [true, true, true, true, true, true, true, true, true, true], 0.1, 120] remoteExec ["PHAN_freestylesNuclearBlast_fnc_initBlast", 2];
```

### ALIAS's Nuke
_SYNTAX_

```sqf
Radius: VALUE - Area where damage and radiation will be effective in meters, IF RADIUS IS 0 THEN DAMAGE IS DISABLED! (Min. 0, to Max. 12000)
Damage Buildings: Disable or enable buildings being damaged by the nuke (Default: True)
Weather effects: True or False - Disable or enable weather effects being created by the nuke (Default: true)
Radiation: True or False - Disable or enable radiation being created by the nuke (Default: true)
Fallout: True or False - Disable or enable fallout being created by the nuke (Default: true)
EMP range: VALUE - Meters, area where the EMP effect will be effective, IF RADIUS IS 0 THEN EMP IS DISABLED! (Min. 600, to Max. 10000)
```

_EXAMPLES_
```sqf
CODE: [MissionPlacedOBJ,_Radius,_Bdamage,_weatherEffect,_radiation,_fallout,_EMPrange] remoteExec ["PHAN_fnc_alias_nuke", 0, true];
```

```sqf
EXAMPLE: [MissionPlacedOBJ,1000,true,true,true,true,600] remoteExec ["PHAN_fnc_alias_nuke", 0, true];
```