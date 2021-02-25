Spells are built via config files and a variety of options. If you anticipate having more than about 50 spells, I highly suggest breaking your spells into separate config files. Mine are broken up by schools, but you could also do them by level or some other format that makes sense with your system. Each config file simply needs to have 'spells:' as the first line. 

Any options that are 'false', '0', or that do not apply may simply be left out of the individual spell.

## Basic information

These options will be available in most spells.

**`area:`** _text string_ - How much area does the spell affect? Informational only - no code enforces this.

**`available:`**  _true/false_ - If 'false', the spell will not appear in default searches and will be labeled as not available to learn. Informational only - no code enforces this and someone CAN start to learn it.

**`casting_time:`**  _text string_ - How long the spell takes to cast. Informational only - no code enforces this.

**`desc:`** _text string_ - Spell description. 

**`duration:`** _text string_ - How long the spell lasts.  Informational only - no code enforces this. For spells that last a number of combat rounds, use 'rounds'. Duration is generally a specific time, like 10 minutes.

**`effect`** _text string_ - What the effect category is. Best to be consistent here - the spell search draws from a list of all effects, so different spacing and capitalization matters.

**`is_potion:`** _true/false_ - Can the spell be made into a potion?

**`level:`** _number_ - Level of the spell. The range can be whatever you like, but be sure it matches whatever is set up in spell_learn_helper.rb (def self.spell_xp_needed).

**`line_of_sight:`** _true\false_ - Whether the spell requires line of sight on the target. Informational only - no code enforces this.
`name:` text string - Spell name.

**`range:`** _text string_ - The range of the spell. Can be anything.  Informational only - no code enforces this.

**`roll:`** _true/false_ - Is this a roll-only spell, ie, one with no coded effects? These are things that rely on GMs or poses, such as creating fire or controlling wind.

**`school:`** _text string_ - School of magic. Consistency matters here. 

**`target_num:`** _number_ - Number of targets the spell can affect. If it can only affect the caster, leave this option out.

## FS3 Combat Spells

### Attacks 

**`damage_desc:`** _text string_ - For spells which inflict straight damage, what should the description of the damage be?

**`damage_inflicted:`** _text string_ - For spells which inflict straight damage, what is the severity of damage inflicted. Should match FS3 standards.

**`fs3_attack:`** _true/false_ - Does the spell trigger an attack (including suppressing) when cast. These spells change weapons and attack with them in a single action. 

**`weapon:`** _text string_ - If the spell requires a weapon, what is the weapon? Requires a matching FS3 weapon configured.

### Stuns

**`is_stun:`** _true/false_ - Is the spell a stun? Spells can ONLY stun OR attack, not both.

**`rounds:`** _number_ - How many rounds is the spell in effect? 

### Armor

**`armor:`** _text string_ - If the spell requires a armor, what is the armor? Requires a matching FS3 armor configured.

### Weapons

**`weapon:`** _text string_ - If the spell requires a weapon, what is the weapon? Requires a matching FS3 weapon configured.

**`weapon_specials:`** _text string_ - If the spell requires a weapon_special, what is the special? Requires a matching FS3 weapon_special configured.

### Combat Mods

**`attack_mod:`** _number_ - Mod to attack in combat.

**`defense_mod:`** _number_ - Mod to defense in combat.

**`init_mod:`** _number_ - Mod to initiative in combat.

**`spell_mod:`** _number_ - Mod to spell casting in combat.

**`rounds:`** _number _- How many rounds is the spell in effect? 

### Healing, Reviving, and Resurrecting

**`heal_points:`** _number _- How many points of healing does the spell do? Be sure to read the section on how magical healing works when choosing these.

**`is_res:`** _true/false_ - Does the spell return a dead character to life? See the section on death for more info.

**`is_revive:`** _true/false_ - Does the spell revive a knocked out character and return them to the fight? Does not heal (unless heal points are also configured) 

### Shields

**`is_shield:`** _true/false_ - Is the spell a shield? See the section on shields for more info.

**`rounds:`** _number_ - How many rounds is the spell in effect? 

### Stances

**`stance:`** _text string_ - Changes the stance of the target. Must match an FS3 stance.You can read about configuring those [here](https://aresmush.com/tutorials/config/fs3combat_misc.html#stances).


