Shows a list of spells and the complete spell cards for spells a character knows on their profile page.

## AresMush

In **plugins\profile\web\character_request_handler.rb** directly before

         {
        id: char.id,

insert

         spells = Magic.spell_list_all_data(char.spells_learned)

**AND** replace  

         roles: roles

with

          roles: roles,
          spells: spells,
          major_spells: Magic.major_school_spells(char, spells),
          minor_spells: Magic.minor_school_spells(char, spells),
          other_spells: Magic.other_spells(char, spells),
          major_school: char.group("Major School"),
          minor_school: char.group("Minor School")

## Web Portal

In **app\templates\components\profile-custom.hbs** add:

     {{#if char.spells}}
        <div id="systemspells" class="tab-pane fade">
          <CharSpells @char={{char}} >
       </div>
     {{/if}}

     {{#if char.spells}}
       <div id="systemspellcards" class="tab-pane fade">
         <CharSpellCards @char={{char}} >
       </div>
     {{/if}}

AND in **app\templates\components\profile-custom-tabs.hbs** add: 

     {{#if char.spells}}
       <li><a data-toggle="tab" href="#systemspells">Spells</a></li>
     {{/if}}

     {{#if char.spells}}
       <li><a data-toggle="tab" href="#systemspellcards">Spells Cards\</a>\</li>
     {{/if}}


