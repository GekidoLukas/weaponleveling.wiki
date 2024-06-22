Weapons can be individually adjusted with datapacks as of Version 1.4

You will have to name the directory in this way:

`yourdatapack/data/MODIDOFTHEITEM/levelable_items/ITEMID.json`


**These Values will be prioritised over the config, but not the item nbt option!**

## **Example**

This is an example containing every value:

```JSON
{
  "taglist": false,
  "disabled": false,
  "isMeleeWeapon": true,
  "isProjectileWeapon": true,
  "isArmor": true,
  "maxLevel": 0,
  "levelModifier": 0,
  "levelStartAmount": 0,
  "hitXPAmount": 0,
  "hitXPChance": 0,
  "critXPAmount": 0,
  "critXPChance": 0,
  "weaponDamagePerLevel": 0.0,
  "bowlikeModifier": 0.0,
  "armorMaxDamageReduction": 0.0
}
```

## **An explanation of every value**

`taglist`
will make the name be read as an item tag and apply the values to all items in a valid item tag with the same name.


`disabled`
will enable/disable the item's ability to be leveled, even if it is listed in the config/is default.

`isMeleeWeapon`
will enable/disable the item being used as a Melee Weapon.

`isProjectileWeapon`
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


## **All Lists Available from 2.2.0 on**

```
Entities:
- entities_animal.json
- entities_monster.json
- entities_mini_boss.json
- entities_boss.json
- entities_blacklist.json

Items:
- armor_items.json
- melee_items.json
- projectile_items.json
- blacklist_items.json
- non_vanish_items_blacklist.json
- non_vanish_items_whitelist.json

```