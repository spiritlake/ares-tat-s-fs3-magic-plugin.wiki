Spells are built via configuration options in spell and FS3 config files. Examples may be seen in spells.yml and spells-more.yml. These are provided as **EXAMPLES ONLY** and **should not** be used in your game.

## Setting Up Spell Configuration Files

If you anticipate having more than about 50 spells, I highly suggest breaking your spells into separate config files. Mine are broken up by schools, but you could also do them by level, effect, or some other format that makes sense with your system. What spell is in what file makes no difference - it's purely for your own organizational sanity.

Each config file simply needs to have 'spells:' as the first line. See spells.yml and spells-more.yml as examples.

The spell's name is the primary value, and **it MUST be in Ruby titlecase**. IE: `Breath Of Healing` instead of `Breath of Healing`.

## Basic information

These options will be available in most spells.

Any options that are 'false', '0', or that do not apply may simply be left out of the individual spell. **Leaving out a boolean or numerical option implies 'false' or '0'.**

### Required 

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`desc:`**   | text string | Spell description. It's a good idea to enclose these in double quotes `"Desc"` to prevent any weirdness with the use of apostrophes in descriptions. Line breaks can be created with `\n`                                                                                                                                                 |
| **`effect`**  | text string | What the effect category is. Best to be consistent here - the spell   search draws from a list of all effects, so different spacing and   capitalization matters. |
| **`level:`**  | number      | Level of the spell. The range can be whatever you like, but be sure it   matches whatever is set up in spell_learn_helper.rb (def   self.spell_xp_needed).        |
| **`name`:**   | text string | Spell name. This is display only and does NOT need to be in ruby-version titlecase.                                                                                                                                                      |
| **`school:`** | text string | School of magic. Consistency in spelling and capitalization matters   here.                                                                                       |

### Optional

| Key            | Value Type  | Description                                                                                                                                                                                     |
|----------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`area:`**          | text string | How much area does the spell affect? Informational only - no code   enforces this.                                                                                                              |
| **`available:`**     | true/false  | If 'false', the spell will not appear in default searches and will be   labeled as not available to learn. Informational only - no code enforces this   and someone CAN start to learn it.      |
| **`casting_time:`**  | text string | How long the spell takes to cast. Informational only - no code enforces   this.                                                                                                                 |
| **`duration:`**      | text string | How long the spell lasts. Informational only - no code enforces this.   For spells that last a number of combat rounds, use '[[rounds]]'. Duration is generally a specific time, like 10 minutes. |
| **`is_potion:`**     | true/false  | Can the spell be made into a potion?                                                                                                                                                            |
| **`line_of_sight:`** | true/false  | Whether the spell requires line of sight on the target. Informational   only - no code enforces this.                                                                                           |
| **`range:`**         | text string | The range of the spell. Can be anything. Informational only - no code   enforces this.                                                                                                          |
| **`roll:`**          | true/false  | Is this a roll-only spell, ie, one with no coded effects? These are   things that rely on GMs or poses, such as creating fire or controlling wind.                                              |
| **`target_num:`**    | number      | Number of targets the spell can affect. If it can only affect the   caster, leave this option out.                                                                                              |
| **`desc:`**         | text string | Spell description                                                                                                                                                                               |
| **`effect`**        | text string | What the effect category is. Best to be consistent here - the spell   search draws from a list of all effects, so different spacing and   capitalization matters.                               |

## [[Healing]] and [[Restoring Magic Energy|Magic Energy]]

| Key                 | Value Type | Description                                                                                                                           |
|---------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------|
| **`heal_points:`**  | number     | How many points of healing does the spell do? Be sure to read the section on how magical healing works when choosing these.         |
| **`energy_points:`**  | number     | How many points does the spell add to the character's [[magic energy]] pool?     |

## FS3 Combat Spells

Any options that are 'false', '0', or that do not apply may simply be left out of the individual spell. **Leaving out a boolean or numberical option implies 'false' or '0'.**

See [[FS3 Special Configuration]] for more info on configuring FS3 weapons, armor, and specials for spells.

### [[Attacks]] 

| Key                     | Value Type  | Description                                                                                                                                   |
|-------------------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **`damage_desc:`**      | text string | For spells which inflict straight damage, what should the description of   the damage be?                                                     |
| **`damage_inflicted:`** | text string | For spells which inflict straight damage, what is the severity   of damage inflicted. Should match FS3 standards.                             |
| **`damage_type:`** | text string | What type of damage does the spell inflict. Consistency is important. This is how [[shields]] know what spells they affect. Spells with no 'damage_type' configured inflict the (configurable) default damage type. For spells which should bypass shields all together (for example, a spell that draws the air from your lungs), use 'Bypass.'         |
| **`fs3_attack:`**       | true/false  | Does the spell trigger an attack (including suppressing) when   cast. These spells change weapons and attack with them in a single   action.  |
| **`weapon:`**           | text string | If the spell requires a weapon, what is the weapon? Requires a matching FS3 weapon configured. Weapon names should use the spell name, because some code uses the weapon name to determine the spell cast.                                          |

