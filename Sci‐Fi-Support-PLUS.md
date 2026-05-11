# **DISCLAIMER!**
This page may not always be up to date!
If you have a request for a module to be added, ping me on the modding discord.

# Scripted Functions
These are the underlying functions called by the Zeus modules. Mission-makers can call them directly in scripts, trigger conditions, init fields, or any other SQF context — no Zeus required.

---

## FTL Systems

### Jump Ship In

_SYNTAX_
```sqf
_position: [Array] format [PositionASL] - Example: _pos = (getpos _this);
_direction: Number - direction the ship comes in from, uses compass bearings:
> 'N'- 0
> 'NE'- 45
> 'E'- 90
> 'SE'- 135
> 'S'- 180
> 'SW'- 225
> 'W'- 270
> 'NW'- 315
_altitude: Number - (default 750)
_ship: Classname (str) - classname of the ship to jump in, example: "COV_CCS"
_side: [Array] - The side the ship will be on, example: [west], [east], [resistance], or [civilian]
```

_EXAMPLES_
```sqf
CODE: _Createdship = [_position, _direction, _altitude, _ship, _side] call SciFiSupportPLUS_fnc_JumpShipIn;

Example:
_position = getpos _MissionplacedOBJ;
_Createdship = [_position, 45, 750, "COV_CCS", [civilian]] call SciFiSupportPLUS_fnc_JumpShipIn;
```

---

### Jump Ship Out

_SYNTAX_
```sqf
_object: Argument - Reference to the ship that needs to jump out.
```

_EXAMPLES_
```sqf
CODE: [_object] call ScifiSupportPLUS_fnc_JumpOut;

Example:
_object = _MissionplacedOBJ;
[_object] call ScifiSupportPLUS_fnc_JumpOut;
```

---

### Support Ship (Activate)

Activates a jumped-in ship as a support ship: arms it with faction-appropriate missiles, optionally attaches extra turrets, sets custom HP, and defines what happens when the ship is destroyed.

_SYNTAX_
```sqf
_ship: Argument - The ship object returned by SciFiSupportPLUS_fnc_JumpShipIn
_targetInfantry: Boolean - If true, the ship will target infantry threats (default: false)
_targetVehicle: Boolean - If true, the ship will target vehicle threats, always targets other ships regardless (default: true)
_AddTurret: Boolean - If true, add extra turrets to the ship based on faction (default: false)
_SupportShip_ExtraTurret_amount: Number - How many extra turrets to add (default: 1)
_AddTurret_UseCustom: Boolean - If true, use the custom turret classname set in CBA addon options (default: false)
_SupportShip_CustomHP: Number - Custom HP for the support ship; uses CBA addon option by default
_deathCondition: Number - What happens when the ship's turret is killed:
> 0 - Crash Ship
> 1 - Retreat (Jump out)
```

_EXAMPLES_
```sqf
CODE: [_ship, _targetInfantry, _targetVehicle, _AddTurret, _SupportShip_ExtraTurret_amount, _AddTurret_UseCustom, _SupportShip_CustomHP, _deathCondition] call ScifiSupportPLUS_FTL_SupportShip;

Example:
_position = (getpos _MissionplacedOBJ);
_ship = [_position, 90, 750, "COV_CCS", [east]] call SciFiSupportPLUS_fnc_JumpShipIn;
[_ship, false, true, true, 2, false, 1000, 1] call ScifiSupportPLUS_FTL_SupportShip;
```

---

### Move Ship

> **Note:** You can also use the ZEN context menu 'Move Ship' or the 'Move Ship' module (under [Sci-Fi+] FTL Systems) in Zeus.

_SYNTAX_
```sqf
_Shiptomove: Argument - References the ship
_positiontomoveShip: [Array] format [PositionATL] - Example: _pos = (getposATL _this);
_altitude: Number - (No default, uses the ship's current altitude)
```

_EXAMPLES_
```sqf
CODE: [_Shiptomove, _positiontomoveShip, _altitude] call ScifiSupportPLUS_fnc_moveShip_Scripted;

Example:
_Shiptomove = myship1;
_position = (getposATL _MissionplacedOBJ);
[_Shiptomove, _position, 750] call ScifiSupportPLUS_fnc_moveShip_Scripted;
```

---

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
_object = myship1;

// Crash at a specific position
_position = (getposATL _MissionplacedOBJ);

