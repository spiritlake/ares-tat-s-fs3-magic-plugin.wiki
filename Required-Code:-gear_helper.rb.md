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

