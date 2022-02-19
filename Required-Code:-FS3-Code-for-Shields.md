##  Defining magic_damage_type on weapon specials for use with [[shields]]

In **plugins\fs3combat\helpers\gear_helper.rb** in `def self.weapon_stat`: 

Replace:

       value = weapon[stat]
       return nil if !value

with

       value = weapon[stat]

***


Replace:

       if value.is_a? Integer
          value = value + special_value
       end

with

       if value.is_a? Integer
          value = value + special_value
       elsif stat == "magic_damage_type"
          value = special_value
       end

## Passing Spell Rolls Properly and Checking FS3 Attacks vs Shields

In **plugins\fs3combat\helpers\actions_helper.rb** in `def self.determine_attack_margin`: 

Replace

       def self.determine_attack_margin(combatant, target, mod = 0, called_shot = nil, mount_hit = false)

with

       def self.determine_attack_margin(combatant, target, mod = 0, called_shot = nil, mount_hit = false, result = nil)


***
 

Replace 

       attack_roll = FS3Combat.roll_attack(combatant, target, mod - combatant.recoil)

 with

       result ? attack_roll = result : attack_roll = FS3Combat.roll_attack(combatant, target, mod - combatant.recoil)


***


Directly before `combatant.log`

add

       stopped_by_shield = Magic.determine_margin_with_shield(target, combatant, weapon, attack_roll, defense_roll)
       if stopped_by_shield
         hit = stopped_by_shield[:hit]
         message = stopped_by_shield[:message]
       end
 