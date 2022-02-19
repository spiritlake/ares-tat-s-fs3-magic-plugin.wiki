Allows weapons to be belong to a group such as 'Melee', 'Ranged', or 'Body'. This allows you to apply weapon specials to all weapons in a group instead of applying them to individual weapons, which can become tedious and long when you have a lot of spells. 

See [[FS3 Special Configuration]] for information on how to configure this.


***


In **plugins\fs3combat\commands\gear\combat_weapon_cmd.rb** replace

>      def check_special_allowed
>        return nil if !self.specials
>        allowed_specials = FS3Combat.weapon_stat(self.weapon, "allowed_specials") || []
>        self.specials.each do |s|
>          return t('fs3combat.invalid_weapon_special', :special => s) if !allowed_specials.include?(s)
>        end
>        return nil
>      end

with

>      def check_special_allowed
>        return nil if !self.specials
>        special_group = FS3Combat.weapon_stat(weapon, "special_group") || ""
>        allowed_specials = Global.read_config("fs3combat", "weapon special groups", special_group) || [] 
>        self.specials.each do |s|
>          return t('fs3combat.invalid_weapon_special', :special => s) if !allowed_specials.include?(s.downcase)
>        end
>        return nil
>      end