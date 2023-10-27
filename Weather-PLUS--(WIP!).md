# Functions

### Player fog
_SYNTAX_

```sqf
_duration: Duration in seconds.
```

_EXAMPLES_
```sqf
CODE: [_duration] call PHEN_fnc_player_fog;
```

```sqf
EXAMPLE:
[60] call PHEN_fnc_player_fog;
```

### Mountain fog
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHEN_fnc_MountainFog;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHEN_fnc_MountainFog;
```

### Rock slide
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_Damage : Boolean can either be true or False. - If enabled big destructive boulders will be generated, otherwise is all all dust and particles
_Amount : Number - Number of boulders you want to create (default: 40)
_Speed : Number - Speed of the Real Rocks, tweak it based on terrain condition where you want the slide to be created (default: 20)
_PARSpeed : Number - Speed of the Fake Rocks, tweak it based on terrain condition where you want the slide to be created (default: 15)
_Bounce : Number - How high the rocks bounce after they hit the ground (default: 7)
_Direction : Number - The Direction the Rocks will fly in, use BEARINGS from the Compass. USE THIS REFERENCE: N=359 E=91 S=181 W=271
```

_EXAMPLES_
```sqf
CODE: [_pos,_Damage,_Amount,_Speed,_PARSpeed,_Bounce,_Direction] call PHEN_fnc_Rockslide;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos,true,40,20,15,7,45] call PHEN_fnc_Rockslide;
```

### 230mm Meteor
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHEN_fnc_230mm_Meteor;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHEN_fnc_230mm_Meteor;
```

### 115mm Meteor
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHEN_fnc_115mm_Meteor;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHEN_fnc_115mm_Meteor;
```

### Dust Devil
_SYNTAX_

```sqf
_delay : Number - delay in seconds between dust devil occurence that spawns around a random player
```

_EXAMPLES_
```sqf
CODE: [_delay] remoteExec ["PHEN_fnc_devil_dust", 0, true];
```

```sqf
EXAMPLE:
[180] remoteExec ["PHEN_fnc_devil_dust", 0, true];
```

### Wind Gust
_SYNTAX_

```sqf
_delay : Number - delay in seconds between dust devil occurence that spawns around a random player
```

_EXAMPLES_
```sqf
CODE: [_delay] remoteExec ["PHEN_fnc_wind_gust", 0, true];
```

```sqf
EXAMPLE:
[180] remoteExec ["PHEN_fnc_wind_gust", 0, true];
```

### Dust in Suspension
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHEN_fnc_DustInSuspension;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHEN_fnc_DustInSuspension;
```

### Thunder Storm
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_pos] call PHEN_fnc_ThunderStorm;
```

```sqf
EXAMPLE:
_pos = (getpos MissionPlacedOBJ);
[_pos] call PHEN_fnc_ThunderStorm;
```

### Tornado
_CODE/EXAMPLES_
```sqf
// START TORNADO
[] call PHEN_fnc_Tornado

//DELETE TORNADO
[] call PHEN_fnc_Reset_Tornado;
```

### Snow Storm
_SYNTAX_

```sqf
_snowfall : Boolean can either be true or False. - Enable Snow? (default: true)
_duration_storm : Number - life time of the SNOW STORM expressed in seconds (default: 180)
_ambient_sounds_al : Number - A number to set the random frequency for played ambient sounds (default: 15)
_breath_vapors : Boolean can either be true or False. - If true you will see breath vapors for all units (default: false)
_snow_burst : Number - If higher than '0' burst of snow will be generated at intervals based on your value (default: 7)
_effect_on_objects : Boolean can either be true or False. - Occasionally a random object will be pushed by the wind during the snow burst (default: false)
_vanilla_fog : Boolean can either be true or False. - Vanilla fog will be managed by the module, otherwise the editor's values will be used (default: false)
_no_snow_indoor : Boolean can either be true or False. (default: true)
_local_fog : Boolean can either be true or False. - If true particles will be used to create sort of waves of fog and snow (default: false)
_intensifywind : Boolean can either be true or False. - The wind will blow with force otherwise default value from 3DEN (default: false)
_unitsneeze : Boolean can either be true or False. - Random units will sneeze/caugh and will shiver when snow burst occurs (default: true)
```

_EXAMPLES_
```sqf
CODE: [_snowfall,_duration_storm,_ambient_sounds_al,_breath_vapors,_snow_burst,_effect_on_objects,_vanilla_fog,_no_snow_indoor,_local_fog,_intensifywind,_unitsneeze] remoteExec ["PHEN_fnc_al_snow", 0, true];
```

```sqf
EXAMPLE:
[true,180,15,true,7,true,false,true,true,false,false] remoteExec ["PHEN_fnc_al_snow", 0, true];
```

### Snowfall
_CODE/EXAMPLES_
```sqf
// START Snowfall
[] call PHEN_fnc_Snowfall;

//DELETE Snowfall
[] call PHEN_fnc_Reset_Snowfall;
```