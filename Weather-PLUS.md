# Functions

### Low fog
_SYNTAX_

```sqf
_object: Object: Best to run the code on the init box of an invisible helipad (reference the object using `this`)
_maincolor: Color: RBG (Default [1,1,1])
```

_EXAMPLES_
```sqf
CODE:
_object setVariable ["AL_lowfog_ON", true, true];
[[_object, _maincolor], "\WeatherPLUS\Functions\AL_localfog\low_fog.sqf"] remoteExec ["execVM", 0, true];
```

```sqf
EXAMPLE:
// Setting a variable on object created, could be used to delete at once all Land_HelipadEmpty_F with this variable
this setVariable ["AL_lowfog_ON", true, true];
[[this, [1,1,1]], "\WeatherPLUS\Functions\AL_localfog\low_fog.sqf"] remoteExec ["execVM", 0, true];
```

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

### Monsoon
_SYNTAX_

```sqf
_direction_monsoon : Number - From 0 to 360, direction towards the wind blows expressed in compass degrees. USE THIS REFERENCE: N=359 E=91 S=181 W=271
_duration_monsoon : Number - life time of the monsoon expressed in seconds (default: 920)
_effect_on_objects : Boolean can either be true or False. - occasionally a random object will be pushed by the wind during the wind gusts (default: true)
_debris : Boolean can either be true or False. - Make it false if you dont want branches and stuff flying around (default: true)
_fog_rain :Boolean can either be true or False. - fog around players will be generated out of particles (default: true)
_rain_drops : Boolean can either be true or False. - rain drops around players will be generated (default: true)
_thunder : Boolean can either be true or False. - you will hear thunders and see lights otherwise only vanilla thunder will be present. (default: true)
_delay_thunder : Number - a delay in seconds will be generated between thunders (default: 60)
```

_EXAMPLES_
```sqf
CODE: [_direction_monsoon, _duration_monsoon, _effect_on_objects,_debris,_fog_rain,_rain_drops,_thunder,_delay_thunder] call PHEN_fnc_Monsoon;
```

```sqf
EXAMPLE:
[45,920,true,true,true,true,true,60] call PHEN_fnc_Monsoon;
```

### Dust Storm
_SYNTAX_

```sqf
_direction_monsoon : Number - From 0 to 360, direction towards the wind blows expressed in compass degrees. USE THIS REFERENCE: N=359 E=91 S=181 W=271
_duration_monsoon : Number - life time of the duststorm expressed in seconds (default: 600)
_effect_on_objects : Boolean can either be true or False. - occasionally a random object will be pushed by the wind (default: true)
_wall_of_dust : Boolean can either be true or False. - A wall of dust is created, slowly rolling over in the set direction (default: true)
_lethal_wall :Boolean can either be true or False. - The wall of dust becomes destructive (default: false)
_visibility : Boolean can either be true or False. - As higher the number is as lower the visility and viceversa (default: 0.5)
```

_EXAMPLES_
```sqf
CODE: [_direction_duststorm,_my_dust_storm_duration,_effect_on_objects,_wall_of_dust,_lethal_wall,_visibility] remoteExec ["PHEN_fnc_al_duststorm", 0, true];
```

```sqf
EXAMPLE:
[45,600,true,true,false,0.5] remoteExec ["PHEN_fnc_al_duststorm", 0, true];
```

### Falling Stars
_SYNTAX_

```sqf
_delay : Number - delay in seconds between Fallinstar occurence that spawns around a random player (default: 60)
_delay2 : Number - Random delay modifier in seconds between Falling star occurence that spawns around a random player, HOWEVER You can leave this at '1' to Disable. (default: 120)
```

_EXAMPLES_
```sqf
//START Falling Stars
[_delay,_delay2] call PHEN_fnc_Falling_Stars;

//STOP Falling Stars
[] call PHEN_fnc_Reset_Falling_Stars;
```

```sqf
EXAMPLE:
//START Falling Stars
[60,120] call PHEN_fnc_Falling_Stars;

//STOP Falling Stars
[] call PHEN_fnc_Reset_Falling_Stars;
```

### Meteor Storm
_SYNTAX_

```sqf
_delay : Number - delay in seconds between Meteor Storm occurence that spawns around a random player (default: 60)
_delay2 : Number - Random delay modifier in seconds between Meteor Storm occurence that spawns around a random player, HOWEVER You can leave this at '1' to Disable. (default: 120)
```

_EXAMPLES_
```sqf
//START Falling Stars
[_delay,_delay2] call PHEN_fnc_MeteorStorm;

//STOP Falling Stars
[] call PHEN_fnc_Reset_MeteorStorm;
```

```sqf
EXAMPLE:
//START Falling Stars
[60,120] call PHEN_fnc_MeteorStorm;

//STOP Falling Stars
[] call PHEN_fnc_Reset_MeteorStorm;
```

### Volcano
_SYNTAX_

```sqf
_pos : [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_crater_radius: Number - meters, diameter for crater so you can adapt it to the choosen hill, recommended ar least 50 meters or more (default: 100)
_delay_eruptions: Number - delay in seconds between eruptions, if the delay is smaller than 0 erruptions will be disabled (default: 30)
_enable_crater_lava : If true SFX for caldera will be generated (default: true)
_enable_lightning : If true lightning bolts will randomly show up in the smoke cloud (default: true)
_enable_lava_flow : WIP!!! DON'T Use! (default: false)
_lethal : If true units too close to crater will die, also units inside the crater will be killed (default: true)
```

_EXAMPLES_
```sqf
//START Volcano
[_pos,_crater_radius,_delay_eruptions,_enable_crater_lava,_enable_lightning,_enable_lava_flow,_lethal] call PHEN_fnc_Volcano;

//STOP Volcano
[] call PHEN_fnc_Reset_Volcano;
```

```sqf
EXAMPLE:
//START Volcano
_pos = (getpos MissionPlacedOBJ);
[_pos,100,30,true,true,false,true] call PHEN_fnc_Volcano;

//STOP Volcano
[] call PHEN_fnc_Reset_Volcano;
```