// OR crash forward from the ship's current position
_CoreOBJ = _object getVariable "ScifiSupportPLUS_ship_CoreOBJ";
_initPos = (_CoreOBJ modeltoWorld [500, 1000, 0]);
_position = [(_initPos # 0), (_initPos # 1), 0];

[_object, _position] call ScifiSupportPLUS_fnc_CrashShip_Scripted;
```

---

### Support Ship (Fire-At-Target)

_SYNTAX_
```sqf
_ship: Argument - References the support ship
_targetInfantry: Boolean - If true, the ship will target infantry threats
_targetVehicle: Boolean - If true, the ship will target vehicle threats (always targets other ships regardless)
_positionOBJ: Object - An invisible target object placed at the desired engagement area
```

_EXAMPLES_
```sqf
CODE: [_ship, _targetInfantry, _targetVehicle, _positionOBJ] call ScifiSupportPLUS_FTL_SupportShip_FireAtTarget;

Example:
_positionOBJ = "CBA_O_InvisibleTargetAir" createVehicle (getPos _MissionplacedOBJ);
[myship1, false, true, _positionOBJ] call ScifiSupportPLUS_FTL_SupportShip_FireAtTarget;
```

---

### Support Ship (Patrol)

_SYNTAX_
```sqf
_ship: Argument - References the support ship
_altitude: Number - Altitude at which the ship will patrol
_radius: Number - Patrol radius around starting position in meters (ignored if _UseWorldGrid is true)
_UseWorldGrid: Boolean - If true, patrol points are generated across the entire map
_engageTargets: Boolean - If true, the ship will seek out and engage enemy support ships
```

_EXAMPLES_
```sqf
CODE: [_ship, _altitude, _radius, _UseWorldGrid, _engageTargets] spawn ScifiSupportPLUS_FTL_SupportShip_PatrolMap;

Example:
[myship1, 750, 2000, false, true] spawn ScifiSupportPLUS_FTL_SupportShip_PatrolMap;
```

---

### Support Ship (Disengage/Engage Toggle)

> **Note:** Toggles the support ship's AI targeting on or off. Call again to re-enable.

_SYNTAX_
```sqf
_object: Argument - References the support ship
```

_EXAMPLES_
```sqf
CODE: [_object] call ScifiSupportPLUS_FTL_SupportShip_DisengageEngageToggle;

Example:
[myship1] call ScifiSupportPLUS_FTL_SupportShip_DisengageEngageToggle;
```

---

## Resupply Pods

### Resupply Pod (Universal)

Spawns a resupply pod from the sky (or instantly on the ground) containing ammo, medical supplies, and explosives/rockets scaled to the number and loadouts of players in the mission.

_SYNTAX_
```sqf
_position: [Array] format [PositionAGLS] - Example: _pos = (getpos _this);
_height: Number - (default 200) Drop height. Set to 0 to spawn the pod directly on the ground.
_addAmmo: Boolean - If true, add ammo based on players present in the mission
_AddMedicalitems: Boolean - If true, add medical items based on players present in the mission
_Addexplosives: Boolean - If true, add explosives (includes rockets!) based on players present in the mission
_addCustom: Boolean - If true, add custom items as defined in the CBA addon settings
_RemoveGrenades: Boolean - If true, remove grenades to prevent accidents
_podtype: Classname (str) - classname of the container to use.
> UNSC: "OPTRE_ammo_SupplyPod_Empty"
> Covenant: "COV_Supply_Pod_CLOSED"
_who: Object array - Typically allplayers; used to scan player gear
```

_EXAMPLES_
```sqf
CODE: [_position, _height, _addammo, _AddMedicalitems, _Addexplosives, _addCustom, _RemoveGrenades, _podtype, _who] call PHAN_ScifiSupportPlus_fnc_Resupply_Pod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 200, true, true, true, false, false, "OPTRE_ammo_SupplyPod_Empty", allplayers] call PHAN_ScifiSupportPlus_fnc_Resupply_Pod;
```

---

### Resupply Pod Drop (WH40K / Imperium)

Extended version of the resupply pod for Warhammer 40K with additional Techmarine items and TFAR radio support.

_SYNTAX_
```sqf
_position: [Array] format [PositionAGLS]
_height: Number - Drop height. Set to 0 to spawn on the ground instantly.
_addAmmo: Boolean
_AddMedicalitems: Boolean
_Addexplosives: Boolean
_addCustom: Boolean
_Addtechmarine: Boolean - If true, add Techmarine items as defined in the config
_addradios: Boolean - If true, add a set of default TFAR radios (10x TFAR_anprc152)
_RemoveGrenades: Boolean
_CanisterToUse: Classname (str) - The container to use
_who: Object array - Typically allplayers
```

_EXAMPLES_
```sqf
CODE: [_position, _height, _addammo, _AddMedicalitems, _Addexplosives, _addCustom, _Addtechmarine, _addradios, _RemoveGrenades, _CanisterToUse, _who] call PHAN_ScifiSupportPlus_fnc_ResupplyPod_Drop;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 200, true, true, true, false, true, false, false, "SLA_ResupplyPod", allplayers] call PHAN_ScifiSupportPlus_fnc_ResupplyPod_Drop;
```

---

## UNSC

### Archer Missile (Single)

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile;
```

---

### Archer Missile Barrage

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the barrage area in meters
_amount: Number - Number of missiles fired
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile_Barrage;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 12] call PHAN_ScifiSupportPlus_fnc_OPTRE_Archermissile_Barrage;
```

---

### Orbital Autocannon

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the gun volley area in meters
_amount: Number - Number of rounds in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_OPTRE_Orbital_Autocannon;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 100] call PHAN_ScifiSupportPlus_fnc_OPTRE_Orbital_Autocannon;
```

---

### Shredder Cannon

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_radius: Number - Radius of the gun volley area in meters
_amount: Number - Number of rounds in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_OPTRE_ShredderCannon;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 300] call PHAN_ScifiSupportPlus_fnc_OPTRE_ShredderCannon;
```

---

### MAC Strike

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_Ship_direction: Number - Direction the ship comes from, uses compass bearings (0, 45, 90, 135, 180, 225, 270, 315)
_Ship: Classname (str) - Classname of the ship to use, example: "OPTRE_Frigate_UNSC"
_EndwithJumpOut: Boolean - If true, the ship jumps out after firing
```

_EXAMPLES_
```sqf
CODE: [_position, _Ship_direction, _Ship, _EndwithJumpOut] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 90, "OPTRE_Frigate_UNSC", true] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike;
```

---

### MAC Strike (No Ship)

_SYNTAX_
```sqf
_positionASL: [Array] - Example: _pos = (getposASL _this);
```

_EXAMPLES_
```sqf
CODE: [_positionASL] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike_NoShip;

Example:
_position = (getposASL _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_OPTRE_MACStrike_NoShip;
```

