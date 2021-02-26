While I tried to keep intrusions into core FS3 code to a minimum, some changes are required for the plug-in to work properly. These are changes you MUST make. There are also some [[optional FS3 code changes]] that you can choose to make or ignore.

##Custom Actions

To add `combat/potion` and `combat/spell`, you'll need to set your custom actions in the [FS3Combat custom hooks](https://aresmush.com/tutorials/code/fs3-roadmap.html#adding-a-new-action) file: 

Custom actions should look like this: 

>def self.custom_actions
>     {
>       'spell' => SpellAction,
>        'potion' => PotionAction
>     }
>end
