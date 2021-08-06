While I tried to keep intrusions into core FS3 code to a minimum, some changes are required for the plug-in to work properly. These are changes you MUST make. There are also some [[optional FS3 code changes]] that you can choose to make or ignore.

## FS3 Custom Hooks

There are a few things to add in the [FS3Combat custom hooks](https://aresmush.com/tutorials/code/fs3-roadmap.html#custom-hooks) file (**plugins\fs3combat\custom_hooks.rb**): 

To add `combat/potion` and `combat/spell`, you'll need to set your custom actions:

>def self.custom_actions<br>
>   &nbsp;&nbsp;&nbsp;&nbsp; {<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;'spell' => SpellAction,<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;'potion' => PotionAction<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;}<br>
>end

You'll also need to add a custom newturn hook:

>    def self.custom_new_turn_reset(combatant)<br>
>      &nbsp;&nbsp;&nbsp;&nbsp;Magic.spell_newturn(combatant) <br>
>    end

## Other FS3 Changes

### Defining magic_damage_type on weapon specials for use with [[shields]]

In **plugins\fs3combat\helpers\gear_helper.rb** in `def self.weapon_stat`: 

Replace:
> value = weapon[stat]<br>
> return nil if !value

with

> value = weapon[stat]

AND replace:

> if value.is_a? Integer<br>
>&nbsp;&nbsp;&nbsp;&nbsp;    value = value + special_value<br>
>end

with

> if value.is_a? Integer<br>
>&nbsp;&nbsp;&nbsp;&nbsp;    value = value + special_value<br>
>elsif stat == "magic_damage_type"<br>
>&nbsp;&nbsp;&nbsp;&nbsp;     value = special_value<br>
>end

### Passing Spell Rolls Properly and Checking FS3 Attacks vs Shields

In **plugins\fs3combat\helpers\actions_helper.rb** in `def self.determine_attack_margin`: 

Replace

`def self.determine_attack_margin(combatant, target, mod = 0, called_shot = nil, mount_hit = false)`

with

`def self.determine_attack_margin(combatant, target, mod = 0, called_shot = nil, mount_hit = false, result = nil)`

AND 

replace 

`attack_roll = FS3Combat.roll_attack(combatant, target, mod - combatant.recoil)`

 with

`result ? attack_roll = result : attack_roll = FS3Combat.roll_attack(combatant, target, mod - combatant.recoil)`

AND 

Directly before `combatant.log`

add

>stopped_by_shield = Magic.determine_margin_with_shield(target, combatant, weapon, attack_roll, defense_roll)<br>
>     if stopped_by_shield<br>
>&nbsp;&nbsp;&nbsp;&nbsp; hit = stopped_by_shield[:hit]<br>
>&nbsp;&nbsp;&nbsp;&nbsp; message = stopped_by_shield[:message]<br>
>      end
 