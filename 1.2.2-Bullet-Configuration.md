The bullet definitions are calculated based on actual tables for the relevant shells, and testing has shown that on the whole the system works very well, however there are issues with damage being very low for small caliber 30x165 and below cannon shells. In this case you will want to use the new parameter

`bulletDmgMult`

This parameter will allow you to tweak the damage from ballistic type weapons. Current Damage formula for ballistic:

> `    float heatDamage = (mass/(hitPart.crashTolerance*hitPart.mass))*impactVelocity*
>                          impactVelocity*BDArmorySettings.DMG_MULTIPLIER*
>                          bulletDmgMult
>      ;
> `

To fully utilize the armor and penetration system a turret or weapon needs to have a bullet type defined, Care should also be taken that shell fired mass is appropriate to type, as overly heavy/light shells will skew results. 

Bullet type is simply defined in cfg by the method below

`bulletType = 90mmBullet`

Shell density  found in the resource definition for the ammo type

`density = 0.0147  ///14.7kg`

The fired shell/projectile mass should be a percentage of  total shell density, which in the case of the above is (taken from official data)

`bulletMass = 6.55e-3 /// 6.53kg`

### Example Bullet Config

	BULLET
 	 {
        	name = 7.7x56mmBullet  
		positiveCoefficient = 0.2
	
		penetration
		{
	          key = 0 12
		  key = 10 11
		  key = 100 7
		  key = 500 6
		  key = 1000 4
		  key = 1500 3
		  key = 2000 2
		}
	}