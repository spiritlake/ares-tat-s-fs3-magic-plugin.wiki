Shields offer protection against spells which do a certain damage type. I haven't yet found a good way to make these configurable, and so they're hard-coded in. If you want to make changes or add additional spells or damage types, you'll need to dig into the code to do so.

Shield spells set a shield on the target that is equal to the caster's roll - which means that a caster with more dice will usually cast stronger shields.

These spells can be cast both in and out of combat, and a shield will carry over into combat (though not vice versa). Both caster and target must be either in or out of combat, though - you can't have one in and one out.

Shields have a chance to stop certain spells entirely by checking the enemy caster's roll against the strength of the shield. They also block friendly casting.

If an opposing spell of the correct type makes it through the shield, Endure Fire and Endure Cold will reduce the damage by `-20 - (shield_strength*5)` (out of 100). So a shield of strength 3 will reduce the damage by -35, and a shield of strength 5 will reduce it by -45.

## Existing Shields

The spells that are currently configured in the code are: 
* Mind Shield & Enduring Mind Shield (Psionic damage) 
* Endure Fire & Group Endure Fire (Fire damage)
* Endure Cold & Group Endure Cold (Cold damage). 

Because of how intertwined they are with the code, these are the ONLY spells other games have permission to use unchanged.

## Adding New Shields

The majority of the code lives in `spell_shield_helper.rb`.

Casting of a shield spell lives in `spell_combat_cast_helper.rb`. 

You'll also want to add messages in the locale file. 

Additionally, if you want them to be able to have an effect out of combat, you'll need to make adjustments in `spell_noncombat_cast_helper.rb`

***MOVE MIND SHIELD CHECKS IN OTHER SPELL CASTS INTO SPELL SHIELD HELPER (both combat and non)



