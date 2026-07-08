# Datapacks

Datapacks are a very powerful way of changing individual Item's leveling or applying such to a group of items using an Item Tag. They can carry many Values with some being required for the JSON to be read.

You are also able to change the amounts of XP individual mobs or mobs in Entity Type Tags can give you.

<font color="orange">**NOTE**</font> 

If you make Modpacks it is recommended to use a mod like [Global Packs](https://www.curseforge.com/minecraft/mc-mods/globalpacks) or [Paxi](https://www.curseforge.com/minecraft/mc-mods/paxi-fabric) to apply your datapacks to all worlds.

If you are new to Datapcks it is adviced to learn about them on the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack)

## Levelable Items
JSON Files that change the leveling behaviour of Items are to be added like this: 

`data/<namespace>/levelable_items/<filename>.json`

If two or more datapacks add levelable items in the same path it should override the lower priority ones similar to Vanilla.


<font color="gree" bold=true>**If you wanna generate Levelable Item  Files go** </font>[**here**](https://gekidolukas.github.io/levelable_item.htmls)

<font color="red">**IMPORTANT**</font> There is no merging between files. If you replace a value in a file, you need to append all other values you want to have. Otherwise WL will use the Fallbacks from the config.


The values a file can or should have are the following:

### `item` [<font color="red">required</font>]
Carries the item ID (e.g. `minecraft:diamond_sword`) OR the Item Tag ID (e.g.`#minecraft:swords`)

---
### `attributes` [<font color="red">required</font>]
Is a JSON Array carrying all attributes, that are leveled up.

e.g.
```JSON
  "attributes": [
    {
      ...
    }
  ]
```

Each entry in the List can hold the follwing Values:
- `attribute` The ID of the attribute (e.g. `minecraft:generic.attack_damage`) [<font color="red">required</font>]
- `valuePerLevel` The amount added each Level (e.g. `0.1`)
- `isPercent` Decides if each level should add a `valuePerLevel` percentage of the original attribute value
- `addIfNonExistent` A boolean to decide if an attribute has to be added to an item if it doen't exist yet
- `slotForNonExistent`/`slotsForNonExistent` The slot(s) for an attribute if it does not exist yet on the item (requires addIfNonExistent to be true)
<br>
Slots in JSON:
<br>
<br>

Slots Array
```JSON
   ...
  "slotsForNonExistent": [
    "head",
    "mainhand"
  ]
   ...
```

Single Leveling Type
```JSON
   ...
  "slotForNonExistent":"head"
   ...
```

---
### `leveling_types` [<font color="red">required</font>]
Is a JSON Object carrying all leveling types. It can also be shortened to just `leveling_type`. In which case it is just a JSON Object that can hold the value `type`

Leveling Types Array
```JSON
  "leveling_types": [
    {
      "type" : "weaponleveling:melee"
    },
    {
      "type" : "weaponleveling:ranged"
    }
  ]
```

Single Leveling Type
```JSON
  "leveling_type": {
      "type" : "weaponleveling:melee"
    }
```

In Vanilla WeaponLeveling there are 6 Leveling Types:
- `weaponleveling:melee` By doing Melee Attacks on an Enemy (e.g. Swords)
- `weaponleveling:ranged` By doing Ranged Attacks on an Enemy (e.g. Bows)
- `weaponleveling:worn` By wearing the item to level passively (e.g. Helmets)
- `weaponleveling:passive_hand` By having the item in your offhand to level passively (e.g. Shields)
- `weaponleveling:passive_inv` By having the item in your inventory (not armor or offhand) to level passively
- `weaponleveling:empty` Cannot Level up on its own

`weaponleveling:worn` also has to define the EquipmentSlot: 
- `slots` is a JSON Array that carries the possible EquipmentSlots. They are lowercase Strings (`"head", "chest", "legs", "feet"`)

e.g.
```JSON
"leveling_type" : {
    "type" : "weaponleveling:worn",
    "slots": [
      "feet"
    ]
  }
```


### New Types can be added via the [WeaponLeveling API](https://github.com/GekidoLukas/weaponleveling/wiki/Leveling-API)


---
### `leveling_function`
Is a JSON Object carrying the mathematical function used to calculate the XP needed to advance to the next level. It can hold the value `type` ID

e.g.
```JSON
    "leveling_function": {
    "type" : "weaponleveling:linear"
  }
```

In Vanilla WeaponLeveling there are 3 Leveling Functions:


### `weaponleveling:linear` 
A [Linear Increase](https://en.wikipedia.org/wiki/Linear_function) in XP needed [<font color="green">**default**</font>]

Allowed Value Modifiers:
- `slope` Default: <font color="green">80</font>

### `weaponleveling:quadratic` 
A [Quadratic Increase](https://en.wikipedia.org/wiki/Quadratic_function) in XP needed 

Allowed Value Modifiers:
- `coefficient` Default: <font color="green">0.4</font>

### `weaponleveling:exponential` 
An [Exponential Increase](https://en.wikipedia.org/wiki/Exponential_function) in XP needed 

Allowed Value Modifiers:
- `coefficient` Default: <font color="green">0.4</font>


### New Functions can be added via the [WeaponLeveling API](https://github.com/GekidoLukas/weaponleveling/wiki/Leveling-API)

---
### `maxLevel`
The Maximum Level an Item can reach.

 ▶ Min Value = <font color="orange">0</font> 

 ▶ Max Value = <font color="orange">10000000</font>


---
### `levelStartAmount`
The XP Amount an Item needs to reach at level 0. Will be added to the amount that is used by the Leveling Function.

 ▶ Min Value = <font color="orange">0</font> 

 ▶ Max Value = <font color="orange">10000000</font>

---
### `hitXPAmount`
The amount of XP that is added when hitting a Mob.

 ▶ Min Value = <font color="orange">0</font> 

 ▶ Max Value = <font color="orange">10000000</font>

---
### `hitXPChance`
The Percentage of the Chance a hit actually adds the XP amount specified in `hitXPAmount`.


 ▶ Min Value = <font color="orange">0</font> 

 ▶ Max Value = <font color="orange">100</font>

---
### `armorXPRNGModifier`
The Percentage of the Chance XP gets added passively to armor.


 ▶ Min Value = <font color="orange">0</font> 

 ▶ Max Value = <font color="orange">100</font>

---

### A **full** Example of Tridents

```JSON
{
  "item": "#weaponleveling:tridents",
  "attributes": [
    {
      "attribute" : "weaponleveling:ranged_damage"
    },
    {
      "attribute" : "minecraft:generic.attack_damage"
    }
  ],
  "leveling_types" : [
    {
      "type" : "weaponleveling:melee"
    },
    {
      "type" : "weaponleveling:ranged"
    }
  ],
  "leveling_function": {
    "type" : "weaponleveling:linear"
  },
  "maxLevel": 500,
  "levelStartAmount": 100,
  "hit_xp_amount": 1,
  "hit_xp_chance": 20,
  "armorXPRNGModifier": 50

}
```
#### <font color="orange">NOTE</font> 
Not all Values are useful in this example since `armorXPRNGModifier` can only be used by the `weaponleveling:worn` leveling type and the other numeric values represent the default fallback values of the config.

## Mob XP
JSON Files that change the xp amounts of Entity Types are to be added like this: 

`data/<namespace>/mob_xp/<filename>.json`

If two or more datapacks add mob xp in the same path it should override the lower priority ones similar to Vanilla.

<font color="red">**IMPORTANT**</font> There is no merging between files. If you replace a value in a file, you need to append all other values you want to have. Otherwise WL will use the Fallbacks from the config.


The values a file can or should have are the following:


### `entity_type` [<font color="red">required</font>]
Carries the item ID (e.g. `minecraft:ender_dragon`) OR the Entity Type Tag ID (e.g.`#weaponleveling:entities_boss`) 

---
### `amount`
The Amount of XP a Mob Can give you upon death

 ▶ Min Value = <font color="orange">0</font> 

 ▶ Max Value = <font color="orange">10000000</font>

---

By Default Weaponleveling comes with 4 Tags that represent basic mob groups and 1 that is a blacklist:
- `weaponleveling:entities_animal` Animals like Pigs
- `weaponleveling:entities_monster` Monsters like Zombies
- `weaponleveling:entities_mini_boss` Mini Bosses like Evokers
- `weaponleveling:entities_boss` Bosses like the Ender Dragon
- `weaponleveling:entities_blacklist` Entitities that should not give XP at all like Target Dummies from the [MmmMmmMmmMmm Mod](https://www.curseforge.com/minecraft/mc-mods/mmmmmmmmmmmm)

## Standard Item Tags
WeaponLeveling comes with lots of item tags that are natively used.


- `weaponleveling:blacklist_items` Items that should not be levelable (NBT overrides)
- `weaponleveling:bows` In case a mod adds new Bows, at them here
- `weaponleveling:crossbows` In case a mod adds new Crossbows, at them here
- `weaponleveling:tridents` In case a mod adds new Tridents, at them here
- `weaponleveling:non_vanish_items_whitelist` Items, that should not disappear when breaking
- `weaponleveling:non_vanish_items_blacklist` Items, that should disappear when breaking (Higher Priority than Whitelist)


### C Tags
Often used in Fabric, Tags with the namespace `c:...` are there to be used where you might not know if other mods add items of the same type. This allows for dynamic ingredients in recepes etc. Forge uses similar tags under the namespace `forge:...`

In WeaponLeveling I added the forge tag to the C tags, as well as the vanilla items that correspond with said tag:


- `c:helmets` Helmets
- `c:chestplates` Chestplates
- `c:leggings` Leggings
- `c:boots` Boots

They are used by the levelable_items files that correspond with the tags