---

### Squad Drop Pod (UNSC)

_SYNTAX_
```sqf
_position: [Array] - Example: _pos = (getpos _this);
_dropside: [Array] - Side for the dropped units, example: [west], [east], [resistance], or [civilian]
_selection: Number - Camo/unit type:
> 0 - Desert
> 1 - Marines (HCW)
> 2 - Marines
> 3 - Olive
> 4 - Snow
> 5 - Tropical
> 6 - Urban
> 7 - Woodland
> 8 - Custom unit (CBA addon settings)
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection] call PHAN_ScifiSupportPlus_fnc_OPTRE_SquadDropPod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [west], 1] call PHAN_ScifiSupportPlus_fnc_OPTRE_SquadDropPod;
```

---

### Pelican Squad Insert (UNSC)

_SYNTAX_
```sqf
_dropside: [Array] - Side for the dropped units
_selection: Number - Camo/unit type (same options as Squad Drop Pod above)
_position: [Array] - Insertion position
_Aircraft: Classname (str) - Classname of the Pelican to use
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_dropside, _selection, _position, _Aircraft, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_SquadInsert;

Example:
_position = (getpos _MissionplacedOBJ);
[_dropside, 2, _position, "OPTRE_Pelican_unarmed", 3000, 90, false] call PHEN_ScifiSupportPlus_fnc_SquadInsert;
```

---

### Pelican Vehicle Drop (UNSC)

_SYNTAX_
```sqf
_position: [Array] - Delivery position
_Aircraft: Classname (str) - Classname of the Pelican to use, example: "OPTRE_Pelican_unarmed"
_dropvehicle: Classname (str) - Classname of the vehicle to drop, example: "OPTRE_M12_FAV"
_addcrew: Boolean - If true, crew is added to the dropped vehicle
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_position, _Aircraft, _dropvehicle, _addcrew, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "OPTRE_Pelican_unarmed", "OPTRE_M12_FAV", true, 3000, 90, false] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;
```

---

### Structural Reinforcement (UNSC)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_StructureToDrop: Classname (str) - Classname of the structure to deploy
_sidetodrop: [Array] - Side for the deployed structure
_Structure_direction: Number - Compass bearing for structure facing (0, 45, 90, 135, 180, 225, 270, 315)
```

_EXAMPLES_
```sqf
CODE: [_position, _StructureToDrop, _sidetodrop, _Structure_direction] call PHAN_ScifiSupportPlus_fnc_OPTRE_StructuralReinforcement;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "OPTRE_FOB_Tower", [west], 45] call PHAN_ScifiSupportPlus_fnc_OPTRE_StructuralReinforcement;
```

---

### Orbital Vehicle Deployment (UNSC)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_VehicleToDrop: Classname (str) - Classname of the vehicle to deploy
_AddCrewToggle: Boolean - If true, crew is added to the deployed vehicle
```

_EXAMPLES_
```sqf
CODE: [_position, _VehicleToDrop, _AddCrewToggle] call PHAN_ScifiSupportPlus_fnc_OPTRE_OrbitalVehicleDeployment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "OPTRE_M808_Scorpion", true] call PHAN_ScifiSupportPlus_fnc_OPTRE_OrbitalVehicleDeployment;
```

---

## Covenant

### Light Insertion Pod

_SYNTAX_
```sqf
_position: [Array] - Drop position
_dropside: [Array] - Side for the dropped units
_selection: Number - Elite type:
> 0 - Minor
> 1 - Major
> 2 - Spec Ops
> 3 - Field Marshal
> 4 - Ultra
> 5 - Zealot
> 6 - Honor Guard
> 7 - WBK: HALO
> 8 - Sword Elite (IMS)
> 10 - Custom Units (CBA settings)
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection] call PHAN_ScifiSupportPlus_fnc_COV_LightDropPod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 7] call PHAN_ScifiSupportPlus_fnc_COV_LightDropPod;
```

---

### Heavy Insertion Pod

_SYNTAX_
```sqf
_position: [Array] - Drop position
_dropside: [Array] - Side for the dropped units
_selection: Number - Unit type:
> 0 - Elites
> 1 - Jackals
> 2 - Grunts
> 3 - WBK: HALO
> 4 - Sword Elite (IMS)
> 5 - Mixed (No hunters)
> 6 - Hunter w/ Grunts
> 7 - Hunter Team (2)
> 8 - Mixed w/ Hunters
> 10 - Custom Units (CBA settings)
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection] call PHAN_ScifiSupportPlus_fnc_COV_HeavyDropPod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 8] call PHAN_ScifiSupportPlus_fnc_COV_HeavyDropPod;
```

---

### Hunter Insertion Pod

_SYNTAX_
```sqf
_position: [Array] - Drop position
_dropside: [Array] - Side for the dropped units
_selection: Number - Unit type:
> 0 - Random Variant
> 1 - Custom Unit (CBA settings)
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection] call PHAN_ScifiSupportPlus_fnc_COV_HunterDropPod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 0] call PHAN_ScifiSupportPlus_fnc_COV_HunterDropPod;
```

---

