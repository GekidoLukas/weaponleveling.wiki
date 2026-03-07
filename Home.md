# Welcome to the Weapon Leveling Wiki!

Weaponleveling is a mod, that levels up Items over time. It has default configuration and data, but you can change it any way you want it to.

There are 4 ways to change weaponlevelings behaviour

## 1. Config
The Config can be used to change fallback values for weapons and armors, however some thigns can ONLY be changed via the config. 

For more info go [**here**](https://github.com/GekidoLukas/weaponleveling/wiki/Config)


## 2. Datapacks
Datapacks have been a big part of WeaponLeveling for a long time, however Version 3.0.0 introduces a system that allows you to level any and all know attributes an item carries. 

Another Feature added in 3.0.0 is the ability to define different amounts of XP gathered from individual mobs or mob groups.


For more info go [**here**](https://github.com/GekidoLukas/weaponleveling/wiki/Datapacks)



<font color="gree" bold=true>**If you wanna generate Levelable Item  Files go** </font>[**here**](https://gekidolukas.github.io/levelable_item.htmls)


## 3. Item NBT
Item NBT works similar to a levelable_items entries in datapacks and uses the same names (**It still uses NBT Syntax**). It can change the properties of single items. Fields, that are not explicitly defined on the item will inherit from the levelable_items entry of that item OR from the fallback config if it does not registered via datapacks.

For more info go [**here**](https://github.com/GekidoLukas/weaponleveling/wiki/Item-NBT)

## 4. Leveling API
Since update 3.0.0 WeaponLeveling offers a Strong API for Addons to be made easily. Some features might not exist yet so feel free to contact me on my [Discord Server](https://discord.gg/AKMkECwnqf)

For more info go [**here**](https://github.com/GekidoLukas/weaponleveling/wiki/Leveling-API)


## 5. Before 3.0.0
<details>
<summary>
Get info
</summary>
There are 3 different ways a weapon can become levelable.

### **1. Configs**

You can find the config in the regular config-directory. It will automatically sync to each client joining the server.

If you are looking for the entity lists in the config, they have been moved to datapacks.

#### Versions before 2.2.0

You can add it in the serverconfig under the right section (melee, projectile, and armor)

You can also use tags in the configs to register multiple entities from a tag. (e.g. #forge:creepers)





### [**2. Datapacks**](https://github.com/GekidoLukas/weaponleveling/wiki/Datapacksw)

You want to adjust items per ID? This is the option for you. Every value can be individually adjusted per Item ID here.

Additionally, from version 2.2.0 on you can use vanilla's tag lists for every list option in the game. More Details on the Datapack Page

### [**3. NBT**](https://github.com/GekidoLukas/weaponleveling/wiki/Item-NBT)

The most powerful tool for adjusting items is this. You can change the values of each individual Item Stack by putting the correct values in the item's tag.

</details>