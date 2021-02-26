While I tried to keep intrusions into core FS3 code to a minimum, some changes are required for the plug-in to work properly. These are changes you MUST make. There are also some [[optional FS3 code changes]] that you can choose to make or ignore.

## FS3 Custom Hooks

There are a few things to add in the [FS3Combat custom hooks](https://aresmush.com/tutorials/code/fs3-roadmap.html#adding-a-new-action) file (**plugins\fs3combat\custom_hooks.rb**): 

To add `combat/potion` and `combat/spell`, you'll need to set your custom actions:

>def self.custom_actions<br>
>   &nbsp;&nbsp;&nbsp;&nbsp; {<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;'spell' => SpellAction,<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;'potion' => PotionAction<br>
>    &nbsp;&nbsp;&nbsp;&nbsp;}<br>
>end

You'll also need to add a custom newturn hook:

>    def self.custom_new_turn_reset(combatant)<br>
>      &nbsp;&nbsp;&nbsp;&nbsp;Magic.spell_newturn(combatant) <br>
>    end