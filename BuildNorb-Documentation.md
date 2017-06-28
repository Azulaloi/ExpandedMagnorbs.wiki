All Magnorb sets should use the specialized buildscript. To use on a Magnorb set, include the following line in the .activeitem file: `"builder" : "/scripts/buildnorb.lua"`

"buildnorb.lua" is a standard weapon buildscript. It initalizes many intristic item properties, using values from the .activeitem JSON file it is attached to. The primary purpose of the buildscript is to load data for the Magnorb tooltip.

The Magnorb tooltip type uses data from buildnorb.lua, and will not function properly without it. It should be noted the buildscript has functions that will work without the Magnorb tooltip type loaded. To use the Magnorb tooltip, ensure the data value for the field "tooltipKind" in the set's .activeitem file is "magnorb". `"tooltipKind" : "magnorb"`

The following k:v pairs are used by the buildscript to inform the tooltip.

* '"level" : [Int value]' defines level. Standard Starbound levels are 1-6, but will load any positive integer. This value is also used to calculate the 
* '"elementalType" : [String elementType]' defines elementType. In Magnorbs, this is only used to change the Tooltip image, as Magnorb projectiles do not (actually they might, check up on this) currently inherit elementType.
* '"category" : [String category]' defines category. It is used by the tooltip to display a subtitle category. It should be noted that the displayed value is not the supplied string, but the value of the [String category] key as defined in '/items/categories.config'. The new category "magnorb" is added by a .patch file, and should be used as the supplied value on Magnorb sets. This value displays as the string "Magnorb".
* '"orbTotal" : [Int int]' is used by dynamicnorb.lua to load orbs. The tooltip uses it to display orb quantity.
* '"projectileParameters" : { "power" : [Float value] }' is used by the projectile to determine damage. It is used by the buildscript to calculate damage ('power * levelMultiplier', see 

