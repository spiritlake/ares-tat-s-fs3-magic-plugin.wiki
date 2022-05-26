You've got the SL Magic plugin installed! Now what? 

Follow these steps to get started.

# Attribute: Magical Ability

Create an [FS3 Attribute](https://aresmush.com/tutorials/config/fs3skills_skills.html#attributes) named 'Magic'. 

```
fs3skills:
  attributes:
  - name: Magic
    desc: Magic ability
```

# Groups: Schools of Magic

Your magic must be divided into Schools. Each spell will have a corresponding School.

Create two [groups](https://aresmush.com/tutorials/config/demographics.html#groups): 'Major School' and 'Minor School'. The values for these groups should be your schools. Include 'None' if you want characters to be able to leave one or both empty.

```
  groups:
    Major School:
      desc: Major School
      wiki: ''
      values:
        Air: Air
        Corpus: Corpus
        Earth: Earth
        Fire: Fire
        None: None
    Minor School: 
      desc: Minor School
      wiki: ''
      values:
        Air: Air
        Corpus: Corpus
        Earth: Earth
        Fire: Fire
        None: None
```

# Action Skills: Schools of Magic

Create an [FS3 Action Skill](https://aresmush.com/tutorials/config/fs3skills_skills.html#action-skills) for each School. Set their linked_attr to 'Magic'.

```
fs3skills:
  action_skills:
  - name: Air
    desc: Air
    linked_attr: Magic
  - name: Corpus
    desc: Corpus
    linked_attr: Magic
  - name: Earth
    desc: Earth
    linked_attr: Magic
  - name: Fire
    desc: Fire
    linked_attr: Magic     
```

# Configuration

* Set your options in the SL magic [[configuration|General Configuration]] file. 

# Create some spells

* 



