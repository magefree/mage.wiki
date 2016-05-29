### Release 1.4.12v0 (2016-05-29)

**NEW FEATURES**

* Added match ratings for limited and construced games. You can define as you create the table if the match is rated or unrated.
* Added the Eternal Masters set.

**FIXES**

* Changed some card numbers used for Starter 2000 set to have unique numbers.
* Unearth - Fixed a problem with exiling the unearthed creature.
* Fixed a problem with the AI handling of TARGETED event (e.g. Silver Partisan not triggering).
* Fixed that freeform tables were not shown in the list of open games.
* Fixed generation of double faced cards of SOI boosters.
* Fixed that a delayed sacrifice source effect could create a null pointer exception.
* Fixed that Suspend was handled as activated ability for increase/decrease of mana activation costs.

**CARD FIXES**

* Angel of Jubilation - Fixed so now properly only restricts the sacrifice of creatures.
* Bound by Moonsilver - Fixed tooltip text.
* Coat of Arms - FIxed that the boost effect also worked with non creature types (e.g. Basic land types if some lands were animated).
* Dralnu's Pet - Fixed ETB kicker
* Ghost Council of Orzhova - Fixed etb ability so it causes life loss instead of damage.
* Jace, Telepath Unbound - Fixed so spells with no cost such as Ancestral Vision can not be cast by Jace's minus ability.
* Last Stand - Fixed loss of life and gain life to be 2x the amount instead of 1x.
* Leave No Trace - Fixed that all permanents could be targeted instead of only enchantments.
* Leeching Sliver - fixed trigger for defending player losing life whenever a sliver attacks.
* Morphling - Fixed the 4th ability to grant -1/+1
* Necrite - Removed wrong AssignNoCombatDamageSourceEffect.
* Orcish Bloodpainter - Fixed sacrifice ability to allow sacrificing other creatures.
* Runeflare Trap - Fixed alternative cost condition.
* Shaman of the Pack - Fixed that the lose life calculation did only count creatures.
* Spitemare - Fixed that no damage was dealt to creatures.
* Strength of Arms - Fixed so the token generated is a Human Soldier.
* Vanishing - Fixed wrong card number.

**Added cards (???)**
