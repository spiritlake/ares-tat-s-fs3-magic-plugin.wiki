Attack spells equip a weapon and attack with it in the same round. This is meant for weapons which are 'single use'. IE, you should not cast Fireball and then do combat/attack with Fireball equipped in the next round (although the code will let you). 

## Configuration
Unlike most other spells, attack spells cannot have other effects such as stunning, healing, or debuffing. The attack is the entire effect. Any other configured effects simply will not trigger.

`fs_attack: true`

`weapon: <weapon_name>`

**Be sure there is a weapon that matches weapon_name.** See [[FS3 Special Configuration]] for more info on configuring FS3 weapons, armor, and specials for spells.

## Mechanics

Attack spells roll:

1. For success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. To determine the attack's success - does the spell hit? What damage is done?

Read more about [[Spell Success Mechanics]].