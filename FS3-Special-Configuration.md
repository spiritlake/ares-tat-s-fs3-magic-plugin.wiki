There are some special considerations for configuring FS3 for use with magic, as well as some [optional changes](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes) you may wish to make in the FS3 code. 

## Weapons

Because many, many spells tend to work off of FS3 weapons, I suggest creating a config file to house spell-based weapons that is separate from your mundane weapons. There is a sample file (fs3spell_weapons.yml) included. Save for the exceptions listed below, these weapons are EXAMPLES ONLY and should not be used in your live game.

**EXCEPTIONS**:

* The 'Spell' weapon must stay in order for weapon specials code to work properly. 
* You may reskin the 'Stun' weapons for your own schools. 

### Special Weapon Configuration

| Key                  | Value Type  | Description                                                                                                                                  |
|----------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **`is_magic:`**      | true/false  | Is the weapon magic? This prevents it from showing up in the 'weapons' list on game and on the portal, if you have added that [optional code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes) . |
| **`magic_damage_type:`** | text string | What type of damage does the weapon or weapon_special inflict? Affects [[shields]].   |
| **`special_group:`** | text string | The specials group the weapon belongs to.  Only use if you have added the [optional specials group code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes)                                                                                                   |

### A note on explosive weapons
Be careful about weapons which include shrapnel. A weapon with shrapnel generates a randomly amount of shrapnel when used (which could be 0). Shrapnel automatically hits. Becauseof this, even if its target has a shield against its damage_type, it will not be stopped by [[shields]], although its damage is reduced.

### Weapon Specials
In vanilla FS3, each weapon contains a list of specials that apply to it. The Magic system, however, tends to involve MANY weapons and MANY weapon specials. Because of this, there is [optional specials group code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes) which will allow you to give each weapon a GROUP they belong to, and then allow weapon specials for every weapon in that group. 

For example, you may wish to add 'Unarmed' to a group like 'Body', and say that magical effects like a fire weapon cannot be applied to body parts. You may wish to separate ranged and melee weapons for some effects. 

Examples of these groups are in fs3spell-weapons.yml - you are welcome to use them on your own game.                  

## Armor

I suggest creating a config file to house spell-based armor as well. There is a sample file (fs3spell_armor.yml) included. These armors are EXAMPLES ONLY and should not be used in your live game.

If you create unique [hit locations](https://aresmush.com/tutorials/config/fs3combat_hitloc.html) for non-humanoid creatures who should be able to use the armor, be sure to add any additional hitlocs to the protection list.


### Special Armor Configuration

| Key                  | Value Type  | Description                                                                                                                                  |
|----------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **`is_magic:`**      | true/false  | Is the weapon magic? This prevents it from showing up in the 'armor' list on game and on the portal, if you have added that [optional code](https://github.com/spiritlake/ares-sl-magic-for-fs3-plugin/wiki/Optional-FS3-Code-Changes) . |
                                                                                               |