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