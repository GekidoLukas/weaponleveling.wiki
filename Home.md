Welcome to the Weapon Leveling Wiki!


There are 3 different ways a weapon can become levelable.

**1. Configs**

You can find the config in the regular config-directory. It will automatically sync to each client joining the server.

If you are looking for the entity lists in the config, they have been moved to datapacks.

<details><summary>
This is for versions before 2.2.0
</summary>


You can add it in the serverconfig under the right section (melee, projectile, and armor)

You can also use tags in the configs to register multiple entities from a tag. (e.g. #forge:creepers)


</details>


[**2. Datapacks**](https://github.com/GeradesoLukas/weaponleveling/wiki/Datapacks)

You want to adjust items per ID? This is the option for you. Every value can be individually adjusted per Item ID here.

Additionally, from version 2.2.0 on you can use vanilla's tag lists for every list option in the game, which are the following:

```
Entities:
* entities_animal.json
* entities_monster.json
* entities_mini_boss.json
* entities_boss.json
* entities_blacklist.json

Items:
* armor_items.json
* melee_items.json
* projectile_items.json
* blacklist_items.json
* non_vanish_items_blacklist.json
* non_vanish_items_whitelist.json

```

[**3. NBT**](https://github.com/GeradesoLukas/weaponleveling/wiki/Item-NBT)

The most powerful tool for adjusting items is this. You can change the values of each individual Item Stack by putting the correct values in the item's tag.
