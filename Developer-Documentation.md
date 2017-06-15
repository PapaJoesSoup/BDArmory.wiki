Starting some documentation around part modules / configs - scratch notes for now - Gomker

## Module Reference

* ModuleWeapon
* ModuleTurret
* MissileTurret
* MissileLauncher
* RocketLauncher
* ModuleRadar
* ModuleECMJammer
* ModuleTargetingCamera
* BDModulePilotAI
* ModuleWingCommander
* CMDropper - Counter Measures
* CFEnable - Ammunition
* BDACategoryModule - Dummy module to help with categorizing parts

## Part Configuration

### ModuleWeapon
turretID 
*  0/1 : Distinguishing turrets somehow, researching

* airDetonation
* airDetonationTiming
* maxHeat    
Maximum heat of weapon before shutdown

* heatPerShot  
Heat imparted to weapon by shell firing 

* heatLoss  
  Heat radiated/lost by the weapon in use

* shellScale 
 Used to determine visible ejected shell scale, only needed in a cfg if a shellEject transform has been fitted in unity

* bulletDrop 
 Fired bullet obeys rules for drag and gravity and flies a ballistic path, Very evident in large caliber marine type turrets 

* hasRecoil   
Determines if the craft will affected by the recoil of the mounted  weapon, default is true, however there are certain cases in which heavy recoil is to be avoided , aircraft cannons for example

* onlyFireRange

* bulletMass 
 A percentage of the total shell density which can be found in the ammo resource cfg

* bulletVelocity

* maxDeviation  
 Error percentage of degree per meter 0.20 to 0.35 would be accurate and appropriate for small caliber modern weapons.  Artillery should use a range between 0.34 and 0.45 with the lower end of the scale being for modern weapons and the upper for WW2 type turrets 

* maxEffectiveDistance 
Being the distance at which the shell causes most damage or penetrates furthest 

* maxTargetingRange 
 Often exceeds Max effective by a couple of KM in the case of turreted weapons 

* cannonShellPower 
 Impact power of shell, translates as kinetic energy applied to target

* cannonShellHeat   
Heat input to target, requires careful setting so a not to push things into the fantastic

* cannonShellRadius
  Area of effect, diminishing with range from impact point. Do not stack multiple explosive modules in attempt to simulate larger blast ranges BDA no longer supports this 

* blastRadius    
* blastPower
* blastHeat

weaponType
* cannon      Explosive shells
* ballistic   penetrating shells
* laser

###ModuleECMJammer

* jammerStrength

### Ammo

*penetration



