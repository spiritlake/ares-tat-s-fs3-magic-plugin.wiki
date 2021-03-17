Shields offer protection against spells which do a certain damage type, either stopping the spell entirely or reducing the damage.

Shield spells set a shield on the target that is equal to the shield caster's roll - which means that a caster with more dice will usually cast stronger shields. Potions give a set shield value of 2.

Shields have a chance to stop certain spells entirely by checking the caster's roll against the strength of the shield. Shields do not stack; if more than one appropriate shield is active, the strongest shield will be used in the check.

A roll less than or equal to the shield's strength is blocked entirely.  If an opposing spell of the correct type makes it through the shield, Endure Fire and Endure Cold will reduce the damage by `-20 - (shield_strength*5)` (out of 100). So a shield of strength 3 will reduce the damage by -35, and a shield of strength 5 will reduce it by -45.

Shields block friendly casting, but do NOT block casting on yourself. Shields do NOT block shrapnel hits, but they do reduce damage from shrapnel (this is because of how shrapnel works in core FS3, where you have a randomly generated amount of shrapnel that always hits if the amount of shrapnel > 0).

These spells can be cast both in and out of combat, and a shield will carry over into combat (though not vice versa). Both caster and target must be either in or out of combat - you can't have one in and one out.


## Configuring Shields & Damage Types

In **magic.yml**:

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`shields_against_all_exceptions:`** | text string | Shields which protect against 'All' damage types won't protect against damage types listed here.  |
| **`default_damage_type:`** | text string | Spells without a specified damage type default to this. This MUST have a value.  |
| **`type_does_damage:`** | true/false | Controls whether a failed shield returns a 'the damage is reduced' message. Some spell/shield combinations may not have physical damage component, such a spell which can read minds.   |

In **spell configuration**: 

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`is_shield:`** | true/false  | Whether the spell should be cast as a shield.  |
| **`shields_against:`** | text string | The type of damage a spell protects against. Should be a single damage type or 'All' to protect against all damage types (exceptions can be configured in magic.yml).   |
| **`damage_type:`** | text string | What type of damage does the spell inflict. Spells with no 'damage_type' configured inflict the default damage type. For spells which should bypass shields all together (for example, a spell that draws the air from your lungs), use 'Bypass.'   |

In **FS3 weapon configuration**: 

| Key           | Value Type  | Description                                                                                                                                                       |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`magic_damage_type:`** | text string | What type of damage does the weapon or weapon_special inflict.   |

There is NO NEED to duplicate damage types for weapons called by spells that already have a damage_type. This is primarily used for weapons not directly called by spells, such as shrapnel, or effects one might cast ona  weapon, such as fire. It could also be used for magical weapons that inflict a specific type of damage.

Weapons can only have ONE type of magic_damage; the magic_damage_type on an equipped weapon_special overwrites magic_damage_type on a weapon. A magic sword that does cold damage, but which has a fire weapon special on it, will do fire damage. 

Weapons with no 'damage_type' configured inflict the default damage_type. For weapons which should bypass shields all together, use 'Bypass.' 

When looking for the damage type a spell inflicts, it checks in this order: 

1) damage_type set on the spell
2) magic_damage_type set on the weapon_special
3) magic_damage_type set on the weapon
4) default_damage_type


