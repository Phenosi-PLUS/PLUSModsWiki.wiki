# **DISCLAIMER!**
This page may not always be up to date!
If you have a request for a module to be added Ping me on the modding discord.
# Functions
## FTL System
### Jump Ship in
_SYNTAX_
```sqf
_position: [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_altitude: Number - (default 750)
_ship: Classname (str) - classname of the ship you want to jump in, example: "COV_CCS".
_side: [Array] - The side the ship will be on, Example: [west], [east], [resistance] or [civilian];
```

_EXAMPLES_
```sqf
CODE: _Createdship = [_position, _direction, _Altitude, _Ship, _side] call SciFiSupportPLUS_fnc_JumpShipIn;

Example: 
_position = (getpos _MissionplacedOBJ);
_Createdship = [_position, 45, 750, "COV_CCS", [civilian]] call SciFiSupportPLUS_fnc_JumpShipIn;
```
### Make Ship Moveable
> **Note:** Ships not spawned with the `Jump Ship In` module or function must run this first.

_SYNTAX_
```sqf
_Ship: Argument - References the ship
_side: [Array] - The side the ship will be on, Example: [west], [east], [resistance] or [civilian];
```

_EXAMPLES_
```sqf
CODE: [_ShipObject, _side] call ScifiSupportPLUS_fnc_MakeShipmoveable;

Example: 
// Select the ship.
_Ship = _myship;
OR can also be global
_Ship = myship1;

//EXAMPLE: initbox of an 3DEN placed ship.
myship1 = [this, [civilian]] call ScifiSupportPLUS_fnc_MakeShipmoveable;
```

### Jump Ship Out
_SYNTAX_
```sqf
Object: Argument - Reference to the ship that needs to jump out.
```

_EXAMPLES_
```sqf
CODE: [_object] call ScifiSupportPLUS_fnc_JumpOut;

Example: 
_object = _MissionplacedOBJ;
[_object] call ScifiSupportPLUS_fnc_JumpOut;
```
### Move Ship
> **Note:** You can use the ZEN context menu 'Move Ship' or 'Move Ship' Module (under [Scifi+] FTL system) in ZEUS or the script function below.
OR use the code below.

_SYNTAX_
```sqf
_Shiptomove: Argument - References the ship
_positiontomoveShip: [Array] format [PositionATL] - Example: _pos = (getposATL _this);
_altitude: Number (There is no default as it depends on the height you set for you own ship earlier)
```

_EXAMPLES_
```sqf
CODE: [_Shiptomove, _positiontomoveShip, _altitude] call ScifiSupportPLUS_fnc_moveShip_Scripted;

Example: 
// Select the ship.
_Shiptomove = _myship;
OR can also be global
_Shiptomove = myship1;

// Get the position of the where you want the ship to move.
_position = (getposATL _MissionplacedOBJ);

//Run the move function.
[_Shiptomove, _positiontomoveShip, _altitude] call ScifiSupportPLUS_fnc_moveShip_Scripted;
```

### Crash Ship
_SYNTAX_
```sqf
_object: Argument - References the ship
_position: [Array] format [PositionATL] - Example: _pos = (getposATL _this);
```

_EXAMPLES_
```sqf
CODE: [_object, _position] call ScifiSupportPLUS_fnc_CrashShip_Scripted;

Full Example:
// Select the ship.
_object= _myship;
OR can also be global
_object= myship1;

//position where to crash
_position = (getposATL _something);
OR do it based on the ship (just crashes forward from where it currently is)
_CoreOBJ = _object getVariable "ScifiSupportPLUS_ship_CoreOBJ";
_initPos = (_CoreOBJ modeltoWorld [500, 1000, 0]);
_position = [(_initPos # 0), (_initPos # 1), 0];

//Run the Crash function.
[_object, _position] call ScifiSupportPLUS_fnc_CrashShip_Scripted;
```
## Resupply Pods
### Resupply Pods for every theme.

Sci-fi PLUS Resupply system - Will spawn a pod in the sky or on the ground with an ammo, medical and explosive/rockets resupply for one squad (max ~16 players), All the items are based on players in the mission and what they are currently using.
 
_SYNTAX_
```sqf
_position: [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_height: Number - (default 200) This Will not take effect if set to '0', if set to '0', the "pod" is spawned on ground instantly.
_addAmmo: Boolean - IF true,Add Ammo based on players present in the mission
_AddMedicalitems: Boolean - IF true, Add Medical Items based on players present in the mission
_Addexplosives: Boolean - IF true, Add Explosives (includes Rockets!) based on players present in the mission
_RemoveGrenades: Boolean - IF true, Remove Grenades to ensure there are no Bad Grenade incidents!
_podtype: Classname (str) - classname of the "pod" you want to drop.
Classname Examples:
> For Covenant we use, "COV_Supply_Pod_CLOSED"
> For UNSC/Innies we use "OPTRE_ammo_SupplyPod_Empty"
_who: We basically only use 'allplayers' for this, we want to scan the gear of players after all.
```

