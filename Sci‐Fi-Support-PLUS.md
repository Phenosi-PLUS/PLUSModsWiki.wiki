# Functions

## Covenant
### Plasma Mortar / Storm
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "FC_Mortar_Test".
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
CODE: [target, "FC_Mortar_Test", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "FC_Mortar_Test", 250, 10, 1, {false}, 0, 2000, 150] spawn BIS_fnc_fireSupportVirtual;
```

### Needle Storm
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "OPTRE_FC_HeavyPlasma_Bolt_AAG".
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
CODE: [target, "OPTRE_FC_HeavyPlasma_Bolt_AAG", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "OPTRE_FC_HeavyPlasma_Bolt_AAG", 250, 200, 0.1, {false}, 0, 2000, 500] spawn BIS_fnc_fireSupportVirtual;
```

## UNSC
### Shredder Cannon
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "OPTRE_B_20mm_HEIAP".
radius: Number - (Optional, default 100) radius of target area in meters
rounds: Number - (Optional, default 10) number of rounds to be fired
delay: Array or Number - (Optional, default 0.04) delay between rounds
conditionEnd: Code - (Optional, default { false }) Condition to end bombardment before all rounds are fired``
safezone: Number - (Optional, default 0) Safezone radius - minimal distance from the target position where shells may be directed at
alt: Number - (Optional, default 2000) Altitude where the shell will be created
speed: Number - (Optional, default 500) Descending velocity, in m/s. Default is 150, if you use flare as ammo, set it to lower value (1-5) to let it fall down slowly
```

_EXAMPLES_
```sqf
CODE: [target, "OPTRE_B_20mm_HEIAP", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "OPTRE_B_20mm_HEIAP", 250, 10, 0.04, {false}, 0, 2000, 500] spawn BIS_fnc_fireSupportVirtual;
```

## Flood
### WIP

## Star Wars
### WIP

## Warhammer 40K
### Stormshard Mortar Strike
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "TIOW_StormShard_Round".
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
CODE: [target, "TIOW_StormShard_Round", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "TIOW_StormShard_Round", 250, 1, 1, {false}, 0, 2000, 150] spawn BIS_fnc_fireSupportVirtual;
```

### Hydra Storm
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "TIOW_HydraCannon_Rnd".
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
CODE: [target, "TIOW_HydraCannon_Rnd", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "TIOW_HydraCannon_Rnd", 100, 100, 0.1, {false}, 0, 2000, 500] spawn BIS_fnc_fireSupportVirtual;
```

### Punisher Volley
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "TIOW_HydraCannon_Rnd".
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
CODE: [target, "TIOW_HydraCannon_Rnd", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "TIOW_PunisherGatlingCannon_Rnd", 100, 100, 0.05, {false}, 0, 2000, 500] spawn BIS_fnc_fireSupportVirtual;
```

### Plasma Strike
_SYNTAX_

```sqf
target: [Position], [Object] or [String] - Target position, can be object, position or marker name
ammo: String - we use "TIOW_IG_PlasmaCannon_Rnd".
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
CODE: [target, "TIOW_IG_PlasmaCannon_Rnd", radius, rounds, delay, conditionEnd, safezone, alt, speed] spawn BIS_fnc_fireSupportVirtual;
```

```sqf
EXAMPLE: [MissionPlacedOBJ, "TIOW_IG_PlasmaCannon_Rnd", 100, 1, 1, {false}, 0, 1500, 150] spawn BIS_fnc_fireSupportVirtual;
```

## Half-life
### WIP
