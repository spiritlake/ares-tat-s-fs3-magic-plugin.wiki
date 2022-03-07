Restricts how high your Magic attribute can be at chargen to the value set in `magic.yml`.

***


In **plugins\chargen\custom_app_review.rb** add

      magic = FS3Skills.ability_rating(char, "Magic")
      max = Global.read_config("magic", "cg_magic_max")
      if magic > max
        msg = t('magic.over_max_magic', :max => max)
      else
        msg = t('chargen.ok')
      end
      return Chargen.format_review_status t('magic.checking_magic'), msg