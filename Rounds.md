Rounds refer to how many combat turns a spell is in effect. 

The round in which the spell is cast does not count, even though it MAY take affect, if the caster's [initiative roll](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#initiative) is good and their action comes before their target's action. 

For example, Jane casts STUN on Bob. The stun is configured to last 2 rounds. Bob casts ATTACK on Jane. If Jane's initiative roll is better than Bob's, Bob will be stunned and will not get to attempt his attack on Jane - and Jane's stun will, in effect, apply for 3 rounds (the initial casting round, plus 2 more rounds). 

Configuring a spell to last 2 rounds is, in practice, 2-3 rounds depending on [initiative rolls](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#initiative).

## Spell effects that take rounds

Not every spell effect is coded to last for a certain number of rounds. The spell effects that will count rounds and then auto-expire are: 

* Combat [[mods]] (attack_mod, defense_mod, init_mod, lethal_mod, spell_mod)
* [[Stances]]
* [[Shields]]
* [[Stuns]]

If you'd like to add other possibilities to this list, you'll need to 

* Add a counter for that spell type in `magic_combatant.rb`
* Make the cast helper set the counter on cast.
* Update `spell_combat_newturn_helper.rb` to count down and expire the spell effect. 