_EXAMPLES_
```sqf
CODE: [_position, _height, _addammo, _AddMedicalitems, _Addexplosives, _RemoveGrenades, _podtype, _who] call PHAN_ScifiSupportPlus_fnc_Resupply_Pod;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, 200, true, true, true, false, "COV_Supply_Pod_CLOSED", allplayers] call PHAN_ScifiSupportPlus_fnc_Resupply_Pod;
```

## UNSC
### Archer missile / Barrage
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODES:
// Single Missile
[_position] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile;
//Missile Barrage
[_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile_Barrage;

Example: 
//Single Archer Missile
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile;

//Archer Missile Barrage
_position = (getpos _MissionplacedOBJ);
[_position, 100, 12] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile_Barrage;
```

### Orbital Autocannon
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_OPTRE_Orbital_Autocannon;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, 50, 100] call PHAN_ScifiSupportPlus_fnc_OPTRE_Orbital_Autocannon;
```

### Shredder Cannon
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_OPTRE_ShredderCannon;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, 100,300] call PHAN_ScifiSupportPlus_fnc_OPTRE_ShredderCannon;
```
### Armed Frigate
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Ship_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_altitude: Number - (default 750)
_ship: Classname (str) - classname of the ship you want to jump in, example: "OPTRE_Frigate_UNSC".
_Exitoptions : 0 = "Retreat (Jump out)", 1 = "Crash Ship"
```

_EXAMPLES_
```sqf
CODE:
_Createdship = [_position, _Ship_direction, _Altitude, _Ship, _Exitoptions] call PHAN_ScifiSupportPlus_fnc_UNSC_ArmedFrigate;

Example: 
_position = (getpos _MissionplacedOBJ);
_Createdship = [_position, 90, 750, "OPTRE_Frigate_UNSC", 0] call PHAN_ScifiSupportPlus_fnc_UNSC_ArmedFrigate;
```
### MAC Strike
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_ship: Classname (str) - classname of the ship you want to jump in, example: "OPTRE_Frigate_UNSC".
_EndWithJumpOut : Boolean - IF true, Jump out ship afterwards
```

_EXAMPLES_
```sqf
CODE:
[_position, _Ship_direction, _Ship, _EndwithJumpOut] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, 90, "OPTRE_Frigate_UNSC", true] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike;
```
### MAC Strike (No ship)
_SYNTAX_
```sqf
_positionASL: [Array] - Example: _pos = (getposASL _this);
```

_EXAMPLES_
```sqf
CODE:
[_positionASL] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike_NoShip;

Example: 
_position = (getposASL _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike_NoShip;
```
### Squad drop pod (UNSC)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Desert Camo
> 1 is Marines (HCW) Camo
> 2 is Marines Camo
> 3 is Olive Camo
> 4 is Snow Camo
> 5 is Tropical Camo
> 6 is Urban Camo
> 7 is Woodland Camo
> 8 is Custom unit (addon settings)
```

_EXAMPLES_
```sqf
CODE:
[_position,_dropside,_selection] call PHAN_ScifiSupportPlus_fnc_OPTRE_SquadDropPod;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,[west],1] call PHAN_ScifiSupportPlus_fnc_OPTRE_SquadDropPod;
```
### Pelican Vehicle Drop
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Aircraft: Classname (str) - classname of the aircraft you want to use, example: "OPTRE_Pelican_unarmed".
_dropvehicle: Classname (str) - classname of the vehicle you want to drop in, example: "OPTRE_M12_FAV".
_addcrew: Boolean - IF true, Crew/units will be added to the dropped vehicle.
_InsertDistance: Value - Distance in meters for how far away the aircraft will spawn.
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_IsCaptive: Boolean - IF true enter Safe passage mode, Apply modifications to aircraft and crew so they don't get shot down 
```

_EXAMPLES_
```sqf
CODE:
[_position,_Aircraft,_dropvehicle,_addcrew,_InsertDistance,_Ship_direction,_IsCaptive] call PHAN_ScifiSupportPlus_fnc_OPTRE_PelicanVehicleDrop;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"OPTRE_Pelican_unarmed","OPTRE_M12_FAV",true,2000,45,false] call PHAN_ScifiSupportPlus_fnc_OPTRE_PelicanVehicleDrop;
```
### Structural Reinforcement
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_StructureToDrop: Classname (str) - classname of the Structure you want to use.
_sidetodrop: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_Structure_direction: Number - uses Compass bearings, see: [0, 45, 90, 135, 180, 225, 270, 315];
```

