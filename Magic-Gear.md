Spells can equip a character with armor, a weapon, armor specials, or weapon specials. 

For example, a character casts 'Ice Armor'. Their turn is taken up by casting the spell, which will automatically equip them with this new armor. 

Or they could cast 'Ice Talons' and gain ice claws. Note that this does not ATTACK, it simply equips the weapon. The character would then do `combat/attack` in the next round.

## Equipping Gear Without Casting
The code allows you to equip magical armor without casting the spell, but you can add [optional code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes#warn-when-equipping-magical-gear) which will warn players not to do it if they haven't cast the spell. 

This is useful for many situation where characters cast armor well before entering combat, and reduces the number of 'prep rounds' you have to run to let magic spells take effect. It's also helpful when someone may have cast Ice Talons, then thrown a fireball, then wanted to attack with Ice Talons once more.

## Expiration

Armor does not count the number of [[rounds]] that it is active and auto expire, as most other spells do. It could be made to do so, but all our armor spells simply lasted longer than most combats, so I never coded it. 

Weapons and weapon specials DO count rounds and will auto expire.

## Weapon and Armor Specials 

Casting spells means frequent swapping of weapons, often from something mundane, like a gun or a sword, to something magical, like a fireball, and then back.

[Optional code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes#remember-magical-weapon-specials) can be added to allow the system to 'remember' the weapon specials that have been equipped on a weapon so that it is maintained when the character swaps back to it.

There is no code for remembering armor specials, because armor tended not to change. 

## Magic Gear in Lists

There is [[Optional-FS3-Code-Changes#remove-magical-weapons--armors-from-lists|optional code]] that will remove magical armors and weapons from the 'armor' and 'weapons' command in game and on the gear page on the web portal.