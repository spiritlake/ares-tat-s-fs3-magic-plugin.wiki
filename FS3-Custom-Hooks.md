 See [FS3Combat custom hooks](https://aresmush.com/tutorials/code/fs3-roadmap.html#custom-hooks) for more information on custom actions and new turn triggers in FS3. These changes need to be inserted into **plugins\fs3combat\custom_hooks.rb**
 
##  Combat Actions

To add `combat/potion` and `combat/spell`, you'll need to set your custom actions:

>def self.custom_actions<br>
>   &nbsp;&nbsp;&nbsp;&nbsp; {<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;'spell' => SpellAction,<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;'potion' => PotionAction<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;}<br>
>end

## New Turn Triggers
You'll also need to add a custom newturn hook:

>    def self.custom_new_turn_reset(combatant)<br>
>      &nbsp;&nbsp;&nbsp;&nbsp;Magic.spell_newturn(combatant) <br>
>    end
