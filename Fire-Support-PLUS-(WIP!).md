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
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_122mm_Artillery_Rocket", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_122mm_Artillery_Rocket", 0, true];
```
```sqf
Barrage EXAMPLE: 
for "_bombi" from 1 to (_amount) do {

sleep 1;

_pos = (getpos MissionPlacedOBJ);
[_pos = (getpos MissionPlacedOBJ))] remoteExec ["PHAN_fnc_122mm_Artillery_Rocket", 0, true];

 };

};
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
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
_Radius : Effective Range of the Rods from God in Meters
```

_EXAMPLES_
```sqf
CODE: [_pos,_Radius] remoteExec ["PHAN_fnc_RodsFromGod", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos,100] remoteExec ["PHAN_fnc_RodsFromGod", 250, true];
```

### Napalm Bomb
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_Napalm_Bomb", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_Napalm_Bomb", 0, true];
```

### JDAM
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
_range : Range of destruction for the JDAM in Meters
_crater : True or False - Enable Crater?
```

_EXAMPLES_
```sqf
CODE: [_pos, _range, _crater] remoteExec ["PHAN_fnc_JDAM", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos, 250, true] remoteExec ["PHAN_fnc_JDAM", 0, true];
```

### Fireworks
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
_duration : seconds - how long the fireworks show should go for
```

_EXAMPLES_
```sqf
CODE: [_pos, _duration] remoteExec ["PHAN_fnc_Fireworks", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos, 60] remoteExec ["PHAN_fnc_Fireworks", 0, true];
```
### Cruise Missile
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_230mm_Venator_Cruise_Missile", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_230mm_Venator_Cruise_Missile", 0, true];
```

### 230mm Heat Seaking Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_230mm_Heat_Seeking", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_230mm_Heat_Seeking", 0, true];
```

### 230mm Mine / Rocket UXO
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_230mm_Mine", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_230mm_Mine", 0, true];
```

### 230mm Buckshot Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_230mm_Buckshot", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_230mm_Buckshot", 0, true];
```

### 230mm Fletchette Rocket
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] remoteExec ["PHAN_fnc_230mm_Fletchette", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_230mm_Fletchette", 0, true];
```

### Training Munitions
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - where Z is the height over the surface underneath, example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
[_pos] remoteExec ["PHAN_fnc_82mm_Training_Shell", 0, true];
[_pos] remoteExec ["PHAN_fnc_105mm_Training_Shell", 0, true];
[_pos] remoteExec ["PHAN_fnc_230mm_Training_Rocket", 0, true];
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] remoteExec ["PHAN_fnc_82mm_Training_Shell", 0, true]; //OR
[_pos] remoteExec ["PHAN_fnc_105mm_Training_Shell", 0, true]; //OR
[_pos] remoteExec ["PHAN_fnc_230mm_Training_Rocket", 0, true];
```

### Variable Nuke (Freestyle's nuke)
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

## Chemical Warfare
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
```