### Troop Deployment (Light Cruiser)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_Ship_direction: Number - Compass bearing the ship comes from (0, 45, 90, 135, 180, 225, 270, 315)
_dropside: [Array] - Side for deployed units
_HeavyPodSelection: Number - Unit type for heavy pods (see Heavy Insertion Pod selections above)
_AmountofHeavyPods: Number - Number of heavy pods to deploy (0–7)
_LightPodSelection: Number - Unit type for light pods (see Light Insertion Pod selections above)
_AmountofLightPods: Number - Number of light pods to deploy (0–14)
_HunterPodSelection: Number - Unit type for hunter pods (0 = Random, 1 = Custom)
_AmountofHunterPods: Number - Number of hunter pods to deploy (0–7)
_EndWithJumpOut: Boolean - If true, the ship jumps out after deploying
```

_EXAMPLES_
```sqf
CODE: [_position, _Ship_direction, _dropside, _HeavyPodSelection, _AmountofHeavyPods, _LightPodSelection, _AmountofLightPods, _HunterPodSelection, _AmountofHunterPods, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_TroopDeployment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 90, [east], 8, 2, 7, 4, 0, 1, true] call PHAN_ScifiSupportPlus_fnc_COV_TroopDeployment;
```

---

### QRF Deployment (SDV-class Corvette)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_Ship_direction: Number - Compass bearing the ship comes from (0, 45, 90, 135, 180, 225, 270, 315)
_dropside: [Array] - Side for deployed units
_LightPodSelection: Number - Unit type for light pods (see Light Insertion Pod selections above)
_AmountofLightPods: Number - Number of light pods to deploy (0–24)
_AmountofBanshees: Number - Number of Banshees to deploy (0–16)
_EndwithJumpOut: Boolean - If true, the ship jumps out after deploying
```

_EXAMPLES_
```sqf
CODE: [_position, _Ship_direction, _dropside, _LightPodSelection, _AmountofLightPods, _AmountofBanshees, _EndwithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_QRF_Deployment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 45, [east], 7, 8, 2, true] call PHAN_ScifiSupportPlus_fnc_COV_QRF_Deployment;
```

---

### Glassing Strike

_SYNTAX_
```sqf
_position: [Array] - Target position
_Ship_direction: Number - Compass bearing the ship comes from (0, 45, 90, 135, 180, 225, 270, 315)
_destructionradius: Number - Outer radius (meters) — buildings are damaged within this area
_Killradius: Number - Inner radius (meters) — units and buildings are completely vaporized
_EndWithJumpOut: Boolean - If true, the ship jumps out after the strike
```

_EXAMPLES_
```sqf
CODE: [_position, _Ship_direction, _destructionradius, _Killradius, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_GlassingStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 180, 2000, 1000, true] call PHAN_ScifiSupportPlus_fnc_COV_GlassingStrike;
```

---

### SDV Carpet Bombing

_SYNTAX_
```sqf
_position: [Array] - Starting target position
_Ship_direction: Number - Compass bearing the ship comes from (0, 45, 90, 135, 180, 225, 270, 315)
_BombingDistance: Number - Distance the ship flies while dropping ordnance (meters)
_EndWithJumpOut: Boolean - If true, the ship jumps out after the bombing run
```

_EXAMPLES_
```sqf
CODE: [_position, _Ship_direction, _BombingDistance, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_COV_SDV_Bombardment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 90, 500, true] call PHAN_ScifiSupportPlus_fnc_COV_SDV_Bombardment;
```

---

### Plasma Bomb (Covenant)

_SYNTAX_
```sqf
_position: [Array] - Impact position
_radius: Number - Radius of the plasma bomb explosion in meters
```

_EXAMPLES_
```sqf
CODE: [_position, _radius] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaBomb;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50] call PHAN_ScifiSupportPlus_fnc_COV_PlasmaBomb;
```

---

### Spirit Vehicle Drop

_SYNTAX_
```sqf
_position: [Array] - Delivery position
_Aircraft: Classname (str) - Classname of the Spirit or Phantom to use
_dropvehicle: Classname (str) - Classname of the vehicle to drop
_addcrew: Boolean - If true, crew is added to the deployed vehicle
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_position, _Aircraft, _dropvehicle, _addcrew, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "COV_Spirit", "COV_Wraith", true, 3000, 270, false] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;
```

---

### Covenant Troop Insert

_SYNTAX_
```sqf
_dropside: [Array] - Side for the dropped units
_selection: Number - Unit type (see Heavy Insertion Pod selections above)
_position: [Array] - Insertion position
_Aircraft: Classname (str) - Classname of the Spirit or Phantom to use
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_dropside, _selection, _position, _Aircraft, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_SquadInsert;

Example:
_position = (getpos _MissionplacedOBJ);
[_dropside, 3, _position, "COV_Spirit", 3000, 90, false] call PHEN_ScifiSupportPlus_fnc_SquadInsert;
```

---

### Scarab Drop

_SYNTAX_
```sqf
_position: [Array] format [PositionATL] - Drop position
_Direction: Number - Compass bearing the dropship comes from (0, 45, 90, 135, 180, 225, 270, 315)
_ShipType: Classname (str) - Classname of the dropship
_ScarabType: Classname (str) - Classname of the Scarab to deploy
_dropside: [Array] - Side for the Scarab
_EndwithJumpOut: Boolean - If true, the ship jumps out after deploying
```

_EXAMPLES_
```sqf
CODE: [_position, _Direction, _ShipType, _ScarabType, _dropside, _EndwithJumpOut] spawn PHEN_fnc_COV_ScarabDrop;

Example:
_position = (getposATL _MissionplacedOBJ);
[_position, 90, "COV_Reverence", "COV_Scarab", [east], true] spawn PHEN_fnc_COV_ScarabDrop;
```

---

