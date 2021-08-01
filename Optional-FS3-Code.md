Some changes to FS3 are optional depending on whether you want to use that functionality. 

### Remove Magical Weapons & Armors From Lists
This removes magical armors and weapons from the 'armor' and 'weapons' command in game and on the gear page on the web portal. 

In **plugins\fs3combat\commands\gear\armor_list_cmd.rb** replace

>         template = GearListTemplate.new FS3Combat.armors, t('fs3combat.armor_title')

with 

>         template = GearListTemplate.new Magic.mundane_armors, t('fs3combat.armor_title')

In **plugins\fs3combat\commands\gear\weapons_list_cmd.r**b replace

>         template = GearListTemplate.new FS3Combat.weapons, t('fs3combat.weapons_title')

with 

>         template = GearListTemplate.new Magic.mundane_weapons, t('fs3combat.weapons_title')

In **plugins\fs3combat\web\gear_list_request_handler.rb** replace 

>          weapons: build_list(FS3Combat.weapons),
>          armor: build_list(FS3Combat.armors),

with

>          weapons: build_list(Magic.mundane_weapons),
>          armor: build_list(Magic.mundane_armors),

## Weapon Special Groups
Allows weapons to be configured with a group they belong to, so that weapon specials can be applied to all weapons in the group instead of individually. See [[FS3 Special Configuration]] for more information.

In **plugins\fs3combat\commands\gear\combat_weapon_cmd.rb** replace

>      def check_special_allowed
>        return nil if !self.specials
>        allowed_specials = FS3Combat.weapon_stat(self.weapon, "allowed_specials") || []
>        self.specials.each do |s|
>          return t('fs3combat.invalid_weapon_special', :special => s) if !allowed_specials.include?(s)
>        end
>        return nil
>      end

with

>      def check_special_allowed
>        return nil if !self.specials
>        special_group = FS3Combat.weapon_stat(weapon, "special_group") || ""
>        allowed_specials = Global.read_config("fs3combat", "weapon special groups", special_group) || [] 
>        self.specials.each do |s|
>          return t('fs3combat.invalid_weapon_special', :special => s) if !allowed_specials.include?(s.downcase)
>        end
>        return nil
>      end

## Remove Magical Weapon, Armor, and Specials Options From Web Combat

In **plugins\fs3combat\web\get_combatant_request_handler.rb** replace

>           options: {
>             weapons: AresMUSH::FS3Combat.weapons.keys.sort,
>             weapon_specials: AresMUSH::FS3Combat.weapon_specials.keys.sort,
>             armor_specials:  AresMUSH::FS3Combat.armor_specials.keys.sort,
>             armor: AresMUSH::FS3Combat.armors.keys.sort,

with

>          options: {
>            weapons: AresMUSH::Magic.mundane_weapons.keys.sort,
>            weapon_specials: AresMUSH::Magic.mundane_weapon_specials.keys.sort,
>            armor_specials:  AresMUSH::FS3Combat.armor_specials.keys.sort,
>            armor: AresMUSH::Magic.mundane_armors.keys.sort,

## Warn When Equipping Magical Gear

Allows combat to emit a warning when someone equips magical gear without casting a spell.

In **plugins\fs3combat\commands\gear\combat_armor_cmd.rb** add the following directly after handle:


>Magic.warn_if_magic_gear(self.armor)


In **plugins\fs3combat\commands\gear\combat_weapon_cmd.rb** add the following directly after handle:

>Magic.warn_if_magic_gear(self.weapon)


## Remember Magical Weapon Specials
Casting spells means frequent swapping of weapons, often from something mundane, like a gun or a sword, to something magical, like a fireball, and then back. 

This code allows the system to 'remember' the weapon specials that have been equipped on a weapon so that it is maintained when the character swaps back to it.

In **plugins\fs3combat\helpers\gear_helper.rb**, in `def self.set_weapon`, insert

>magic_specials = Magic.set_magic_weapon_specials(enactor, combatant, weapon)<br>
>      magic_specials != nil ? specials = specials.concat([magic_specials]) : specials = specials

directly BEFORE `combatant.update(weapon_name: weapon)`
