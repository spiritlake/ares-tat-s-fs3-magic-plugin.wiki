This removes magical armors and weapons from the 'armor' and 'weapons' command in game and on the gear page on the web portal. Because many spells use a custom weapon or armor, this cuts down on spam and helps players understand which weapons and armor they can equip without casting a spell.

***

### On game

In **plugins\fs3combat\commands\gear\armor_list_cmd.rb** replace

       template = GearListTemplate.new FS3Combat.armors, t('fs3combat.armor_title')

with 

       template = GearListTemplate.new Magic.mundane_armors, t('fs3combat.armor_title')


***


In **plugins\fs3combat\commands\gear\weapons_list_cmd.r**b replace

       template = GearListTemplate.new FS3Combat.weapons, t('fs3combat.weapons_title')

with 

       template = GearListTemplate.new Magic.mundane_weapons, t('fs3combat.weapons_title')

***

### Web Portal


In **plugins\fs3combat\web\gear_list_request_handler.rb** replace 

       weapons: build_list(FS3Combat.weapons),
       armor: build_list(FS3Combat.armors),

with

       weapons: build_list(Magic.mundane_weapons),
       armor: build_list(Magic.mundane_armors),