### [[Stuns]]

| Key            | Value Type | Description                                                    |
|----------------|------------|----------------------------------------------------------------|
| **`is_stun:`** | true/false | Is the spell a [stun](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Stuns)? Spells can ONLY stun OR attack, not both. |
| **`rounds:`**  | number     | How many [[rounds]] is the spell in effect?    |
| **`damage_type:`** | text string | What type of damage does the spell inflict. Consistency is important. This is how [[shields]] know what spells they affect. Spells with no 'damage_type' configured inflict the (configurable) default damage type. For spells which should bypass shields all together (for example, a spell that draws the air from your lungs), use 'Bypass.'         |
| **`weapon:`**           | text string | What is the weapon? For stuns, must be a melee weapon.Requires a matching FS3 weapon configured. Weapon names should use the spell name, because some code uses the weapon name to determine the spell cast.    

### [[Armor|Magic Gear]]

| Key           | Value Type  | Description                                                                                   |
|---------------|-------------|-----------------------------------------------------------------------------------------------|
| **`armor:`**  | text string | If the spell requires a armor, what is the armor? Requires a matching [FS3 armor](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/FS3_Special_Configuration) configured. |
| **`armor_specials:`**  | text string |  If the spell requires an armor special, what is the special? Requires a matching [FS3 weapon_special](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/FS3_Special_Configuration) configured. |

### [[Weapons|Magic Gear]]

| Key                    | Value Type  | Description                                                                                                       |
|------------------------|-------------|-------------------------------------------------------------------------------------------------------------------|
| **`weapon:`**          | text string | If the spell requires a weapon, what is the weapon? Requires a matching [FS3 weapon](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/FS3_Special_Configuration) configured.                  |
| **`weapon_specials:`** | text string | If the spell requires a weapon_special, what is the special? Requires a matching [FS3 weapon_special](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/FS3_Special_Configuration) configured. |

### [[Mods]]

| Key                | Value Type | Description                              |
|--------------------|------------|------------------------------------------|
| **`attack_mod:`**  | number     | Mod to attack in combat.                 |
| **`defense_mod:`** | number     | Mod to defense in combat.                |
| **`init_mod:`**    | number     | Mod to initiative in combat.             |
| **`spell_mod:`**   | number     | Mod to spell casting in combat.          |
| **`rounds:`**      | number     | How many [[rounds]] is the spell in effect?  |

### [[Reviving, and Resurrecting|Reviving and Resurrecting]]

| Key                 | Value Type | Description                                                                                                                           |
|---------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------|
| **`is_res:`**       | true/false | Does the spell return a dead character to life? Does not heal (unless heal points are also configured). See the section on death for more info.                                             |
| **`is_revive:`**    | true/false | Does the spell revive a knocked out character and return them to the fight? Does not heal (unless heal points are also configured).  |
| **`auto_revive:`**    | true/false | Does the spell automatically revive a knocked out character and return them to the fight? Sets their action (bypassing the 'you cannot act while KO'd' warning), auto-succeeds the cast, and heals all unhealed damage.  |

### [[Shields]]

| Key              | Value Type | Description                                                      |
|------------------|------------|------------------------------------------------------------------|
| **`is_shield:`** | true/false | Is the spell a [shield](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Shields)? |
| **`rounds:`**    | number     | How many [[rounds]] is the spell in effect?                         |
| **`shields_against`** | text string | What type of damage does a shield protect against? Use a specific damage type to affect only one, or 'All' to affect all damage types. Spells with no 'damage_type' configured inflict the (configurable) default damage type. Spells which should bypass a shield check should have a 'damage_type' of Bypass.

### [[Stances]]

| Key           | Value Type  | Description                                                                                                                                                                    |
|---------------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`stance:`** | text string | Changes the [stance](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Stances) of the target. Must match an [FS3 stance](https://aresmush.com/fs3/fs3-3/combat.html#stance). You can read about configuring those   [here](https://aresmush.com/tutorials/config/fs3combat_misc.html#stances). |
| **`damage_type:`** | text string | What type of damage does the spell inflict. Consistency is important. This is how [[shields]] know what spells they affect. Spells with no 'damage_type' configured inflict the (configurable) default damage type. For spells which should bypass shields all together (for example, a spell that draws the air from your lungs), use 'Bypass.'         |
| **`rounds:`**    | number     | How many [[rounds]] is the spell in effect?                         |