_EXAMPLES_
```sqf
CODE:
[_position,_StructureToDrop,_Structure_direction] call PHAN_ScifiSupportPlus_fnc_OPTRE_StructuralReinforcement;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"land_OPTRE_GuardShack",[west],45] call PHAN_ScifiSupportPlus_fnc_OPTRE_StructuralReinforcement;
```
### Orbital Vehicle Deployment
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_VehicleToDrop: Classname (str) - classname of the vehicle you want to drop.
_AddCrewToggle: Boolean - Enable to add crew/units to the dropped vehicle.
```

_EXAMPLES_
```sqf
CODE:
[_position,_VehicleToDrop,_AddCrewToggle] call PHAN_ScifiSupportPlus_fnc_OPTRE_OrbitalVehicleDeployment;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"OPTRE_M12R_AA",true] call PHAN_ScifiSupportPlus_fnc_OPTRE_OrbitalVehicleDeployment;
```
## Covenant
### Plasma Mortar
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaMortar;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,50,6] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaMortar;
```

### Plasma Storm
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaStorm;	

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,50,75] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaStorm;	
```

### Needle Storm
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_COV_NeedleStorm;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,50,75] call PHAN_ScifiSupportPlus_fnc_COV_NeedleStorm;	
```

### Plasma Lance Strike
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaLanceStrike;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaLanceStrike;
```

### Plasma Torpedo / Strike
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODES:
//Single Torpedo
[_position] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaTorpedo;
//Torpedo Strike
[_position, _radius, _Amount] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaTorpedoStrike;

Example:
//Single Torpedo
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaTorpedo;

//Torpedo Strike
_position = (getpos _MissionplacedOBJ);
[_position, 50, 10] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaTorpedoStrike;
```

### Plasma Bomb
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the explosion in Meters.
```

_EXAMPLES_
```sqf
CODE:
[_position, _radius] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaBomb;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaBomb;
```
### Light drop pod
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Minor elite
> 1 is Major elite
> 2 is Spec Ops elite
> 3 is Field Marshal elite
> 4 is Ultra elite
> 5 is Zealot elite
> 6 is Honor Guard elite
> 7 is WBK: HALO elites
> 8 is Sword Elite (IMS)
> 9 - | Placeholder
> 10 - Custom unit (addon settings)
> 11 - | Placeholder
```

_EXAMPLES_
```sqf
CODE:
[_position, _dropside,_selection] call PHAN_ScifiSupportPlus_fnc_COV_LightDropPod;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, [east],8] call PHAN_ScifiSupportPlus_fnc_COV_LightDropPod;
```
### Heavy drop pod
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Elites
> 1 is Jackals
> 2 is Grunts
> 3 is WBK: HALO
> 4 is Sword Elite (IMS)
> 5 is Mixed (No hunters)
> 6 is Hunter w/ Grunts
> 7 is Hunter Team (2)
> 8 is Mixed w/ Hunters
> 9 - | Placeholder
> 10 - Custom unit (addon settings)
> 11 - | Placeholder
```

_EXAMPLES_
```sqf
CODE:
[_position, _dropside,_selection] call PHAN_ScifiSupportPlus_fnc_COV_HeavyDropPod;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, [east],4] call PHAN_ScifiSupportPlus_fnc_COV_HeavyDropPod;
```
### Hunter drop pod
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Random Variant
> 1 | Custom unit (addon settings)
```

_EXAMPLES_
```sqf
CODE:
[_position, _dropside, _selection] call PHAN_ScifiSupportPlus_fnc_COV_HunterDropPod;


Example: 
_position = (getpos _MissionplacedOBJ);
[_position, [east], 0] call PHAN_ScifiSupportPlus_fnc_COV_HunterDropPod;
```
### Structural Reinforcement
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_StructureToDrop: Classname (str) - classname of the Structure you want to use.
_sidetodrop: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_Structure_direction: Number - uses Compass bearings, see: [0, 45, 90, 135, 180, 225, 270, 315];
```

_EXAMPLES_
```sqf
CODE:
[_position, _StructureToDrop,_sidetodrop,_Structure_direction] call PHAN_ScifiSupportPlus_fnc_COV_StructuralReinforcement;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"OPTRE_FC_Watchtower",[east],45] call PHAN_ScifiSupportPlus_fnc_COV_StructuralReinforcement;
```
### Spirit vehicle drop
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Aircraft: Classname (str) - classname of the aircraft you want to use.
_dropvehicle: Classname (str) - classname of the vehicle you want to drop in.
_addcrew: Boolean - IF true, Crew/units will be added to the dropped vehicle.
_InsertDistance: Value - Distance in meters for how far away the aircraft will spawn.
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_IsCaptive: Boolean - IF true enter Safe passage mode, Apply modifications to aircraft and crew so they don't get shot down 
```

