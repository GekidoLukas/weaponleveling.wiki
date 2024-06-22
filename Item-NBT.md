Weapons can be individually adjusted with item nbt as of Version 1.4


**These Values will be prioritised over the datapack and config option!**

## **Example**

This is an example give command, that uses every value.

```
/give @s minecraft:iron_sword{levelable:{disabled:false, isMelee:true, isProjectile:false, isArmor:false, maxLevel:500, levelModifier:80, levelStartAmount:50, hitXPAmount:1, hitXPChance:20, critXPAmount:2, critXPChance:80, weaponDamagePerLevel:0.1d, armorPerLevel:0.1d, toughnessPerLevel:0.1d, bowlikeModifier: 0.25d}}
```

## **An explanation of every value**

`disabled`
will enable/disable the item's ability to be leveled, even if it is listed in the config/is default.

`isMelee`
will enable/disable the item being used as a Melee Weapon.

`isProjectile`
will enable/disable the item being used as a Projectile Weapon.

`isArmor`
will enable/disable the item being used as an Armor.

`maxLevel`
will change the Maximum Level an Item can reach.

`levelModifier`
will be used to determine how much item xp is needed to levelup.

`levelStartAmount`
will be used to determine the amount of xp an item needs on level 0 to levelup.

`hitXPAmount`
will be used to determine the amount of xp an item gets when hitting a mob.

`hitXPChance`
will be used to determine how likely it is to get xp by hitting a mob.

`critXPAmount`
will be used to determine the amount of xp an item gets when critically hitting a mob.

`critXPChance`
will be used to determine how likely it is to get xp by critically hitting a mob.

`weaponDamagePerLevel`
will be used to determine the amount of damage an item gets each level.

`armorPerLevel`
will be used to determine the amount of armor points an armor item gets each level.

`toughnessPerLevel`
will be used to determine the amount of armor toughness points an armor item gets each level.

`bowlikeModifier`
will be used to modify the damage of a weapon, that is like a bow (bow, crossbow etc.) to compensate for a bow's ability to change the damage depending on the motion.

**REMOVED IN VERSION 2.2.0**

~~`armorMaxDamageReduction`~~
~~will be used to determine the maximum percentage that an armor will reduce.~~