# Item NBT

Item NBT is the most direct and most powerful way to make items behave differently. It is be used to individually control an Item Stack. In cases where 2 Items share the same ID but you want to have them act differently, this is your only way.

If the item is already registered via datapcks, it will use the datapack value otherwise it uses the fallback from the config.

#### <font color="orange">NOTE</font> 
In later Versions (1.21.1+) this system will be replaced in favor of Item Components. There will be a Migration guide when the time comes. However I am planning on adding an auto migration for Items, that already exist.


### Container
All Keys need to be put in the container `levelable`

e.g.
```JSON
"levelable":{...}
```

If all required Keys are present and valid, the item is considered levelable. This also overrides the `blacklist_items` tag.

## All Accepted Keys
These feels overlap strongly with the datapack values since I want to have it easy for people to migrate from it to here. You may even input an entire JSON file's content (excluding the `item` value) into the `levelable` tag and it should work without any issues.

---
### `disabled`
Can be used to disable individual Item Stacks. Works similar to the `blacklist_items` tag. Any Item having this set to true will have its leveling capabilities disabled. This will not delete any progress, the item already has though.

Setting it to false will not "un-blacklist" items. For that you need to add all required Keys wit valid values.

---
### `attributes` [<font color="red">required</font>]
Is an NBT Array carrying all attributes, that are leveled up.

e.g.
```JSON
  "attributes": [{...}]
```
Each entry in the List can hold the follwing Values:
- `attribute` The ID of the attribute (e.g. `minecraft:generic.attack_damage`) [<font color="red">required</font>]
- `valuePerLevel` The amount added each Level (e.g. `0.1`)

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
"leveling_types" : [
    {"type" : "weaponleveling:worn","slots": ["feet"]}
]
```


### New Types can be added via the [WeaponLeveling API](https://github.com/GekidoLukas/weaponleveling/wiki/Leveling-API)

---
### `leveling_function`
Is a JSON Object carrying the mathematical function used to calculate the XP needed to advance to the next level. It can hold the value `type` ID

e.g.
```JSON
    "leveling_function": {"type" : "weaponleveling:linear"}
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
"levelable":{
  "attributes": [
    {"attribute":"weaponleveling:ranged_damage"},
    {"attribute":"minecraft:generic.attack_damage"}
  ],
  "leveling_types" : [
    {"type":"weaponleveling:melee"},
    {"type":"weaponleveling:ranged"}
  ],
  "leveling_function": {
    "function" : "weaponleveling:linear"
  },
  "maxLevel": 500,
  "levelStartAmount": 100,
  "hit_xp_amount": 1,
  "hit_xp_chance": 20,
  "armorXPRNGModifier": 50
}
```