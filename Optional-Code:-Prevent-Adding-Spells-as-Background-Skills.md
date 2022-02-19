If a player accidentally does `learn <spell>` instead of `spell/learn <spell>`, they will add the spell to their Background skills. This code adds an error check which will prevent this and prompt players to use the correct command. 


***
 In **plugins\fs3skills\commands\learn_ability_cmd.rb** directly before `def check_chargen_locked`, add

    def check_if_spell
      return t('magic.do_spell_learn') if Magic.is_spell?(self.name)
    end