
Casting spells means frequent swapping of weapons, often from something mundane, like a gun or a sword, to something magical, like a fireball, and then back. 

This code allows the system to 'remember' the weapon specials that have been equipped on a weapon so that it is maintained when the character swaps back to it.


***

In **plugins\fs3combat\helpers\gear_helper.rb**, in `def self.set_weapon`, directly BEFORE `combatant.update(weapon_name: weapon)` insert

>      magic_specials = Magic.set_magic_weapon_specials(enactor, combatant, weapon)
>      magic_specials != nil ? specials = specials.concat([magic_specials]) : specials = specials