_EXAMPLES_
```sqf
CODE:
[_position,_Aircraft,_dropvehicle,_addcrew,_InsertDistance,_Ship_direction,_IsCaptive] call PHAN_ScifiSupportPlus_fnc_COV_SpiritVehicleDrop;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"OPTRE_FC_Spirit","OPTRE_FC_Ghost",true,2000,45,false] call PHAN_ScifiSupportPlus_fnc_COV_SpiritVehicleDrop;
```
### Armed Cruiser
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Ship_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_altitude: Number - (default 750)
_ship: Classname (str) - classname of the ship you want to jump in, example: "COV_SDV".
_Exitoptions : 0 = "Retreat (Jump out)", 1 = "Crash Ship"
```

_EXAMPLES_
```sqf
CODE:
_Createdship = [_position, _Ship_direction, _Altitude, _Ship, _EndChoice] call PHAN_ScifiSupportPlus_fnc_COV_ArmedCruiser;

Example: 
_position = (getpos _MissionplacedOBJ);
_Createdship = [_position, 90, 750, "COV_SDV", 0] call PHAN_ScifiSupportPlus_fnc_COV_ArmedCruiser;
```

### Covenant Troop Deployment
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_dropside: Side - The side the spawned units will be on. Example, [east] (must be in Square brackets).
_HeavyPodSelection: Value - What type of Units to spawn.
> 0 is Elites
> 1 is Jackals
> 2 is Grunts
> 3 is WBK: HALO
> 4 is Sword Elite (IMS)
> 5 is Mixed (No hunters)
> 6 is Hunter w/ Grunts
> 7 is Hunter Team (2)
> 8 is Mixed w/ Hunters
> 9 - | Placeholder
> 10 - Custom unit (addon settings)
> 11 - | Placeholder
_AmountofHeavyPods: Number - Number of Heavy Drop Pods to deploy.
_LightPodSelection: Value - What type of Units to spawn.
> 0 is Minor elite
> 1 is Major elite
> 2 is Spec Ops elite
> 3 is Field Marshal elite
> 4 is Ultra elite
> 5 is Zealot elite
> 6 is Honor Guard elite
> 7 is WBK: HALO elites
> 8 is Sword Elite (IMS)
> 9 - | Placeholder
> 10 - Custom unit (addon settings)
> 11 - | Placeholder
_AmountofLightPods: Number - Number of Light Drop Pods to deploy.
_HunterPodSelection: Value - What type of Units to spawn.
> 0 is Random Variant
> 1 - Custom unit (addon settings)
_AmountofHunterPods: Number - Number of Hunter Drop Pods to deploy.
_EndWithJumpOut: Boolean - If true, the ship will leave after deploying the troops.
```

_EXAMPLES_
```sqf
CODE:
[_position, _direction, _dropside, _HeavyPodSelection, _AmountofHeavyPods, _LightPodSelection, _AmountofLightPods, _HunterPodSelection, _AmountofHunterPods, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_TroopDeployment;

Example: 
_position = (getpos _MissionplacedOBJ);
_direction = 90;
_dropside = [east];
_HeavyPodSelection = "Elites";
_AmountofHeavyPods = 3;
_LightPodSelection = "Spec Ops";
_AmountofLightPods = 4;
_HunterPodSelection = 0;
_AmountofHunterPods = 1;
_EndWithJumpOut = true;

[_position, _direction, _dropside, _HeavyPodSelection, _AmountofHeavyPods, _LightPodSelection, _AmountofLightPods, _HunterPodSelection, _AmountofHunterPods, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_TroopDeployment;
```

