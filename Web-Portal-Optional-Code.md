# Spell Lists

If you'd like spell lists and cards to show on the web profile page, in **plugins\profile\web\character_request_handler.rb** directly before

>         {
>         id: char.id,

insert

>         spells = Magic.spell_list_all_data(char.spells_learned)

**AND** replace  

>         roles: roles

with

>          roles: roles,
>          spells: spells,
>          major_spells: Magic.major_school_spells(char, spells),
>          minor_spells: Magic.minor_school_spells(char, spells),
>          other_spells: Magic.other_spells(char, spells),
>          major_school: char.group("Major School"),
>          minor_school: char.group("Minor School"),


**On the web portal**, in **app\templates\components\profile-custom.hbs** add:

>{{#if char.spells}}<br>
>\<div id="systemspells" class="tab-pane fade"><br>
>  \<CharSpells @char={{char}} /><br>
>\</div><br>
>{{/if}}

>{{#if char.spells}}<br>
>\<div id="systemspellcards" class="tab-pane fade"><br>
>  \<CharSpellCards @char={{char}} /><br>
>\</div><br>
>{{/if}}