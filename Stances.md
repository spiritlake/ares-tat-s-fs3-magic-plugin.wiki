Spells can change the [stance](https://aresmush.com/fs3/fs3-3/combat.html#stance) of a target. Stance spells can be configured to last a certain number of rounds. 

## Stance spell caution
Although the code continues to exist and work, I personally have depreciated the use of stance spells. Feedback suggested that players dislike stance spells, because it takes away their ability to make personal choices about how they are attacking (for example, they change their stance to reckless and then someone casts a spell which puts them in cover, which removes their stance mods).

Most of the things that can be accomplished with stances can now be accomplished in other ways, particularly via the use of [[shields]].

The primary use case for stance spells which remains is for spells which should mark someone as 'hidden' until they attack.

## Configuration

`stance: <name_of_stance>`

**Must match an [FS3 stance](https://aresmush.com/fs3/fs3-3/combat.html#stance). You can read about configuring those [here](https://aresmush.com/tutorials/config/fs3combat_misc.html#stances).** 

Stances can be configured with a damage type which makes them susceptible to shields, but they do not actually do damage. The damage_type will only control whether certain shields have a chance to block them. Spells without a damage_type will use the default damage_type.

`damage_type: <damage type>`

## Mechanics
Stance spells only work in combat.

Stance spells:

1. Roll for success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. Check to see whether a [[shield|shields]] will block the spell.
3.  Change the target's stance.

Read more about [[Spell Success Mechanics]].