### Covenant QRF Deployment
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_dropside: Side - The side the spawned units will be on. Example, [east] (must be in Square brackets).
_LightPodSelection: Value - What type of Units to spawn.
> 0 is Minor elite
> 1 is Major elite
> 2 is Spec Ops elite
> 3 is Field Marshal elite
> 4 is Ultra elite
> 5 is Zealot elite
> 6 is Honor Guard elite
> 7 is WBK: HALO elites
> 8 is Sword Elite (IMS)
> 9 - | Placeholder
> 10 - Custom unit (addon settings)
> 11 - | Placeholder
_AmountofLightPods: Number - Number of Light Drop Pods to deploy.
_AmountofBanshees: Number - Number of Banshees to deploy.
_EndWithJumpOut: Boolean - If true, the ship will leave after deploying the troops.
```

_EXAMPLES_
```sqf
CODE:
[_position, _direction, _dropside, _LightPodSelection, _AmountofLightPods, _AmountofBanshees, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_QRF_Deployment;

Example: 
_position = (getpos _MissionplacedOBJ);
_direction = 90;
_dropside = [east];
_LightPodSelection = 8;
_AmountofLightPods = 8;
_AmountofBanshees = 2;
_EndWithJumpOut = true;

[_position, _direction, _dropside, _LightPodSelection, _AmountofLightPods, _AmountofBanshees, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_QRF_Deployment;
```

### Glassing Strike
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_destructionradius: Value - Radius of entire glassed area in meters, buildings get damaged.
_Killradius: Value - Units/Buildings area in merters that will be completely vaporized!
_EndWithJumpOut : Boolean - IF true, Jump out ship afterwards
```

_EXAMPLES_
```sqf
CODE:
[_position, _Ship_direction,_destructionradius,_Killradius,_EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_GlassingStrike;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,45,1000,500,true] call PHAN_ScifiSupportPlus_fnc_COV_GlassingStrike;
```
### Scarab Drop
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_shipType: Classname (str) - classname of the ship you want to jump in, example: "COV_CCS".
_ScarabType: Classname (str) - The type of Scarab that will be deployed by aircraft, example: "OPTRE_FC_Scarab_Hull_Base".
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
```

_EXAMPLES_
```sqf
CODE:
[_position, _Direction,_shipType,_ScarabType,_dropside] call PHEN_fnc_COV_ScarabDrop;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position, 45, "COV_CCS", 'OPTRE_FC_Scarab_Hull_Base', [east]] call PHEN_fnc_COV_ScarabDrop;
```

## Flood
### Spore pod (infectious!)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_Flood_SporePod;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_Flood_SporePod;
```

### Dispersal pod
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Human Flood
> 1 is Covenant Flood
> 2 is Infection forms
> 3 is Flood Carriers
> 4 is Mixed Flood
_linger: Boolean (Default: False) - The pod will stay and spawn units until destroyed.
```

_EXAMPLES_
```sqf
CODE:
[_position,_dropside,_selection,_linger] call PHAN_ScifiSupportPlus_fnc_Flood_DispersalPod;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,[east],0,false] call PHAN_ScifiSupportPlus_fnc_Flood_DispersalPod;
```

## Star Wars
### LAAT/C vehicle drop
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Aircraft: Classname (str) - classname of the aircraft you want to use.
_dropvehicle: Classname (str) - classname of the vehicle you want to drop in.
_addcrew: Boolean - IF true, Crew/units will be added to the dropped vehicle.
_InsertDistance: Value - Distance in meters for how far away the aircraft will spawn.
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_IsCaptive: Boolean - IF true enter Safe passage mode, Apply modifications to aircraft and crew so they don't get shot down 
```

_EXAMPLES_
```sqf
CODE:
[_position, _Aircraft,_dropvehicle,_addcrew,_InsertDistance,_Ship_direction,_IsCaptive] call PHAN_ScifiSupportPlus_fnc_SW_LAATcVehicleDrop;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"lsd_heli_laatc","3AS_Saber_M1",true,2000,45,false] call PHAN_ScifiSupportPlus_fnc_SW_LAATcVehicleDrop;
```

### HMP vehicle drop
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Aircraft: Classname (str) - classname of the aircraft you want to use.
_dropvehicle: Classname (str) - classname of the vehicle you want to drop in.
_addcrew: Boolean - IF true, Crew/units will be added to the dropped vehicle.
_InsertDistance: Value - Distance in meters for how far away the aircraft will spawn.
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_IsCaptive: Boolean - IF true enter Safe passage mode, Apply modifications to aircraft and crew so they don't get shot down 
```

_EXAMPLES_
```sqf
CODE:
[_position, _Aircraft,_dropvehicle,_addcrew,_InsertDistance,_Ship_direction,_IsCaptive] call PHAN_ScifiSupportPlus_fnc_SW_LAATcVehicleDrop;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"3AS_HMP_Transport","3AS_AAT",true,2000,45,false] call PHAN_ScifiSupportPlus_fnc_SW_LAATcVehicleDrop;
```

### Droid Dispenser (CIS)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Basic droids
> 1 is Geonosis Camo
> 2 is Training
> 3 is WBK: Droids
> 4 is Mixed
> 5 - Custom unit (addon settings)
_linger: Boolean (Default: False) - The pod will stay and spawn units until destroyed.
```

