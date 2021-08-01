A stun is any spell which prevents the target from taking an action for a number of [[rounds]]. 

Stuns work on the same premise as FS3's [subdue](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#subdue-and-escape), save that the attacker does not have to continue to subdue the target; the magic will do it for them. Targets can attempt to combat/escape on their next round. 

There are no special provisions that allow some stuns to be easier or harder to escape than others, so keep that in mind when creating spells. 

## Configuration

A stun spell cannot have any other [[magic effects|Spells#spell-effects]]. 

`is_stun: true`

`rounds: <number_of_rounds>`

Stuns (like subdues) require a melee weapon, and roll the skill listed in the weapon. In most cases, you probably want this skill to be the spell's School, and so you may want a set of 'dummy' stun weapons to use, one for each school. This makes sure that the roll which determines a successful stun vs a resist is using the dice for the caster's magic school.

`weapon: <name_of_melee_weapon>`

**Be sure there is a weapon that matches weapon_name.** See [[FS3 Special Configuration]] for more info on configuring FS3 weapons, armor, and specials for spells.

Stuns CAN be configured with a damage type which makes them susceptible to [[shields]], but they do not actually do damage. The damage_type will only control whether certain shields have a chance to block them. Spells without a damage_type will use the default damage_type.

`damage_type: <damage type>`

## Mechanics

Stuns only work in combat. Targets have a chance to resist a stun in the same way they can resist a [subdue](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#subdue-and-escape).

Stuns last for a certain number of [[rounds]] and auto-expire when those rounds pass. Because of initiative order, a stun which is configured for 2 rounds actually lasts 2-3 rounds - if the attacker rolls a higher initiative than the target. 

Stun spells: 

1. Roll for success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. Check to see whether a [[shield|shields]] will block the stun. 
3. Determine stun success - does the stun take effect, or does the target resist the stun?
4. If successful, apply the stun and begin the round count. It the target does not escape, it will tell you how many rounds are left after each turn.
5. Auto-expire when the number of rounds have passed.

Read more about [[Spell Success Mechanics]].