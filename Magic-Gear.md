Spells can equip a character with armor, a weapon, armor specials, or weapon specials. 

For example, a character casts 'Ice Armor'. Their turn is taken up by casting the spell, which will automatically equip them with this new armor. 

Or they could cast 'Ice Talons' and gain ice claws. Note that this does not ATTACK, it simply equips the weapon. The character would then do `combat/attack` in the next round.

## Equipping Gear Without Casting
The code allows you to equip magical armor without casting the spell, but you can add [optional code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes#warn-when-equipping-magical-gear) which will warn players not to do it if they haven't cast the spell. 

This is useful for many situation where characters cast armor well before entering combat, and reduces the number of 'prep rounds' you have to run to let magic spells take effect. It's also helpful when someone may have cast Ice Talons, then thrown a fireball, then wanted to attack with Ice Talons once more.

## Configuration

`armor: <armor_name>`

`weapon: <weapon_name>`

`armor_specials: <armor_special_name>`

`weapon_specials: <weapon_special_name>`

These spells can have other effects included. If you include `fs3_attack`, the spell will equip and attack in the same round.

## Mechanics

These spells: 

1. Roll for success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. Equip the weapon, armor, weapon_special, or armor_special.
3. Track the weapon a weapon_special is applied to, if applicable, in order to re-apply the special if the weapon is un-equipped and then re-equipped.

Magic gear does not count the number of [[rounds]] that it is active and auto expire, as most other spells do. It could be made to do so, but all our gear spells simply lasted longer than most combats, so I never coded it. 

### Tracking Weapon and Armor Specials 

Casting spells means frequent swapping of weapons, often from something mundane, like a gun or a sword, to something magical, like a fireball, and then back.

[Optional code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes#remember-magical-weapon-specials) can be added to allow the system to 'remember' the weapon specials that have been equipped on a weapon so that it is maintained when the character swaps back to it.

There is no code for remembering armor specials, because armor tended not to change, so I never coded it. 

## Magic Gear in Lists

There is [[optional code|Optional-FS3-Code-Changes#remove-magical-weapons--armors-from-lists]] that will remove magical armors and weapons from the 'armor' and 'weapons' command in game and on the gear page on the web portal.