Spells create a magical effect or a combination of magical effects. All spells can be cast both in and out of combat, but they may have slightly different coded effects in each.

Spells each have a level. Spells cannot be 'leveled up' - instead, you must learn a new, higher version level of the spell. Higher level spells are more difficult to cast, and they cost more [[magic energy]]. 

# Creating Spells

Spells are created via configuration files. See [[configuring spells]] for more information on inputting spells into the system. 

See [[balancing spells]] for some thoughts on how to create a semi-balanced spell system.

# Learning Spells

Spells, like FS3 action skills, can only be [learned](https://aresmush.com/tutorials/config/fs3skills_xp.html#days_between_learning) once every X days. You can configure how many days must pass between learning in 'magic.yml' (`days_between_learning_spells`). The default is 7 days. 

You'll likely want to raise your [weekly XP](https://aresmush.com/tutorials/config/fs3skills_xp.html#periodic_xp) to 2 or 3 to account for the XP cost of learning spells.


# Spell Effects

Spells can accomplish a wide variety of effects, including applying modifiers, inflicting damage, doing an FS3 attack, applying a shield to prevent damage, healing, and more.

## Utility Spells

There is an endless level of creativity to be found in what I call 'utility' spells - that is, spells where the system simply rolls for success, but does not perform any other coded action. As long as the effect only impacts _story _and not _mechanics_, it is a utility spell - and there is no limit to them. 

These are things like speaking telepathically, creating light, changing someone's hair color, walking through walls, and much more. In these instances, it is up to the GM or the players to determine the exact effect and their consequences.

## Healing & Magical Energy

Healing and spells which return [[magic energy]] work outside of combat. Healing spells work on the same process as FS3's [treat](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#treat) command. Read more about [[healing]] and [[restoring magic energy|Magic-Energy#regaining-magic-energy]].

## Shields

Shields offer protection against spells which do a certain damage type, either stopping the spell entirely or reducing the damage, for a certain number of [[rounds]]. Read more about [[shields]].

## FS3 Combat

All spells will roll for success both in and out of combat, but some spells have extra mechanical functionality that only is only automated when in an [FS3 combat](https://aresmush.com/fs3/fs3-3/combat.html). Outside of combat, these spells essentially become 'utility' spells. You can cast them, but they won't actually DO anything. 

In combat, every spell takes one [[round|rounds]] to cast. Any spell which takes more than one round to cast will need to be GMed in some other way; the system will not track this.

### Mods

Spells can apply mods which last for a certain number of [[rounds]]. Mods can be made to attack, defense, initiative, spell casting, or any combination of the above. In combat, the mods are applied automatically. Out of combat, players will need to remember to cast with the appropriate mods. Read more about [[mods]].

### Gear

Spells can equip a character with armor, a weapon, armor specials, or weapon specials. Read more about [[Magic Gear]].

### Attacks

Attack spells equip a weapon and attack with it in the same round. This is meant for weapons which are 'single use'. IE, you should not cast Fireball and then do `combat/attack` with Fireball equipped in the next round (although the code will let you - I should change that). Read more about [[attacks]].

### Stuns

A stun is any spell which prevents the target from taking an action for a number of [[rounds]]. Read more about [[stuns]].

### Stances

Stance spells change the stance of a target for a number of [[rounds]]. Read more about [[stances]].

### Reviving and Resurrecting 

Reviving brings a target back from a KO and allows them to act in the next round. Resurrecting brings someone back from the dead (if [[death]] is in use) and revives them. Read more about [[reviving & resurrecting]].


# Spell Mechanics

Spells base their success on a roll of Magic+School+mods. Higher level spells are more difficult to cast. This is reflected via negative mods that increase with the spell level. In combat, spells can succeed in their cast, but not in their effect. This is because combat rolls are often opposed rolls that take into account the caster's aim or the target's ability to dodge attacks.

Read more about the [[mechanics of spell success|Spell Success Mechanics]].
