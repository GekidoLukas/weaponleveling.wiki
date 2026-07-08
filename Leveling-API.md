# API
Since Version 3.0.0 WeaponLeveling has a lot more to offer to Addon Developers. They are especially useful if you want to develop Compatibility Mods for other Mod's Weapons.

Some features might not exist yet so feel free to contact me on my [Discord Server](https://discord.gg/AKMkECwnqf) and I will work on additions.


## Events
All Events use Architectury API's EventFactory.
Many of them are cancellable. And you can even pass some Values for some.

<br>

### HitXPGainEvent
It's fired at different points in time when the ItemStack gains XP on hit.


`HitXPGainEvent.PRE` Fires before the Stack is chosen by the `ChooseAttackItemEvent` [<font color="orange">cancellable</font>]

It has the following Parameters:
- LivingEntity attacker
- LivingEntity victim
- DamageSource source
- <font color="yellow">@Nullable</font> ItemStack specificStack (<font color="gray">Currently only not null when Thrown Tridents hit Enemies</font>)


```Java
HitXPGainEvent.PRE.register(((player, victim, source, specificStack) -> {
    MyMod.LOGGER.info("I Stop the Hit XP");
    return EventResult.interruptFalse();
}));
```
<br>

`HitXPGainEvent.ITEM_PRE` Fires before the XP is applied to the Item chosen by the `ChooseAttackItemEvent` [<font color="orange">cancellable</font>]

It has the following Parameters:
- ItemStack stack
- LivingEntity attacker
- LivingEntity victim
- Boolean critical


```Java
HitXPGainEvent.ITEM_PRE.register(((stack, player, victim, critical) -> {
    MyMod.LOGGER.info("I Stop the Hit XP");
    return EventResult.interruptFalse();
}));
```
<br>

`HitXPGainEvent.ITEM_POST` Fires before the XP is applied to the Item chosen by the `ChooseAttackItemEvent`

It has the following Parameters:
- ItemStack stack
- LivingEntity attacker
- LivingEntity victim
- Boolean critical
- int xp_amount

```Java
HitXPGainEvent.ITEM_POST.register((stack, player, victim, critical, xp_amount) -> {
    MyMod.LOGGER.info("The hit produced " + xp_amount + " xp points");
});
```
<br>

---


### ItemLevelUpdateEvent
It's fired at different points when the Level is updated. This includes Levelups

`ItemLevelUpdateEvent.PRE` Fires before the XP is applied to the Item [<font color="orange">cancellable</font>]

It has the following Parameters:
- LivingEntity attacker
- ItemStack stack
- int amount

```Java
ItemLevelUpdateEvent.PRE.register((((player, stack, amount) -> {
    MyMod.LOGGER.info("I Stop the Level Update");
    return EventResult.interruptFalse();
})));
```
<br>

`ItemLevelUpdateEvent.LEVEL_UP` Fires when the max Progress has been reached and the Item is not yet leveled up [<font color="orange">cancellable</font>]

It has the following Parameters:
- LivingEntity attacker
- ItemStack stack
- int currentLevel
- int currentLevel
- int currentProgress
- int maxProgress

```Java
ItemLevelUpdateEvent.LEVEL_UP.register(((player, stack, currentLevel, currentProgress, maxProgress) -> {
    MyMod.LOGGER.info("I Stop the Levelup at level " + currentlevel);
    return EventResult.interruptFalse();
}));
```
<br>


`ItemLevelUpdateEvent.SEND_NOTIFICATION` Fires when the Item has leveled up and before it sends the Notification [<font color="orange">cancellable</font>]

It has the following Parameters:
- LivingEntity attacker
- ItemStack stack
- int currentLevel
- int currentLevel
- int currentProgress
- int maxProgress


```Java
ItemLevelUpdateEvent.SEND_NOTIFICATION.register(((player, stack, currentLevel, currentProgress, maxProgress) -> {
    MyMod.LOGGER.info("I prefer silent Levelups");
    return EventResult.interruptFalse();
}));
```
<br>


---

### PreKillXPGainEvent
It's fired at different points in time when the ItemStack gains XP on hit.


`PreKillXPGainEvent.PRE_GAIN` Fires before the XP is applied to the Item

It has the following Parameters:
- LivingEntity victim
- int amount


```Java
KillXPGainEvent.PRE_GAIN.register(preKillXPGainEvent -> {
    MyMod.LOGGER.info("I WANT MORE XP");
    preKillXPGainEvent.xpAmount = 2000;
});
```
<br>

---

### ChooseAttackItemEvent
It's fired at different points in time when the ItemStack gains XP on hit.

`ChooseAttackItemEvent.EVENT` Fires when the Item is Chosen to apply XP to.

It has the following Parameters:
- LivingEntity killer
- ItemStack itemStack (<font color="gray">By Default the Mainhand Stack</font>)



```Java
ChooseAttackItemEvent.EVENT.register(event -> {
    if(needsToUseOffhand(event.killer)){
        MyMod.LOGGER.info("Offhand Attack XP");
        event.itemStack = event.player.getOffhandItem();
    }
});
```
<br>


### ItemReplaceBrokenEvent
It's fired when an Item is caught by WL's BrokenItem System

`ItemReplaceBrokenEvent.PRE` Fires before a breaking Item is getting replaced with a BrokenItem [<font color="orange">cancellable</font>]

It has the following Parameters:
- ItemStack stack


```Java
ItemReplaceBrokenEvent.PRE.register((((stack) -> {
    Random random = new Random();
    int i = random.nextInt(0,2);
    MyMod.LOGGER.info(stack + (i == 0 ? " will be replaced" : " will break"));

    return  i== 0 ? EventResult.interruptFalse() : EventResult.pass();
})));
```
<br>

`ItemReplaceBrokenEvent.REPLACE` Fires when the max Progress has been reached and the Item is not yet leveled up 

It has the following Parameters:
- ItemStack originalItem
- ItemStack brokenItem

```Java
ItemReplaceBrokenEvent.REPLACE.register((((stack,broken) -> {
    MyMod.LOGGER.info("I Set the Broken Count to 2");
    broken.setCount(2);
})));
```
<br>


### AfterLevelableLoadedEvent
It's fired when all levelable items are registered via JSON. Can be used as an entry point to load your data, but you gotta fetch it first! It carries a copy of the entire registry.

`AfterLevelableLoadedEvent.POST` Fires directly after all levelable items are loaded

It has the following Parameters:
- Map<ResourceLocation, LevelableItem> registryCopy


```Java
AfterLevelableLoadedEvent.POST.register(registryCopy -> {
   MyMod.LOGGER.info("It happens after");
});
```
<br>

## LevelingAPI Class
WeaponLeveling has one Main Class from which you can use its Methods as an API called `LevelingAPI`. It is strongly recommended to **ONLY** use this one to manipulate Items, since using the mods' internal Classes can yield unexpected Results.


### Methods in `LevelingAPI`:

---
### `void applyXPToItem(Player player, ItemStack stack, int amount)`
<p>
This Method allows you to apply XP to an Item in General. It bypasses events like `HitXPGainEvent` or `KillXPGainEvent`.
</p>

---
### `long getMaxProgress(ItemStack stack)`
<p>
This Method returns the amount of XP an Item needs to level up to the next Level.
</p>

---
### `long getMaxProgress(int currentLevel, ItemStack stack)`
<p>
This Method returns the amount of XP an Item needs to level up to the next Level. currentLevel can be different from NBT's level. A usecase could be in a loop that for gaining multiple levels at once.
</p>

---
### `void modifyAttributeModifier(Multimap<Attribute, AttributeModifier> multimap, Attribute attribute, int level, LevelableAttribute levelableAttribute, EquipmentSlot equipmentSlot)`
<p>
This Method is a general helper to modify a Weapon's already existing Attribute Modifier.
This is only in the API since some Addon Devs might need to use it in a different spot.
It will respect the percent based leveling of a LevelableAttribute and it will apply the level to calculate the damage.

Use at your own Risk.
</p>

---
### `void referenceItemStackOnArrowEntity(AbstractArrow arrow, ItemStack source)`
<p>
This Method simply sets the SourceWeapon on an Arrow Entity.

WeaponLeveling itself uses this to calculate the Power Enchantments Damage Increase when the Ranged Attribute is used.
</p>

---
### `boolean isLevelableItem(ItemStack stack)`
<p>
This Method checks whether an ItemStack is levelable or not
</p>

---
### `boolean getLevelableItem(ItemStack stack)`
<p>
This method returns a LevelableItem either from NBT or from JSON. NBT has a higher priority.
Can return null if nothing is found!
</p>

--- 
### `boolean isNBTLevelable(ItemStack stack)`
<p>
This Method checks whether an ItemStack is levelable due to NBT or not
</p>

--- 
### `boolean isJSONLevelable(ItemStack stack)`
<p>
This Method checks whether an ItemStack is levelable due to JSON (Datapacks) or not
</p>

---
### `boolean isNBTDisabled(ItemStack stack)`
<p>
This Method checks whether an ItemStack is disabled via NBT or not
</p>

---
### `boolean isLevelingAsType(ItemStack stack, LevelingType type)`
<p>
This Method checks whether an ItemStack has a specific LevelingType (Including NBT and JSON)
</p>

---
### `boolean isLevelingAsType(ItemStack stack, LevelingType type,Predicate<LevelingType> extraCondition)`
<p>
This Method checks whether an ItemStack has a specific LevelingType (Including NBT and JSON)<br>

It also has an extraCondition in case you want to check an advanced LevelingType has extra data.
</p>

---
### `boolean calculateModifierAmount(double originalAmount, int level, LevelableAttribute levelableAttribute)`
<p>
This method calculates the amount an AttributeModifier's value changes for a level<br>
</p>
---
<br>

## Registries

WeaponLeveling has 2 Registries for components Levelable Items can have. They can be used to add Custom Implementations of these.

---
### LevelingFunctionRegistry
LevelingFunctions can be described rather simply. They are a code implementation of mathematical graphs that are used to calculate level progression xp cost. 

By default we have the following 3 Classes WeaponLeveling adds itself:

- `LinearFunction`
- `QuadraticFunction`
- `ExponentialFunction`

To add your own Function you need to create a new Class that extends the `LevelingFunction` Class.

It should look something like this:

```Java
public class CoolFunction extends LevelingFunction{

 
    @Override
    public long calculateProgress(int level, int startingAmount) {
        return 0;
    }


    @Override
    public void setData(JsonObject object) {
    }

    @Override
    public void setData(CompoundTag tag) {

    }

    @Override
    public void write(FriendlyByteBuf buf) {
    }
    @Override
    public void read(FriendlyByteBuf buf) {
    }

    
}
```

Now you need to implement the function that calculates the levels. In this case I will do a simple Linear Function.

For a Linear Function you need a new variable called `slope`. It controls how steep the angle is.

For that you need to add a Field to the class containing its default value. It cannot be static nor final. Making it public is also not recommended since you don't want to change the value live.

```Java
public class CoolFunction extends LevelingFunction{

    private int slope = 80;

    ...
}
```

Now we need to make sure the data is properly set via JSON and via NBT:

```Java
public class CoolFunction extends LevelingFunction{

    ...
    @Override
    public void setData(JsonObject object) {
        if(object.has("slope")) {
            // We don't want negative xp gain so we get the absolute value
            slope = Math.abs(object.get("slope").getAsInt()); 
        }
    }

    @Override
    public void setData(CompoundTag tag) {
        if(tag.contains("slope")) {
            // We don't want negative xp gain so we get the absolute value
            slope = Math.abs(tag.getInt("slope"));
        }
    }
    ...
}
```

Now we need to make sure it is communicated to the client Properly. Thus we make the encoder and decoder.

```Java
public class CoolFunction extends LevelingFunction{

    ...
    @Override
    public void write(FriendlyByteBuf buf) {
        buf.writeInt(slope);
    }

    @Override
    public void read(FriendlyByteBuf buf) {
        slope = buf.readInt();
    }
}
```

Finally we can implement the Function in the `calculateProgress` Method

```Java
public class CoolFunction extends LevelingFunction{

    ...
    @Override
    public long calculateProgress(int level, int startingAmount) {
        //startingAmount will always be the vertical shift in your function
        return (long) slope * level  + startingAmount;
    }
    ...
}
```

The Class is all setup now.
<br>

Now we want to register it. Do it in your Mod Initializer or a Method of a Class that gets called from the Mod Initializer.

```Java
public class CustomLevelingFunctions {

    public static final CoolFunction COOL = new CoolFunction();

    public static void register() {
        LevelingFunctionRegistry.register(
            new ResourceLocation("mymodid","cool"),
            COOL
            );
    }
}
```

Perfect, now datapacks and itemstacks can refer to the LevelingFunction called `mymodid:cool` and level up the items on your terms


---
### LevelingTypeRegistry
LevelingTypes are ways for your item to know whether something happening in game should give it xp. They are deeply implemented in WeaponLeveling's Code which means if you want to implement your own, registering them will only be the start


By default we have the following 6 Classes WeaponLeveling adds itself:

- `EmptyType` Nothing implemented in WeaponLeveling, so you have "static" Levelable Items
- `MeleeType` Melee Attacks on an Enemy
- `RangedType` Ranged Attacks on an Enemy
- `WornType` Wearing the item to level passively
- `PassiveHandType` Having the item in your offhand to level passively
- `PassiveInventoryType` Having the item in your inventory (Not offhand or armor) to level passively

Most don't carry any Data and are just glorified Booleans, however some like the WornType can carry the EquipmentSlot. This allows you to have the same LevelingType with extra conditions a datapack can specify.

Now let us make a Type for a theoretical Accessory mod, that adds rings and such.

To add your own LevelingType you need to create a new Class that extends the `LevelingType` Class.

```Java
public class AccessoryType extends LevelingType{


    @Override
    public void setData(JsonObject object) {
    }

    @Override
    public void setData(CompoundTag tag) {
    }

    @Override
    public void read(FriendlyByteBuf buf) {
    }

    @Override
    public void write(FriendlyByteBuf buf) {
    }
}
```

Now we imagine, our Accessory Mod has an enum called `AccessorySlot` which determines what slots our Levelable Accessory can be in


```Java
public class AccessoryType extends LevelingType{

    private List<AccessorySlot> slots = new ArrayList<>();
    ...
}
```

Now we need to make sure the data is properly set via JSON and via NBT:

```Java
public class AccessoryType extends LevelingType{
    ...
    @Override
    public void setData(JsonObject object) {
        if(object.has("slots") && object.get("slots").isJsonArray()) {
            for(var slot : object.get("slots").getAsJsonArray()) {
                try {
                    AccessorySlot accessorySlot = AccessorySlot.byName(slot.getAsString().toLowerCase());
                    slots.add(accessorySlot);
                }
                catch (Exception e) {
                    MyMod.LOGGER.error(slot.getAsString() + " is not a correct AccessorySlot");
                }

            }
        }
    }

    @Override
    public void setData(CompoundTag tag) {
        if(tag.contains("slots") && !tag.getList("slots", Tag.TAG_STRING).isEmpty()) {
            for(var slot : tag.getList("slots", Tag.TAG_STRING)) {
                if(slot instanceof StringTag stringTag) {

                    try {
                        AccessorySlot accessorySlot = AccessorySlot.byName(stringTag.getAsString().toLowerCase());
                        slots.add(accessorySlot);
                    }
                    catch (Exception e) {
                        MyMod.LOGGER.error(stringTag + " is not a correct AccessorySlot");
                    }
                }

            }
        }
    }
    ...
}
```

Now we need to make sure it is communicated to the client Properly. Thus we make the encoder and decoder.

```Java
public class AccessoryType extends LevelingType{
    ...
    @Override
    public void read(FriendlyByteBuf buf) {
        List<AccessorySlot> slotList = new ArrayList<>();
        int count = buf.readInt();
        for(int i = 0; i< count; i++) {
            try {
                slotList.add(AccessorySlot.byName(buf.readUtf()));
            } catch (Exception e) {
                MyMod.LOGGER.error(e);
            }
        }
        this.slots = slotList;
    }

    @Override
    public void write(FriendlyByteBuf buf) {
        buf.writeInt(slots.size());
        for(var slot : slots) {
            buf.writeUtf(slot.getName());
        }
    }
    ...
}
```

Now we just need an Accessor Method, that we can use outside of the `AccessoryType` Class.

```Java
public class AccessoryType extends LevelingType {
    ...
    public List<AccessorySlot> getSlots() {
        return slots;
    }
}
```
The Class is all setup now.
<br>

Now we want to register it. Do it in your Mod Initializer or a Method of a Class that gets called from the Mod Initializer.

```Java
public class CustomLevelingTypes {

    public static final AccessoryType ACCESSORY = new AccessoryType();

    public static void register() {
        LevelingTypeRegistry.register(
            new ResourceLocation("mymodid","accessory"),
            ACCESSORY
            );
    }
}
```


Now you can use the Type wherever you want to check if an accessory is actually leveling as the `AccessoryType`.

```Java
    ItemStack stack = player.getMainHandItem()

    if(LevelingAPI.isLevelingAsType(
        stack,
        CustomLevelingTypes.ACCESSORY,
        levelingType -> {
            return levelingType instanceof AccessoryType accessoryType && accessoryType.getSlots().contains(slot);
        }
    )) 
    {
        //Do your logic
    }
```


It is generally recommended to do this logic properly and as effecient as possible, since it might get called a lot.

If you want it to be passive like the WornType, a good spot to do your logic would be the `HitXPGainEvent.ITEM_POST` Event.
