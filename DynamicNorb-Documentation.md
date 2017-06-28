All Magnorb sets use dynamicnorb.lua. These are the special parameters defined in a Magnorbs .activeitem file.

### Parameter: orbTotal  

_"orbTotal" : int,_  

Defines quantity of orbs. All orbs must have defined animation states in .animation file.  

Empty field will result in nil error. Must be defined. Valid values are 0 to 6.


### Parameter: shieldLock

_"shieldLock" : bool,_

True response disables shield function.

May be left undefined, which is treated as false.

### Parameter: noPoly


### Parameter: shieldHealth


### Parameter: shieldKnockback


### Parameter: shieldEnergyCost


### Parameter: shieldRotateValue

_"shieldRotateValue" : float,_

Uses arcane mathematics to rotate the shield components.

May be left undefined, which defaults to 0.7.

A value of 1 does not diverge from center. 

With two magnorbs, >1 diverges upwards, while <1 diverges downwards.


### Parameter: shieldSpacingQ

_"shieldSpacingQ" : float,_

Uses arcane mathematics to determine spacing between shield components.

May be left undefined, which defaults to 1. This produces desirable spacing with 3 magnorbs.

Fe set has 5 magnorbs and uses a value of 1.2. FeS has 6 magnorbs and uses a value of 1.27.


### Parameter: emitterQuantity


### Parameter: ward


### Parameter: wardEffectQuantity


### Parameter: wardEffectX


### Parameter: doesDamage


### Parameter: contactDamage