### Structural Reinforcement (Covenant)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_StructureToDrop: Classname (str) - Classname of the structure to deploy
_sidetodrop: [Array] - Side for the deployed structure
_Structure_direction: Number - Compass bearing for structure facing (0, 45, 90, 135, 180, 225, 270, 315)
```

_EXAMPLES_
```sqf
CODE: [_position, _StructureToDrop, _sidetodrop, _Structure_direction] call PHAN_ScifiSupportPlus_fnc_COV_StructuralReinforcement;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "COV_EnergyShield", [east], 0] call PHAN_ScifiSupportPlus_fnc_COV_StructuralReinforcement;
```

---

## Warhammer 40K

### Omnissiah's Blessing

Instantly repairs all vehicles within a radius and plays a golden divine visual and audio effect for a configurable duration. Continues repairing vehicles that enter the area while active.

_SYNTAX_
```sqf
_position: [Array] - Centre of the blessing area
_radius: Number - Radius in meters (default: 50)
_duration: Number - How long the blessing lasts in seconds (default: 30)
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _duration] call PHAN_ScifiSupportPlus_fnc_WH40K_OmnissiahsBlessing;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 75, 30] call PHAN_ScifiSupportPlus_fnc_WH40K_OmnissiahsBlessing;
```

---

### Daemon Teleporter

_SYNTAX_
```sqf
_position: [Array] - Spawn position
_side: [Array] - Side for spawned units
_selection: Number - Unit type:
> 0 - Bloater (Boomer)
> 1 - Leaper
> 2 - Screamer
> 3 - Corrupted
> 4 - Smasher (Spewer)
> 5 - Smasher (Hell Spawn)
> 6 - Smasher (Normal)
> 7 - Goliath
> 8 - Mixed (No 'Bosses')
> 9 - Mixed (w/ Smashers)
> 10 - Custom Unit (CBA settings)
> 11 - Mixed (all)
_amount: Number - Number of units to spawn
```

_EXAMPLES_
```sqf
CODE: [_position, _side, _selection, _amount] call PHEN_fnc_daemon_Teleporter;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 8, 6] call PHEN_fnc_daemon_Teleporter;
```

---

### Necron Teleporter

_SYNTAX_
```sqf
_position: [Array] - Spawn position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Necron_Spawner;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Necron_Spawner;
```

---

### Aircraft Vehicle Drop (WH40K)

_SYNTAX_
```sqf
_position: [Array] - Delivery position
_Aircraft: Classname (str) - Classname of the aircraft (e.g. a Valkyrie)
_dropvehicle: Classname (str) - Classname of the vehicle to drop
_addcrew: Boolean - If true, crew is added to the deployed vehicle
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_position, _Aircraft, _dropvehicle, _addcrew, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "TIOW_Valkyrie", "TIOW_Leman_Russ", true, 3000, 90, false] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;
```

---

### Astartes Drop Pod

> **Note:** Spawns a Space Marine drop pod with a unit selection drawn live from your loaded TIOW faction configs (Space Marines and Chaos Space Marines). Dreadnoughts and Terminators are automatically filtered out.

_SYNTAX_
```sqf
_pos: [Array] format [PositionASL] - Drop position (ASL)
_dropside: [Array] - Side for the spawned Marines
_selection: Array - The faction/subcategory entry from the dynamically generated faction list
```

_EXAMPLES_
```sqf
// This module reads factions at runtime; use the Zeus module for the interactive faction picker.
// For scripted use, select your faction from the dynamically built list:
_position = (getpos _MissionplacedOBJ);
// NOTE: The Zeus module is recommended for this particular function due to its dynamic faction list.
```

---

### Imperial Knight Deployment

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_KnightToDrop: Classname (str) - Classname of the Imperial Knight
_Health: Number - Health value for the deployed Knight (100–500)
_ActivedAi: Boolean - If true, the Knight immediately activates its AI on landing
_WeaponSelection: Number - Weapon loadout:
> 0 - Battle Canon (Default)
> 1 - Gatling Cannon
> 2 - Plasma Decimator
> 3 - Thermal Lance
> 4 - Volcano Cannon
> 5 - Big Dakka (Ork)
```

_EXAMPLES_
```sqf
CODE: [_position, _KnightToDrop, _Health, _ActivedAi, _WeaponSelection] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalImperialKnightDeployment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "TIOW_IK_Paladin", 100, true, 0] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalImperialKnightDeployment;
```

---

### Armiger Knight Deployment

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_KnightToDrop: Classname (str) - Classname of the Armiger
_Health: Number - Health value for the deployed Armiger (100–500)
_ActivedAi: Boolean - If true, the Armiger immediately activates its AI on landing
```

_EXAMPLES_
```sqf
CODE: [_position, _KnightToDrop, _Health, _ActivedAi] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalArmigerDeployment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "TIOW_Armiger_Warglaive", 100, true] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalArmigerDeployment;
```

---

### Orbital Vehicle Deployment (WH40K)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_ContainerToUse: Classname (str) - Classname of the orbital container used for the drop
_VehicleToDrop: Classname (str) - Classname of the vehicle to deploy
_AddCrewToggle: Boolean - If true, crew is added to the deployed vehicle
```

_EXAMPLES_
```sqf
CODE: [_position, _ContainerToUse, _VehicleToDrop, _AddCrewToggle] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalVehicleDeployment;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "TIOW_OrbitalContainer", "TIOW_Leman_Russ", true] call PHAN_ScifiSupportPlus_fnc_WH40K_OrbitalVehicleDeployment;
```

---

### Bolter Storm

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the firing area in meters
_amount: Number - Number of rounds in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_BolterStorm;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 10, 100] call PHAN_ScifiSupportPlus_fnc_WH40K_BolterStorm;
```

---

### Autocannon Volley

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the firing area in meters
_amount: Number - Number of rounds in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_AutocannonVolley;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 10, 100] call PHAN_ScifiSupportPlus_fnc_WH40K_AutocannonVolley;
```

