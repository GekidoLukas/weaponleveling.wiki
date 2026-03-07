# Config


The config is separated into 3 different areas: Client, Leveling and General. The values are explained here.

## Client

The Client Config will not be synced from the server and is only for visual changes.

### Hold Shift to Show Level/XP (<font color="gray">holdShiftToShow</font>)
 ▶ Default Value = <font color="green">false</font>

Controls whether pressing **SHIFT** on your keyboard makes the Leveling ToolTip Visible (False means it always shows)

---
### Title Color (<font color="gray">titleColor</font>)
 ▶ Default Value = <font color="#BEFF78">12517240</font> (HEX <font color="#BEFF78">#BEFF78</font>)

Changes the color of the Title (**Item Level**)

---
### Arrow Color (<font color="gray">arrowColor</font>)
 ▶ Default Value = <font color="#BEFF78">12517240</font> (HEX <font color="#BEFF78">#BEFF78</font>)

Changes the color of the Arrow (**▶**)

---
### Text Color (<font color="gray">textColor</font>)
 ▶ Default Value = <font color="#949292">9736850</font> (HEX <font color="#949292">#949292</font>)

Changes the color of the Text (e.g. **Progress**)

---
### Values Color (<font color="gray">valuesColor</font>)
 ▶ Default Value = <font color="#EB5252">15422034</font> (HEX <font color="#EB5252">#EB5252</font>)

Changes the color of the Level or Progress Values (e.g. **187**)

---
### Shift Color (<font color="gray">shiftColor</font>)
 ▶ Default Value = <font color="#BEFF78">12517240</font> (HEX <font color="#BEFF78">#BEFF78</font>)

Changes the color of the Text that gets displayed if *holdShiftToShow* is enabled (**Press [Shift] to see the Level**)

---
### Broken Color (<font color="gray">brokenColor</font>)
 ▶ Default Value = <font color="#EB5252">15422034</font> (HEX <font color="#EB5252">#EB5252</font>)

Changes the color of the Tooltip that shows an Item is Broken (**Item is Broken**)


## Leveling

The Leveling Config will be synced from the server to the client and is the Fallback for all registered Levelable Items.

### Level Up Type (<font color="gray">level_up_type</font>)
 ▶ Default Value = <font color="green">TOAST</font> (Allowed <font color="orange">TOAST</font>/<font color="orange">ACTIONBAR</font>) [<font color="orange">Doesn't Sync to Client</font>]

Changes the levelup announcment Type. Toast is the Message displayed on the Top Right and Actionbar is the Message displayed above the Hotbar.

---
### Default XP for killing a Mob (<font color="gray">kill_xp</font>)
 ▶ Default Value = <font color="green">1</font> (min <font color="orange">0</font> / max <font color="orange">10000000</font>) [<font color="orange">Doesn't Sync to Client</font>]

The amount of XP that is added when killing a Mob.

---
### All Levelable Items are automatically Non-Vanish (<font color="gray">levelable_items_auto_unbreakable</font>)
 ▶ Default Value = <font color="green">true</font>

Enables or Disables the Feature of Levelable Items automatically being considered Non-Vanish to remain in a broken state after breaking.

---
### XP Amount for Hit (<font color="gray">hit_xp_amount</font>)
 ▶ Default Value = <font color="green">1</font> (min <font color="orange">0</font> / max <font color="orange">10000000</font>)

The amount of XP that is added when hitting a Mob.

---
### Chance for a Hit to cause XP (<font color="gray">hit_xp_chance</font>)
 ▶ Default Value = <font color="green">20</font> (min <font color="orange">0</font> / max <font color="orange">100</font>)

The Percentage of the Chance a hit actually adds the XP amount specified in *hit_xp_amount*.

---
### Max Item Level (<font color="gray">max_item_level</font>)
 ▶ Default Value = <font color="green">500</font> (min <font color="orange">0</font> / max <font color="orange">1000</font>)

The Maximum Level an Item can reach.

---
### Starting XP Amount (<font color="gray">starting_xp_amount</font>)
 ▶ Default Value = <font color="green">100</font> (min <font color="orange">0</font> / max <font color="orange">10000000</font>)

The XP Amount an Item needs to reach at level 0. Will be added to the amount that is used by the Leveling Function.

---
### XP RNG Modifier (<font color="gray">xp_apply_chance</font>)
 ▶ Default Value = <font color="green">50</font> (min <font color="orange">0</font> / max <font color="orange">100</font>)

The Percentage of the Chance XP gets added passively to armor.

---
### Value per Level (<font color="gray">value_per_level</font>)
 ▶ Default Value = <font color="green">0.1</font> (min <font color="orange">0.0</font> / max <font color="orange">100.0</font>)

The Amount that gets added to the Attribute per Level

## General

The General Config is for gerneral Configuration that is not specific to the Leveling System. 

### Apply the WeaponLeveling RangedAttribute to Bows, Crossbows, Tridents etc. (<font color="gray">apply_ranged_damage_attribute</font>) [<font color="red">Requires Restart</font>]
 ▶ Default Value = <font color="green">true</font>

Enables or Disables the Ranged Damage Attribute being added to Projectile Weapons. 

<font color="red">**IMPORTANT**</font> The Server performes a handshake on join. If the client has the opposite value enabled, it will disconnect instantly. Always make sure the client has this option set correctly on start. You may only want to turn this feature off if another mod adds its own Ranged Damage Attribute.

---
### Send Registry Information in Log (<font color="gray">send_registry_in_log</font>)
 ▶ Default Value = <font color="green">false</font>

Enables or Disables the Logging of Levelable Items being registered on reload/join. Can be used for debugging purposes. 

---
### Items don't vanish when breaking (<font color="gray">broken_items_wont_vanish</font>) [<font color="orange">Syncs to Client</font>]
 ▶ Default Value = <font color="green">true</font>

Enables or Disables the entire Feature that allows items to remain in a broken state after breaking so you can repair them again.
