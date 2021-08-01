Healing works both in and out of combat and is, in concept, fairly straightforward. It's good to understand how [wounds and healing work in FS3](https://www.aresmush.com/fs3/fs3-3/combat.html#healing). FS3 does not have a concept of 'hit points', but it does have 'healing points' which are applied to heal a wound from one level to the next. This is important to keep in mind when configuring spells which heal.

## Configuration

`heal_points: <number_of_heal_points>` 	

Keep in mind what you have set in your [FS3 damage config](https://aresmush.com/tutorials/config/fs3combat_damage.html#healing_points) . You can adjust how many healing points it takes to move from one wound level to the next.

Spells which heal can also have other [[magical effects|Spells#spell-effects]].

## Mechanics

Healing spells work on the same process as FS3's [treat](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#treat) command. 

A wound can be healed or treated once, and only within a short period of time after obtaining the wound. Once a wound has begun to heal, either via a spell, treatment, or the healing cron, it cannot be healed or treated further. 

Wounds which may be healed by magic are shown in the damage display by a 'yes' in the 'Treat?' column. After a wound has has been magically healed, mundanely treated, or has begun to heal on its own (IE, the nightly heal cron has run), you will see '---' in the 'Treat?' column, indicating that it cannot be healed further.

A healing spell searches for the worst treatable wound, then applies as many healing points as possible to that wound. This means that a powerful healing spell may 'waste' healing points, or that a less powerful healing spell may only barely begin to heal a wound, depending on the circumstances. 

Healing a wound always greatly reduces the wound modifier in combat, and thus improves the roll of the character healed.

Healing spells:

1. Roll for success - is the spell successfully cast? How much [[magic energy]] does it subtract?
2. Apply the specified number of healing points to the target's worst wound.
3. Mark the wound as treated.
4. Stop the [[death]] counter, if you're using death.

Read more about [[Spell Success Mechanics]]. 