---

### Stormshard Mortar Strike

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the firing area in meters
_amount: Number - Number of shells
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_StormshardMortarStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 6] call PHAN_ScifiSupportPlus_fnc_WH40K_StormshardMortarStrike;
```

---

### Hydra Storm

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the firing area in meters
_amount: Number - Number of rounds
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_HydraStorm;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 100] call PHAN_ScifiSupportPlus_fnc_WH40K_HydraStorm;
```

---

### Punisher Volley

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the firing area in meters
_amount: Number - Number of rounds
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_PunisherVolley;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 100] call PHAN_ScifiSupportPlus_fnc_WH40K_PunisherVolley;
```

---

### Demolisher Strike

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the barrage area in meters
_amount: Number - Number of shots in the barrage
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_DemolisherStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 4] call PHAN_ScifiSupportPlus_fnc_WH40K_DemolisherStrike;
```

---

### Plasma Strike

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the firing area in meters
_amount: Number - Number of shots
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 5] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaStrike;
```

---

### Plasma Strike (Big)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the barrage area in meters
_amount: Number - Number of shots
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_BigPlasmaStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 100, 3] call PHAN_ScifiSupportPlus_fnc_WH40K_BigPlasmaStrike;
```

---

### Plasma Bomb (WH40K)

_SYNTAX_
```sqf
_position: [Array] - Impact position
_radius: Number - Radius of the plasma bomb explosion in meters
```

_EXAMPLES_
```sqf
CODE: [_position, _radius] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaBomb;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50] call PHAN_ScifiSupportPlus_fnc_WH40K_PlasmaBomb;
```

---

### 500lb Bomb

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_WH40K_500lb_Bomb;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_500lb_Bomb;
```

---

### 1000lb Bomb

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_WH40K_1000lb_Bomb;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_1000lb_Bomb;
```

---

### Hellstrike Missile

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissile;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissile;
```

---

### Hellstrike Missile Barrage

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the barrage area in meters
_amount: Number - Number of shots in the barrage
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissileBarrage;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 10] call PHAN_ScifiSupportPlus_fnc_WH40K_HellstrikeMissileBarrage;
```

---

### Lance Strike

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_WH40K_LanceStrike;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_LanceStrike;
```

---

### Ork Rokk (Drop Pod)

_SYNTAX_
```sqf
_position: [Array] - Drop position
_dropside: [Array] - Side for the spawned Orks
_selection: Number - Ork clan:
> 0 - Bad Moons
> 1 - Death Skulls
> 2 - Blood Axes
> 3 - Evil Sunz
> 4 - Freebooterz (unmarked)
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Rokk;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 0] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Rokk;
```

---

### Stompa Rocket

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Stompa_Rocket;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_WH40K_Ork_Stompa_Rocket;
```

---

### Structural Reinforcement (WH40K)

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_StructureToDrop: Classname (str) - Classname of the structure to deploy
_sidetodrop: [Array] - Side for the deployed structure
_Structure_direction: Number - Compass bearing for structure facing (0, 45, 90, 135, 180, 225, 270, 315)
```

_EXAMPLES_
```sqf
CODE: [_position, _StructureToDrop, _sidetodrop, _Structure_direction] call PHAN_ScifiSupportPlus_fnc_WH40K_StructuralReinforcement;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "TIOW_Skyshield", [west], 45] call PHAN_ScifiSupportPlus_fnc_WH40K_StructuralReinforcement;
```

---

## Exterminatus

### Atmospheric Incinerator Torpedo

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the incinerator effect in meters
```

_EXAMPLES_
```sqf
CODE: [_position, _radius] call PHAN_ScifiSupportPlus_fnc_WH40K_AtmosphericIncineratorTorpedo;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 6000] call PHAN_ScifiSupportPlus_fnc_WH40K_AtmosphericIncineratorTorpedo;
```

---

### Virus Bomb

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the virus bomb effect in meters
_VirusBombPhase2: Boolean - If true, ignite the toxic gases after spreading (Phase 2) to ensure total kill
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _VirusBombPhase2] call PHAN_ScifiSupportPlus_fnc_WH40K_VirusBomb;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 5000, false] call PHAN_ScifiSupportPlus_fnc_WH40K_VirusBomb;
```

---

## Star Wars

### LAAT/c Vehicle Drop

_SYNTAX_
```sqf
_position: [Array] - Delivery position
_Aircraft: Classname (str) - Classname of the LAAT/c to use
_dropvehicle: Classname (str) - Classname of the vehicle to drop
_addcrew: Boolean - If true, crew is added to the deployed vehicle
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_position, _Aircraft, _dropvehicle, _addcrew, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "SW_LAAT_C", "SW_AT_TE", true, 3000, 90, false] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;
```

---

### HMP Vehicle Drop (CIS)

_SYNTAX_
```sqf
_position: [Array] - Delivery position
_Aircraft: Classname (str) - Classname of the HMP Gunship to use
_dropvehicle: Classname (str) - Classname of the vehicle to drop
_addcrew: Boolean - If true, crew is added to the deployed vehicle
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_position, _Aircraft, _dropvehicle, _addcrew, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, "SW_HMP_Gunship", "SW_AAT", true, 3000, 180, false] call PHEN_ScifiSupportPlus_fnc_VehicleDrop;
```

---

### Missile Barrage (AT)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the barrage area in meters
_amount: Number - Number of shots in the barrage
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_MissileBarrage_AT;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 10] call PHAN_ScifiSupportPlus_fnc_SW_MissileBarrage_AT;
```

---

