Healing and spells which return [[magic energy]] work outside of combat. Healing spells work on the same process as FS3's [treat](https://aresmush.com/fs3/fs3-3/combat-mechanics.html#treat) command. 

A wound can be healed or treated once, and only within a short period of time after obtaining the wound. Once a wound has begun to heal, either via a spell, treatment, or the healing cron, it cannot be healed or treated further. 

Wounds which may be healed by magic are shown in the damage display by a 'yes' in the 'Treat?' column. After a wound has has been magically healed, mundanely treated, or has begun to heal on its own (IE, the nightly heal cron has run), you will see '---' in the 'Treat?' column, indicating that it cannot be healed further.

A healing spell searches for the worst treatable wound, then applies as many healing points as possible to that wound. This means that a powerful healing spell may 'waste' healing points, or that a less powerful healing spell may only barely begin to heal a wound, depending on the circumstances. 

Healing a wound always greatly reduces the wound modifier in combat, and thus improves the roll of the character healed.


See [FS3 Healing](https://www.aresmush.com/fs3/fs3-3/combat.html#healing) for more information on how wounds and healing work in FS3.