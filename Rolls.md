Some spells have no coded effect beyond the success roll, which determines whether the spell fails or succeeds and tracks the expenditure of [[magic energy]]. 

These are what I call 'utility' spells. As long as the effect only impacts _story _ and not mechanics, it is a utility spell - and there is no limit to them.

These are things like speaking telepathically, creating light, changing someone's hair color, walking through walls, and much more. In these instances, it is up to the GM or the players to determine the exact effect and their consequences.

While these spells may at first glance seem to be the least important spells, they are in actually some of the most fun and most problematic spells on a game. Because you are not constantly thinking about the balance of combat numbers, it's possible to create spells which end up far more powerful than you intended - sometimes in ways that can ruin RP fun. 

A spell to travel anywhere in the world SEEMS fun - and it is, the first few times. Then you begin to realize that you've eliminated the fun of travel RP, the dramatic tension of having no easy escape, the possibility of 'stuck in an elevator,' and many other fun RP tropes. 

Think carefully about utility spells and their limits. Be are creative as possible - because your players absolutely will be!

## Configuration
`roll: true`

`damage_type: <damage_type>` 

Utility spells can be configured with a damage type which makes them susceptible to shields, but they do not actually do damage. The damage_type will only control whether certain shields have a chance to block them. Spells without a damage_type will use the default damage_type.

## Mechanics

These spells roll:

1. For success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. Check to see whether a shield will block the spell.
3. Emit a message.

There are no other coded effects.

Read more about [[Spell Success Mechanics]].