### Missile Barrage (HE)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the barrage area in meters
_amount: Number - Number of shots in the barrage
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_MissileBarrage_HE;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 10] call PHAN_ScifiSupportPlus_fnc_SW_MissileBarrage_HE;
```

---

### Blaster Cannon (Blue)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the blaster volley in meters
_amount: Number - Number of shots in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 400] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue;
```

---

### Blaster Volley (Red)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the blaster volley in meters
_amount: Number - Number of shots in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 400] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red;
```

---

### HE Blaster Volley (Red)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the blaster volley in meters
_amount: Number - Number of shots in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red_HE;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 400] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Red_HE;
```

---

### HE Blaster Volley (Blue)

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the blaster volley in meters
_amount: Number - Number of shots in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue_HE;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 400] call PHAN_ScifiSupportPlus_fnc_SW_BlasterVolley_Blue_HE;
```

---

### Turbo Laser

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaser;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaser;
```

---

### Turbo Laser Volley

_SYNTAX_
```sqf
_position: [Array] - Target position
_radius: Number - Radius of the volley area in meters
_amount: Number - Number of pairs of shots in the volley
```

_EXAMPLES_
```sqf
CODE: [_position, _radius, _amount] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaserVolley;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 50, 3] call PHAN_ScifiSupportPlus_fnc_SW_TurboLaserVolley;
```

---

### Ion Cannon

_SYNTAX_
```sqf
_position: [Array] - Impact position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_SW_IonCannon;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_SW_IonCannon;
```

---

### Orbital Strike (Red / Green / Blue)

> **Note:** Color is passed as an RGBA array. Red, Green, and Blue variants correspond to [1,0,0,1], [0,1,0,1], and [0,0,1,1] respectively.

_SYNTAX_
```sqf
_position: [Array] format [PositionATL] - Impact position
_color: [Array] RGBA - Color of the orbital strike beam
> Red:   [1, 0, 0, 1]
> Green: [0, 1, 0, 1]
> Blue:  [0, 0, 1, 1]
```

_EXAMPLES_
```sqf
CODE: [_position, _color] spawn ScifiSupportPLUS_SW_OrbitalStrike;

Example:
_position = (ASLToATL (getposASL _MissionplacedOBJ));
[_position, [1, 0, 0, 1]] spawn ScifiSupportPLUS_SW_OrbitalStrike; // Red
[_position, [0, 1, 0, 1]] spawn ScifiSupportPLUS_SW_OrbitalStrike; // Green
[_position, [0, 0, 1, 1]] spawn ScifiSupportPLUS_SW_OrbitalStrike; // Blue
```

---

### Munificent QRF Deployment

_SYNTAX_
```sqf
_position: [Array] - Deployment position
_Ship_direction: Number - Compass bearing the ship comes from (0, 45, 90, 135, 180, 225, 270, 315)
_dropside: [Array] - Side for deployed units
_LightPodSelection: Number - Unit type for drop pods:
> 0 - Basic
> 1 - Geonosis Camo
> 2 - Training
> 3 - WBK: Droids
> 4 - Mixed
> 5 - Custom Unit (CBA settings)
_AmountofLightPods: Number - Number of drop pods to deploy (0–24)
_linger: Boolean - If true, the landing zone lingers and spawns additional Droids until destroyed
_AmountofVultures: Number - Number of Vulture fighters to deploy (0–16)
_EndWithJumpOut: Boolean - If true, the ship jumps out after deploying
```

_EXAMPLES_
```sqf
CODE: [_position, _Ship_direction, _dropside, _LightPodSelection, _AmountofLightPods, _linger, _AmountofVultures, _EndWithJumpOut] call PHAN_ScifiSupportPlus_fnc_SW_Munificent_QRF;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, 90, [east], 4, 8, true, 2, true] call PHAN_ScifiSupportPlus_fnc_SW_Munificent_QRF;
```

---

### Droid Dispenser (CIS)

_SYNTAX_
```sqf
_position: [Array] - Spawn position
_dropside: [Array] - Side for the spawned Droids
_selection: Number - Unit type (see Munificent QRF selections above)
_linger: Boolean - If true, the dispenser lingers and continues spawning Droids until destroyed
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection, _linger] call PHAN_ScifiSupportPlus_fnc_SW_DroidDispenser;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 4, true] call PHAN_ScifiSupportPlus_fnc_SW_DroidDispenser;
```

---

## Flood

### Dispersal Pod

_SYNTAX_
```sqf
_position: [Array] - Drop position
_dropside: [Array] - Side for the spawned Flood units
_selection: Number - Flood type:
> 0 - Human
> 1 - Covenant
> 2 - Infection Form
> 3 - Flood Carrier
> 4 - Mixed
_linger: Boolean - If true, the pod stays and spawns additional Flood until destroyed
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _selection, _linger] call PHAN_ScifiSupportPlus_fnc_Flood_DispersalPod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], 4, false] call PHAN_ScifiSupportPlus_fnc_Flood_DispersalPod;
```

---

### Spore Pod (Infectious)

_SYNTAX_
```sqf
_position: [Array] - Drop position
```

_EXAMPLES_
```sqf
CODE: [_position] call PHAN_ScifiSupportPlus_fnc_Flood_SporePod;

Example:
_position = (getpos _MissionplacedOBJ);
[_position] call PHAN_ScifiSupportPlus_fnc_Flood_SporePod;
```

---

## Half-Life

### Headcrab Shell

_SYNTAX_
```sqf
_position: [Array] - Impact position
_dropside: [Array] - Side for the spawned Headcrabs
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside] call PHAN_ScifiSupportPlus_fnc_Hl2_HeadCrab_Canister;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [resistance]] call PHAN_ScifiSupportPlus_fnc_Hl2_HeadCrab_Canister;
```

