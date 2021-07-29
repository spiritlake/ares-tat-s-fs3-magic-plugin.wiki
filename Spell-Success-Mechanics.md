
Spells base their success on a roll of Magic+School+mods. In combat, spells which take a combat action such as 'attack' or 'stun', roll the same as their FS3 counterparts with the addition of some modifiers.

## Spell Level Mods

Higher level spells are rolled with a negative difficulty modifier equal to its level.

| Level | Modifier|
|-------|------------------|
| **1**     | 0               |
| **2**     | -2                |
| **3**     | -3                |
| **4**     | -4                |
| **5**     | -5                |
| **6**     | -6                |
| **7**     | -7                |
| **8**    | -8                |

If you have more than 8 levels of spells, this will continue to scale accordingly.





## Success Rates

Many things can affect your success rates in spellcasting and attack in general:

* Luck adds 3 dice to your spell casting (`combat/luck spell`)
* Stances affecting your 'attack' roll add or remove dice to your spell casting (`combat/stances`)
* Spells can add positive or negative modifiers to your casting.
* Damage removes dice from your spell casting (`damage`)
* Being distracted or having high stress (a result of lots of enemies targeting you) removes dice from your spell casting - you can see these in the combat log.
<br>

| Total Dice  <br>(School + Magic) | Level 1  | Level 2  | Level 3  | Level 4  | Level 5 | Level 6 | Level 7 | Level 8 |
|------------------------------|----------|----------|----------|----------|---------|---------|---------|---------|
| Level Modifier               | 0        | -2       | -3       | -4       | -5      | -6      | -7      | -8      |
| 3                            | 38%      | 38%      | 38%      | 38%      | 38%     | 38%     | 38%     | 38%     |
| 4                            |<span class="ansi-green-fg">85%</span>      | 61%      | 38%      | 38%      | 38%     | 38%     | 38%     | 38%     |
| 5                            | 91%      | <span class="ansi-green-fg">77%</span>      | 61%      | 38%      | 38%     | 38%     | 38%     | 38%     |
| 6                            | 94%      | 85%      | <span class="ansi-green-fg">77%</span>      | 61%      | 38%     | 38%     | 38%     | 38%     |
| 7                            | 96%      | 91%      | 85%      | <span class="ansi-green-fg">77%</span>      | 61%     | 38%     | 38%     | 38%     |
| 8                            | 98%      | 94%      | 91%      | 85%      | <span class="ansi-green-fg">77%</span>     | 61%     | 38%     | 38%     |
| 9                            | 99%      | 96%      | 94%      | 91%      | 85%     | <span class="ansi-green-fg">77%</span>     | 61%     | 38%     |
| 10                           | 99%      | 98%      | 96%      | 94%      | 91%     | 85%     | <span class="ansi-green-fg">77%</span>     | 61%     |
| 11                           | 100%     | 99%      | 98%      | 96%      | 94%     | 91%     | 85%     | <span class="ansi-green-fg">77%</span>     |
| 12                           | 100%     | 99%      | 99%      | 98%      | 96%     | 94%     | 91%     | 85%     |
| Luck can add 3 dice          |          |          |          |          |         |         |         |         |
| 13                           | 100%     | 100%     | 99%      | 99%      | 98%     | 96%     | 94%     | 91%     |
| 14                           | 100%     | 100%     | 100%     | 99%      | 99%     | 98%     | 96%     | 94%     |
| 15                           | 100%     | 100%     | 100%     | 100%     | 99%     | 99%     | 98%     | 96%     |

## Success in Combat

It's important to remember that in combat, it's not simply the success of a cast which matters, but also whether you hit your target. Combat rolls work the same way that [FS3 Combat](https://www.aresmush.com/fs3/fs3-3/combat-mechanics.html) does, with the exception of some added modifier options. It uses the FS3 [attack resolution](https://www.aresmush.com/fs3/fs3-3/combat.html#attack-resolution) to determine a hit, dodge, level of damage, etc. 

### Combat Modifiers

GMs can set modifiers to spell, attack, and defense. These are tracked separately from spell-set modifiers, which can be set to spell, attack, defense, and initiative. [[Magic items]] can also set modifiers, which are tracked separately. This means that GM-set mods, spell-set mods, and item-set mods all stack.

Spell-set modifiers last a set number of [[rounds]], while GM-set modifiers last until they are removed. Item-set mods expire when the item is unequipped. You can see all mods active on a character in combat with `combat/seemods <name>`.

Modifiers to 'spell' and 'attack' both contribute to the success of a spell in combat (regardless of whether it is actually an attack). 

The total modifier math for spell success in combat looks like this:

> SPELL ROLL for #{combatant.name} school=#{school} level_mod=#{level_mod} off-school_cast_mod=#{cast_mod} spell_mod=#{spell_mod} spell_luck=#{spell_luck_mod} gm_spell_mod=#{gm_spell_mod} item_spell_mod=#{item_spell_mod} attack=#{attack_mod} magic_attack=#{magic_attack_mod} item_attack_mod=#{item_attack_mod} attack_luck=#{attack_luck_mod} accuracy=#{accuracy_mod} damage=#{damage_mod} stance=#{stance_mod}   stress=#{stress_mod}  distract=#{distraction_mod} total_mod=#{total_mod}"