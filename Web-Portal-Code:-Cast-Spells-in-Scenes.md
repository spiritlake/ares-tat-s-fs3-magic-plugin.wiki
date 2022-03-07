This code will allow players to cast spells in web portal scenes outside of combat. 

## Routes

### In app\routes\play.js

replace

          return RSVP.hash({
             scenes: api.requestMany('myScenes'),
             abilities:  api.request('charAbilities', { id: this.get('session.data.authenticated.id') }),
             locations: api.request('sceneLocations', { id: params['id'] }),
             chat: api.requestOne('chat'),
             characters: api.requestMany('characters', { select: 'all' })
           })

with

         return RSVP.hash({
             scenes: api.requestMany('myScenes'),
             abilities:  api.request('charAbilities', { id: this.get('session.data.authenticated.id') }),
             locations: api.request('sceneLocations', { id: params['id'] }),
             chat: api.requestOne('chat'),
             characters: api.requestMany('characters', { select: 'all' }),
             spells:  api.request('charSpellList', { id: this.get('session.data.authenticated.id') })
           })


### In app\routes\scene-live.js

replace

        return RSVP.hash({
             scene: api.requestOne('liveScene', { id: params['id'] }),
             abilities:  api.request('charAbilities', { id: this.get('session.data.authenticated.id') }),
             locations: api.request('sceneLocations', { id: params['id'] })
           })

with 

        return RSVP.hash({
             scene: api.requestOne('liveScene', { id: params['id'] }),
             abilities:  api.request('charAbilities', { id: this.get('session.data.authenticated.id') }),
             spells:  api.request('charSpellList', { id: this.get('session.data.authenticated.id') }),
             locations: api.request('sceneLocations', { id: params['id'] })
           })

## Templates

### In app\templates\components\live-scene-control.hbs

replace 

         <LiveSceneCustomScenepose @scenePose={{this.scene.draftPose}} @scene={{this.scene}} />

with 

         <LiveSceneCustomPlay @scene={{this.scene}} @abilities={{this.abilities}} @spells={{this.spells}}/>

### In app\templates\play.hbs

replace 
    
           <LiveSceneControl @scene={{this.currentScene}} @locations={{this.model.locations}} @abilities={{this.model.abilities}} @places={{this.currentScene.places}} @scrollPaused={{this.scrollPaused}} @playerName={{this.currentUser.name}} @refresh={{action "refresh"}} @scrollDown={{action "scrollDown"}} @setScroll={{action "setScroll"}} />

with 

            <LiveSceneControl @scene={{this.currentScene}} @locations={{this.model.locations}} @abilities={{this.model.abilities}} @spells={{this.model.spells}} @places={{this.currentScene.places}} @scrollPaused={{this.scrollPaused}} @playerName={{this.currentUser.name}} @refresh={{action "refresh"}} @scrollDown={{action "scrollDown"}} @setScroll={{action "setScroll"}} />

### In app\templates\scene-live.hbs

replace

    <LiveSceneControl @scene={{this.model.scene}} @locations={{this.model.locations}} @abilities={{this.model.abilities}} @places={{this.model.scene.places}} @playerName={{this.currentUser.name}} @scrollPaused={{this.scrollPaused}} @refresh={{action "refresh"}} @scrollDown={{action "scrollScene"}} @setScroll={{action "setScroll"}} />

with

      <LiveSceneControl @scene={{this.model.scene}} @locations={{this.model.locations}} @abilities={{this.model.abilities}} @spells={{this.model.spells}}  @places={{this.model.scene.places}} @playerName={{this.currentUser.name}} @scro

### In app\templates\components\live-scene-custom-play.hbs

add

     <LiveSceneSpell @scene={{scene}}  @spells={{spells}}/>

