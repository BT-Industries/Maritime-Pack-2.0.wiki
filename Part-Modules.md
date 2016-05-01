## Introduction
Maritime-Pack-2.0 uses some custom part modules which will be documented here.  If you are new to how KSP works, you can find documentation [here](http://wiki.kerbalspaceprogram.com/wiki/CFG_File_Documentation#MODULES).

## List Of Modules
There are currently 2 custom modules which are located in the `MaritimePackModules.dll` file.  This file can be found in `GameData/MaritimePack/Plugins`.
The modules are:
- [intakeWater](https://github.com/BT-Industries/Maritime-Pack-2.0/wiki/Part-Modules#intakewater)
- [propulsionIntake](https://github.com/BT-Industries/Maritime-Pack-2.0/wiki/Part-Modules#propulsionintake)

## intakeWater
This module is used to manage the ballast system on the ship.  It has an intake and a drain for water management.  The intake will not work unless the vessel is on the water.

```
	MODULE
	{
		name = intakeWater
		ResourceName = BallastWater
		flowRate = 5.0
	}
	
	//Required:
	
	RESOURCE
	{
		name = BallastWater
		amount = 0
		maxAmount = 60 //can be any amount
	}
	
```

## propulsionIntake
This module keeps whichever resource is specified at its maximum amount if the vessel is in the water.  This is meant only for the clipper engine.

```
	MODULE
	{
		name = propulsionIntake
		ResourceName = IntakeLqd
	}
	
	//Required:
	
	RESOURCE
	{
		name = BallastWater
		amount = 2
		maxAmount = 2 //can be any amount
	}
	
```