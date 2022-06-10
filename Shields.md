Shields offer protection against spells which do a certain damage type, either stopping the spell entirely or reducing the damage of an attack.

Shields block friendly casting, but do NOT block casting on yourself or the use of a potion. Shields can be cast both in and out of combat, and a shield will carry over into combat.


## Configuration

### Damage Types and Shields Against

The two options that control what shield will be in effect against what spell or weapon are `damage_type` and `shields_against`.  Damage types do not have to be literal physical damage. It could reflect psychic damage, emotional damage, or some other type. 

The important thing is that your `damage_type`s and `shields_against`s are in sync. These are dynamic and can be changed at any time - you don't need to know every damage type you might ever want at the start.

You can also create a damage_type which no shields can stop by being sure no spells are configured to `shields_against` that type AND by adding it to your `shields_against_all_exceptions`.

#### Default Notes

There is one default **shields_against** option: 

* All - The shield should protect against all types of damage EXCEPT those listed in `shields_against_all_exceptions`. 

There are several default **damage_type** options included:

* Physical - The spell does general physical damage and **should** be affected by shields which shield against 'All'
* Bypass - The spell **should not** be affected by shields which shield against 'All', whether it does damage or not.
* None - The spell does not do damage, and ****should**** be affected by shields which shield against 'All'


### Configuration Options

In **magic.yml**:

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`shields_against_all_exceptions:`** | text string | Shields which protect against 'All' damage types won't protect against damage types listed here.  |
| **`default_damage_type:`** | text string | Spells without a specified damage type default to this. This MUST have a value. The default is 'Physical', but this can be safely changed. |
| **`type_does_damage:`** | true/false | Controls whether a failed shield returns a 'the damage is reduced' message. Some spell/shield combinations may not have physical damage component, such a spell which can read minds, or a stun spell that you want to be affected by a shield, but not return the message. Types not listed here will default to false.   |
|**`shield_base_defense:`** | number | The minimum number a shield should reduce damage by when an attack bypasses it. This will be subtracted from the damage roll and will affect where the attack falls on the [FS3 damage table](https://www.aresmush.com/tutorials/config/fs3combat_damage.html#damage_table). |
|**`shield_strength_multiplier:`** | number | The number by which then shield strength should be multiplied. This number is then subtracted from the shield_base_defense when an attack bypasses it. The total will be subtracted from the damage roll and will affect where the attack falls on the [FS3 damage table](https://www.aresmush.com/tutorials/config/fs3combat_damage.html#damage_table). |


In **spell configuration**: 

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`is_shield:`** | true/false  | Whether the spell should be cast as a shield.  |
| **`shields_against:`** | text string | The type of damage a spell protects against. Should be a single damage type or 'All' to protect against all damage types (exceptions can be configured in magic.yml).   |
| **`damage_type:`** | text string | What type of damage does the spell inflict. Spells with no 'damage_type' configured inflict the default damage type. For spells which should bypass shields all together but still do damage (for example, a spell that draws the air from your lungs), use 'Bypass'. For spells which should bypass shields but do not do damage, use 'None'.  |

In **FS3 weapon configuration**: 

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`magic_damage_type:`** | text string | What type of damage does the weapon or weapon_special inflict.   |

### Damage types: spells, weapons, weapon_specials, and default

There is NO NEED to duplicate damage types for weapons called by spells that already have a damage_type. This is primarily used for weapons not directly called by spells, such as shrapnel, or effects one might cast ona  weapon, such as fire. It could also be used for magical weapons that inflict a specific type of damage.

Weapons can only have ONE type of magic_damage; the magic_damage_type on an equipped weapon_special overwrites magic_damage_type on a weapon. A magic sword that does cold damage, but which has a fire weapon special on it, will do fire damage. <-- Is this right. Doesn't the weapon override the special?

Weapons with no 'damage_type' configured inflict the default damage_type. For weapons which should bypass shields all together, use 'Bypass.' 

When looking for the damage type a spell inflicts, it checks in this order: 

1) damage_type set on the spell
2) magic_damage_type set on the weapon_special
3) magic_damage_type set on the weapon
4) default_damage_type

## Mechanics

Shields can be cast both in and out of combat, and a shield will carry over into combat.

These spells:

1. Roll for success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. Set the shield. 
3. Track the number of rounds it is active, and auto-expire.

### Strength

* Shield spells set a shield on the target that is equal to the shield caster's roll - which means that a caster with more dice will usually cast stronger shields. 
* Potions give a set shield value of 2.

### Shields vs combat attacks

Shields have a chance to stop certain spells entirely by checking the caster's roll against the strength of the shield. Shields do not stack; if more than one appropriate shield is active, the strongest shield will be used.

Shields block friendly casting, but do NOT block casting on yourself or the use of a potion. 

* A roll less than or equal to the shield's strength is blocked entirely.  
* A damage-inflicting attack which is not stopped by the shield will reduce the damage by `-shield_base_defense - (shield_strength_multiplier*shield_strength)` (By default, `-20 - (shield_strength*5)`) (out of 100). So a shield of strength 3 will reduce the damage by -35, and a shield of strength 5 will reduce it by -45.
* Shields do NOT block shrapnel hits, but they do reduce damage from shrapnel (this is because of how shrapnel works in core FS3, where you have a randomly generated amount of shrapnel that always hits if the amount of shrapnel > 0).

### Shields out of combat

Shields block friendly casting, but do NOT block casting on yourself or the use of a potion. 

Spells cast outside of combat will still check to see whether a shield blocks its effects, but the result is simply an emitted message for RP purposes. 