_EXAMPLES_
```sqf
CODE:
[_position,_dropside,_selection,_linger] call PHAN_ScifiSupportPlus_fnc_SW_DroidDispenser;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,[east],3,false] call PHAN_ScifiSupportPlus_fnc_SW_DroidDispenser;
```

### Ion Cannon

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_SW_IonCannon;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_SW_IonCannon;
```

### Turbo Laser (or Volley)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
//single Turbo Laser
[_position] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaser;
//Volley of Turbo Lasers
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaserVolley;

Example: 
//single Turbo Laser
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaser;

//Volley of Turbo Lasers
_position = (getpos _MissionplacedOBJ);
[_position,100,3] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaserVolley;
```

### Blaster Volley
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
//HE Blaster Volley (Blue)
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue_HE;
//Blaster Volley (Red)
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue;

//HE Blaster Volley (Red)
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red_HE;
//Blaster Volley (Red)
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red;

Example: 
//HE Blaster Volley (Blue)
_position = (getpos _MissionplacedOBJ);
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue_HE;
//Blaster Volley (Red)
_position = (getpos _MissionplacedOBJ);
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue;

//HE Blaster Volley (Red)
_position = (getpos _MissionplacedOBJ);
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red_HE;
//Blaster Volley (Red)
_position = (getpos _MissionplacedOBJ);
[_position, _radius,_amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red;
```

## Warhammer 40K
### Necron Teleporter
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Necron_Spawner;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Necron_Spawner;
```

### Daemon Teleporter
> **Note:** Single units (_amount = 1) and groups of spawned units (_amount = 2+) will show different scaling VFX/SFX

**_SYNTAX_**
```sqf
_position: Array - Position where the units will spawn.
_side: Array - Side of the spawned units. Options: [west], [east], [resistance], or [civilian].
_selection: Number - Type of units to spawn. Options include:
  > 0 - Bloater (Boomer)
  > 1 - Leapers & Screamers
  > 2 - Corrupted
  > 3 - Smasher (Spewer)
  > 4 - Smasher (Hell Spawn)
  > 5 - Smasher (Normal)
  > 6 - Goliath
  > 7 - Mixed (No Smashers)
  > 8 - Mixed (With Smashers)
  > 9 - | Placeholder
  > 10 - Custom unit (addon settings)
  > 11 - | Placeholder
_amount: Number - Number of units to spawn.
```

**_EXAMPLES_**
```sqf
// Spawn 5 Hell Spawn Smashers
_position = getPos _MissionPlacedOBJ;
[_position, [east], 4, 5] call PHEN_fnc_daemon_Teleporter;
```

### Aircraft Vehicle drop
> **Note:** Cinerous (or Valkyrie)

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Aircraft: Classname (str) - classname of the aircraft you want to use, example: "REFORT_Helicoptor_Base".
_dropvehicle: Classname (str) - classname of the vehicle you want to drop in.
_addcrew: Boolean - IF true, Crew/units will be added to the dropped vehicle.
_InsertDistance: Value - Distance in meters for how far away the aircraft will spawn.
_direction: Number - direction the ship comes in from, uses compass bearings, see:
> 'N'- 0
> 'NE'- 45
> 'E'- 90 
> 'SE'- 135
> 'S'- 180
> 'SW'- 225 
> 'W'- 270
> 'NW'- 315
_IsCaptive: Boolean - IF true enter Safe passage mode, Apply modifications to aircraft and crew so they don't get shot down 
```

_EXAMPLES_
```sqf
CODE:
[_position,_Aircraft,_dropvehicle,_addcrew,_InsertDistance,_Ship_direction,_IsCaptive] call PHAN_ScifiSupportPlus_fnc_WH40K_VehicleDrop;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"REFORT_Helicoptor_Base","Vehicle_Classname",true,2000,45,false] call PHAN_ScifiSupportPlus_fnc_WH40K_VehicleDrop;
```

### Orbital Vehicle Deployment
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_ContainerToUse: Classname (str) - Clasname of the container that will be used
_VehicleToDrop: Classname (str) - classname of the vehicle you want to drop.
_AddCrewToggle: Boolean - Enable to add crew/units to the dropped vehicle.
```

