| ModuleWeapon              |               |       |
| ------------------------- |-------------  | ----- |
| airDetontation            |               |       |
| airDetonationTiming       |               |       |
| bulletDrop                | Fired bullet obeys rules for drag and gravity and flies a ballistic path, Very evident in large caliber marine type turrets                |       |
| bulletMass                | A percentage of the total shell density which can be found in the ammo resource cfg              |       |
| bulletVelocity            |               |       |
| maxHeat                   | Maximum heat of weapon before shutdown               |       |
| heatPerShot               | Heat imparted to weapon by shell firing              |       |
| heatLoss                  | Heat radiated/lost by the weapon in use              |       |
| shellScale                | Used to determine visible ejected shell scale, only needed in a cfg if a shellEject transform has been fitted in unity              |       |
| hasRecoil                 | Determines if the craft will affected by the recoil of the mounted  weapon, default is true, however there are certain cases in which heavy recoil is to be avoided , aircraft cannons for example              |       |
| maxDeviation              | Error percentage of degree per meter 0.20 to 0.35 would be accurate and appropriate for small caliber modern weapons.  Artillery should use a range between 0.34 and 0.45 with the lower end of the scale being for modern weapons and the upper for WW2 type turrets              |       |
| onlyFireRange             |               |       |
| maxEffectiveDistance      | Being the distance at which the shell causes most damage or penetrates furthest             |       |
| maxTargetingRange         | Often exceeds Max effective by a couple of KM in the case of turreted weapons                |       |
| cannonShellPower          | Impact power of shell, translates as kinetic energy applied to target              |       |
| cannonShellHeat           | Heat input (Damage) to target, requires careful setting so a not to push things into the fantastic              |       |
| cannonShellRadius         | Area of effect, diminishing with range from impact point. Do not stack multiple explosive modules in attempt to simulate larger blast ranges BDA no longer supports this               |       |
| blastRadius               |               |       |
| blastPower                |               |       |
| blastHeat                 |               |       |
| turretID                  |               |       |
| weaponType	            |               |       | 
|                           |cannon         | Explosive        |
|                           |ballistic      | Penetrating      |
|                           |laser          |       |


| MissileLauncher / MissileBase|            |       |
| ------------------------- |-------------  | ----- |
| missileType               |               |       |
|                           | missile       |       |
|                           | bomb          |       |
|                           | torpedo       |Only Targets SLW(Surface/Splashed or underwater)|
|                           | depthcharge   |Only Targets SLW(Surface/Splashed or underwater)|
|                           |               |       |
| homingType                |               |       |
|                           | AAMLead       |       |
|                           | AAMPure       |       |
|                           | AGM           |       |
|                           | AGMBallistic  |       |
|                           | Cruise        |       |
|                           | BeamRiding    |       |
| targetingType             |               |       |
|  							| Radar         |       |
|                           | Heat          |       |
|                           | Laser         | not available for Terminal      |
|                           | gps           | not available for Terminal      |
|                           | antirad       |       |          
| terminalGuidanceType      | Same as above targeting types, used in final phase of flight |       |
| terminalManeuvering       | true/false    | triggers terminalGuidanceType       |
| activeRadarRange          |               |       |
| maxOffBoresight           |               |       |
| lockedSensorFOV           |               |       |
| thrust                    |               |       |
| cruiseThrust              |               |       |
| cruiseDelay               |               |       |
| cruiseAltitude            |               |       |
| boostTime                 |               |       |
| maxTorque                 |               |       |
| maxAoA                    |               |       |
| decoupleSpeed             |               |       |
| maxTurnRateDPS            |               |       |
| blastRadius               |               |       |
| blastPower                |               |       |
| agmDescentRatio           |               |       |
| radarLOAL					| Radar Lock After Launch  |       |
| DetonationDistance        | Detonates missile before impact, 0 overrides check  |       |

| ModuleRadar               |               |       |
| ------------------------- |-------------  | ----- |
| scanRotationSpeed         |               |       |
| showDirectionWhileScan    |               |       |
| minSignalThreshold        |               |       |
| canLock                   |               |       |
| canRecieveData            |               |       |
| canTrackWhileScan         |               |       |
| rwrThreatType             |               |       |
|                           | SAM = 0       |       |
|                           | Fighter = 1   |       |
|                           | AWACS = 2     |       |
|                           | MissileLaunch = 3|    |
|                           | MissileLock = 4|      |
|                           | Detection = 5 |       |
|                           | Sonar = 6     |       |
|                           | Torpedo = 7   |       |
Also see page "[Radar configuration (NEW)](https://github.com/PapaJoesSoup/BDArmory/wiki/Radar-configuration-(NEW))" for more detailed information about the upcoming new radar system.