---

### Antlion Nest

_SYNTAX_
```sqf
_position: [Array] - Spawn position
_dropside: [Array] - Side for the spawned Antlions
_linger: Boolean - If true, the nest stays and spawns Antlions approximately every 60 seconds until destroyed
```

_EXAMPLES_
```sqf
CODE: [_position, _dropside, _linger] call ScifiSupportPLUS_Fnc_HL_AntlionNest;

Example:
_position = (getpos _MissionplacedOBJ);
[_position, [east], true] call ScifiSupportPLUS_Fnc_HL_AntlionNest;
```

---

### Combine Mortar

_SYNTAX_
```sqf
_position: [Array] format [PositionATL] - Target position
```

_EXAMPLES_
```sqf
CODE: [_position] spawn ScifiSupportPLUS_Combine_simp_arty;

Example:
_position = (ASLToATL (getposASL _MissionplacedOBJ));
[_position] spawn ScifiSupportPLUS_Combine_simp_arty;
```

---

### Combine Mortar (Barrage)

_SYNTAX_
```sqf
_position: [Array] format [PositionATL] - Target position
```

_EXAMPLES_
```sqf
CODE: [_position] spawn ScifiSupportPLUS_Combine_simp_arty_barrage;

Example:
_position = (ASLToATL (getposASL _MissionplacedOBJ));
[_position] spawn ScifiSupportPLUS_Combine_simp_arty_barrage;
```

---

### Combine Mortar (Gas)

_SYNTAX_
```sqf
_position: [Array] format [PositionATL] - Target position
```

_EXAMPLES_
```sqf
CODE: [_position] spawn ScifiSupportPLUS_Combine_simp_arty_gas;

Example:
_position = (ASLToATL (getposASL _MissionplacedOBJ));
[_position] spawn ScifiSupportPLUS_Combine_simp_arty_gas;
```

---

### XEN Teleporter

> **Note:** Single units (_amount = 1) and groups of spawned units (_amount = 2+) will show different scaling VFX/SFX.

_SYNTAX_
```sqf
_position: [Array] - Spawn position
_side: [Array] - Side for the spawned units
_selection: Number - Unit type:
> 0 - Xen Infected
> 1 - Antlion
> 2 - Antlion Guardian
> 3 - Antlions + Guardian
> 4 - Bullsquid
> 5 - Houndeye
> 6 - Mixed (No Xen infected)
> 7 - Mixed (No guardian)
> 8 - Mixed
> 10 - Custom unit (CBA addon settings)
_amount: Number - Number of units to spawn
```

_EXAMPLES_
```sqf
CODE: [_position, _side, _selection, _amount] call PHEN_fnc_XEN_Teleporter;

Example:
_position = getPos _MissionPlacedOBJ;
[_position, [independent], 1, 10] call PHEN_fnc_XEN_Teleporter;
```

---

### Combine Dropship Insert

_SYNTAX_
```sqf
_dropside: [Array] - Side for the dropped units
_selection: Number - Unit type:
> 0 - Strider (1)
> 1 - Hunter (6)
> 2 - Elite Synth
> 3 - APF
> 4 - Wallhammer
> 5 - OTA Soldier (AR2)
> 6 - Assassin (Sniper)
> 7 - Assassin (SMG)
> 8 - Mixed (Half Life 2)
> 9 - Mixed (Half Life: Alyx)
> 10 - Mixed (Wasteland Patrol)
> 11 - Mixed (Synths)
> 13 - Custom Units (CBA settings)
_position: [Array] - Insertion position
_Aircraft: Classname (str) - Leave as "" to use the default aircraft
_InsertDistance: Number - How far away the aircraft starts its flight path (meters)
_Ship_direction: Number - Compass bearing the aircraft comes from (0, 45, 90, 135, 180, 225, 270, 315)
_IsCaptive: Boolean - If true, apply modifications so the aircraft is not shot down (safe passage mode)
```

_EXAMPLES_
```sqf
CODE: [_dropside, _selection, _position, _Aircraft, _InsertDistance, _Ship_direction, _IsCaptive] call PHEN_ScifiSupportPlus_fnc_CombineInsert;

Example:
_position = (getpos _MissionplacedOBJ);
[[west], 8, _position, "", 3000, 90, false] call PHEN_ScifiSupportPlus_fnc_CombineInsert;
```

---

### Combine Teleporter

> **Note:** Single units (_amount = 1) and groups of spawned units (_amount = 2+) will show different scaling VFX/SFX.

_SYNTAX_
```sqf
_position: [Array] - Spawn position
_side: [Array] - Side for the spawned units
_selection: Number - Unit type:
> 0 - Strider
> 1 - Hunter
> 2 - Elite Synth
> 3 - HLA: APF
> 4 - HLA: Wallhammer
> 5 - HL2: OTA Soldier (AR2)
> 6 - Assassin (Sniper)
> 7 - Assassin (SMG)
> 8 - Mixed (Half Life 2)
> 9 - Mixed (Half Life: Alyx)
> 10 - Mixed (Wasteland Patrol)
> 11 - Mixed (Synths)
> 13 - Custom unit (CBA addon settings)
_amount: Number - Number of units to spawn
```

_EXAMPLES_
```sqf
CODE: [_position, _side, _selection, _amount] call PHEN_fnc_Combine_Teleporter;

Example:
_position = getPos _MissionPlacedOBJ;
[_position, [west], 0, 3] call PHEN_fnc_Combine_Teleporter;
```