_EXAMPLES_
```sqf
CODE:
[_position,_ContainerToUse,_VehicleToDrop,_AddCrewToggle] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalVehicleDeployment;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,'UNSC_Orbital_Crate_Imperium','B_Truck_01_transport_F',true] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalVehicleDeployment;
```

### Imperial Knight deployment

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_KnightToDrop: Classname - Classname of the Imperial knight you want to drop.
_AddCrewToggle: Boolean (Default: False) - NOT USED ATM, LEAVE FALSE!
_ActivedAi: Boolean (Default: true) - Runs webknight's code to start the knight once dropped.
_WeaponSelection: Value - What type of Units to spawn.
> 0 is BattleCanon (Default!)
> 1 is Gatling Cannon
> 2 is Plasma Decemator
> 3 is Thermal Lance
> 4 is Volcano Cannon
> 5 is Big Dakka (Ork)
```

_EXAMPLES_
```sqf
CODE: [_position, _KnightToDrop,_AddCrewToggle,_ActivedAi,_WeaponSelection] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalImperialKnightDeployment;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,"WBK_ImperialKnight_Dreadblade",false,true,0] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalImperialKnightDeployment;
```

### Armiger Knight deployment

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_KnightToDrop: Classname - Classname of the Imperial knight you want to drop.
_AddCrewToggle: Boolean (Default: False) - NOT USED ATM, LEAVE FALSE!
_ActivedAi: Boolean (Default: true) - Runs webknight's code to start the knight once dropped.
```

_EXAMPLES_
```sqf
CODE: [_position, _KnightToDrop,_AddCrewToggle,_ActivedAi] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalArmigerDeployment;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,"WBK_ImperialKnight_Dreadblade",false,true] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalImperialKnightDeployment;
```

### Bolter Storm

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_BolterStorm;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,25,100] call PHAN_ScifiSupportPlus_fnc_WH40K_BolterStorm;
```
### Stormshard Mortar Strike

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_StormshardMortarStrike;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,50,1] call PHAN_ScifiSupportPlus_fnc_WH40K_StormshardMortarStrike;
```
### Hydra Storm

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_HydraStorm;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,100,100] call PHAN_ScifiSupportPlus_fnc_WH40K_HydraStorm;
```

### Punisher Volley

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_PunisherVolley;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,100,100] call PHAN_ScifiSupportPlus_fnc_WH40K_PunisherVolley;
```

### Demolisher Strike

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_DemolisherStrike;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,100,100] call PHAN_ScifiSupportPlus_fnc_WH40K_DemolisherStrike;
```
### Autocannon Volley

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_AutocannonVolley;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,25,100] call PHAN_ScifiSupportPlus_fnc_WH40K_AutocannonVolley;
```

### Plasma Strike

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaStrike;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,25,1] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaStrike;
```

### Titan Plasma Strike (Big)

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_Radius,_Amount] call PHAN_ScifiSupportPlus_fnc_WH40K_BigPlasmaStrike;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,25,1] call PHAN_ScifiSupportPlus_fnc_WH40K_BigPlasmaStrike;
```

### Plasma Bomb

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
```

_EXAMPLES_
```sqf
CODE:
[_position,_radius] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaBomb;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,50] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaBomb;
```

### 500lb Bomb

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_500lb_Bomb;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_500lb_Bomb;
```

### 1000lb Bomb

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_1000lb_Bomb;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_1000lb_Bomb;
```

### Hellstrike missile

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissile;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissile;
```

### Hellstrike missile barrage

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters.
_amount: Number - Number of munitions fired.
```

_EXAMPLES_
```sqf
CODE:
[_position,_radius,_amount] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissileBarrage;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,50,10] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissileBarrage;
```

### Lance Strike

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_LanceStrike;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_LanceStrike;
```

### Ork Rokk (drop Pod)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_selection: Value - What type of Units to spawn.
> 0 is Bad Moons
> 1 is Death Skulls
> 2 is Blood Axes
> 3 is Evil Sunz
> 4 is Freebooterz (unmarked)
```

_EXAMPLES_
```sqf
CODE:
[_position,_dropside,_selection] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Rokk;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,[east],0] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Rokk;
```

### Stompa Rocket

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Stompa_Rocket;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Stompa_Rocket;
```

### Atmospheric Incinerator Torpedo

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters. Does it matter? It is BBQ time!
```

_EXAMPLES_
```sqf
CODE:
[_position,_radius] call PHAN_ScifiSupportPlus_fnc_WH40K_AtmosphericIncineratorTorpedo;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,6000] call PHAN_ScifiSupportPlus_fnc_WH40K_AtmosphericIncineratorTorpedo;
```

### Virus Bomb

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the Firing area in Meters. Does it matter?
_VirusBombPhase2: Boolean - IF true, Enable to ignite to toxic gasses spread by the virus bomb, just to make sure everything is dead.
```

_EXAMPLES_
```sqf
CODE:
[_position,_radius,_VirusBombPhase2] call PHAN_ScifiSupportPlus_fnc_WH40K_VirusBomb;
```

```sqf
EXAMPLE: 
_position = (getpos _MissionplacedOBJ);
[_position,5000,false] call PHAN_ScifiSupportPlus_fnc_WH40K_VirusBomb;
```

### Structural Reinforcement
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_StructureToDrop: Classname (str) - classname of the Structure you want to use.
_sidetodrop: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
_Structure_direction: Number - uses Compass bearings, see: [0, 45, 90, 135, 180, 225, 270, 315];
```

_EXAMPLES_
```sqf
CODE:
[_position,_StructureToDrop,_sidetodrop,_Structure_direction] call PHAN_ScifiSupportPlus_fnc_WH40K_StructuralReinforcement;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,"TIOW_Skyshield",[west],45] call PHAN_ScifiSupportPlus_fnc_WH40K_StructuralReinforcement;
```

## Half-life
### HeadCrab Canister
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - The side the dropped units will be on, Example: [west], [east], [resistance] or [civilian];
```

_EXAMPLES_
```sqf
CODE:
[_position,_dropside] call PHAN_ScifiSupportPlus_fnc_Hl2_HeadCrab_Canister;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position,[resistance]] call PHAN_ScifiSupportPlus_fnc_Hl2_HeadCrab_Canister;
```

### Combine Mortar
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] spawn ScifiSupportPLUS_Combine_simp_arty;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position] spawn ScifiSupportPLUS_Combine_simp_arty;
```

### Combine Mortar (Barrage)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] spawn ScifiSupportPLUS_Combine_simp_arty_barrage;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position] spawn ScifiSupportPLUS_Combine_simp_arty_barrage;
```

### Combine Mortar (Gas)
_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE:
[_position] spawn ScifiSupportPLUS_Combine_simp_arty_gas;

Example: 
_position = (getpos _MissionplacedOBJ);
[_position] spawn ScifiSupportPLUS_Combine_simp_arty_gas;
```

### XEN Teleporter
> **Note:** Single units (_amount = 1) and groups of spawned units (_amount = 2+) will show different scaling VFX/SFX

**_SYNTAX_**
```sqf
_position: Array - Position where the units will spawn.
_side: Array - Side of the spawned units. Options: [west], [east], [resistance], or [civilian].
_selection: Number - Type of units to spawn. Options include:
  > 0 - Xen Infected
  > 1 - Antlion
  > 2 - Antlion Guardian
  > 3 - Antlions + Guardian
  > 4 - Bullsquid
  > 5 - Houndeye
  > 6 - Mixed (No Xen infected)
  > 7 - Mixed (No guardian)
  > 8 - Mixed
  > 9 - | Placeholder
  > 10 - Custom unit (addon settings)
  > 11 - | Placeholder
_amount: Number - Number of units to spawn.
```

**_EXAMPLES_**
```sqf
// Spawn 10 Antlions
_position = getPos _MissionPlacedOBJ;
[_position, [independent], 1, 10] call PHEN_fnc_XEN_Teleporter;
```

### Combine Teleporter
> **Note:** Single units (_amount = 1) and groups of spawned units (_amount = 2+) will show different scaling VFX/SFX

**_SYNTAX_**
```sqf
_position: Array - Position where the units will spawn.
_side: Array - Side of the spawned units. Options: [west], [east], [resistance], or [civilian].
_selection: Number - Type of units to spawn. Options include:
  > 0 - Strider
  > 1 - Hunter
  > 2 - Elite Synth
  > 3 - HLA: APF
  > 4 - HLA: Wallhammer
  > 5 - HL2: OTA soldier (AR2)
  > 6 - Assassin (Sniper)
  > 7 - Assassin (SMG)
  > 8 - Mixed (Half Life 2)
  > 9 - Mixed (Half Life: Alyx)
  > 10 - Mixed (Wasteland Patrol)
  > 11 - Mixed (Synths)
  > 12 - | Placeholder
  > 13 - Custom unit (addon settings)
  > 14 - | Placeholder
_amount: Number - Number of units to spawn.
```

**_EXAMPLES_**
```sqf
// Spawn 3 Striders
_position = getPos _MissionPlacedOBJ;
[_position, [west], 0, 3] call PHEN_fnc_Combine_Teleporter;
```
