### Release 1.4.19v0 (2016-11-27)

**NEW FEATURES**

* Added Australian 7pt Highlander format.
* Added the monarch concept from Conspiracy2.
* Added 'EDH power level' rating to Commander tables.

**FIXES**

* Fixed CommanderPredicate (fixed e.g. problem with Bastion Protector).
* Fixed a problem that tokens that came into play with modified attributes (P/T e.g. from Master of Etherium) were seen for triggered abilities (e.g. Sword of the Meek ) with unmodified attributes.
* Fixed that the order of opening hand actions could not be chosen by the player.
* Fixed that died creature were wrongly returned to battlefield also if it was moved to exile by replacement effect before.
* Myriad - Fixed a bug that the token was also created to attack the definding player.
* Fixed that the color of cards cast face dwon and later turned face up was not set.
* Changed/fixed handling of controlling other player's turn to prevent unwanted turn/phase skipping (hope so).
* Fixed edge case issue where removal of non-existent counters could trigger abilities.

**CARD FIXES**

* Collective Restraint - Fixed that it also wrongly prevented players from attacking planeswalkers without paying the cost.
* Crumbling Vestige - Reverted the triggered ability back to a non mana ability.
* Demonspine Whip - Fixed tool tip rule text.
* Divergent Transformations - Fixed that the targets were not exiled.
* Excavation - Fixed that always the controller drew the card instead of correctly the player that activated the ability.
* Ghirapur Guide - Fixed that the effect of the activated ability lasted while Ghirapur Guide was on the battlefield instead only until end of turn.
* Gravespawn Sovereign - Fixed tool tip rule text.
* Grip of Chaos - Fixed that the possible random new targets were not calculated correctly.
* Karona, False God - Reworked gain control handling.
* March of the Machines - Fixed application of dependent abilities related to adding the Artifact type after March of the Machines was in play.
* Merieke Ri Berit - Fixed a bug that controlled creatures after lost of control of Merieke were not destroyed.
* Nature's Way - Fixed that trample was not applied to target creature.
* Obscuring Aether - Fixed a problem that face down creatures had P/T = 0/0.
* Rainbow Vale - Fixed that the control did not switch to an opponent.
* Refelecting Pool - Fixed that mana that Exotic Orchard could produce was not taken into account.
* Rite of the Raging Storm - Fixed bug that tokens were not doubled if the token was created by an effect controlled from other players.
* Selvala, Explorer Returned - Fixed that the life gaining effect did not work.
* Siege-Gang Commander - Fixed that it was possible to sacrifice Boggart Shenanigans because it is a goblin, even though it is not a creature.
* Tangle Wire - Fixed that it was not working if destroyed in response to the trigger.
* Warp World - Fixed a bug caused by removing cards from library.

**Added cards (48)** 
* 10E: [Luminesce](https://mtg.wtf/card/10e/28)
* 2ED: [Creature Bond](https://mtg.wtf/card/un/56); [Gaea's Liege](https://mtg.wtf/card/un/105); [Jade Statue](https://mtg.wtf/card/un/254); [Rock Hydra](https://mtg.wtf/card/un/172); [Veteran Bodyguard](https://mtg.wtf/card/un/226)
* 3ED: [Creature Bond](https://mtg.wtf/card/rv/55); [Gaea's Liege](https://mtg.wtf/card/rv/105); [Rock Hydra](https://mtg.wtf/card/rv/172); [Veteran Bodyguard](https://mtg.wtf/card/rv/226)
* 4ED: [Creature Bond](https://mtg.wtf/card/4e/4e/en/66); [Gaea's Liege](https://mtg.wtf/card/4e/4e/en/131)
* 9ED: [Jade Statue](https://mtg.wtf/card/9e/300)
* APC: [Ceta Sanctuary](https://mtg.wtf/card/ap/20)
* CHR: [Emerald Dragonfly](https://mtg.wtf/card/ch/35)
* CNS: [Council Guardian](https://mtg.wtf/card/cns/15)
* CSP: [Luminesce](https://mtg.wtf/card/cs/14)
* DST: [Chimeric Egg](https://mtg.wtf/card/ds/106)
* GPT: [Benediction of Moons](https://mtg.wtf/card/gp/3); [Sanguine Praetor](https://mtg.wtf/card/gp/60)
* JUD: [Web of Inertia](https://mtg.wtf/card/ju/53)
* LEA: [Creature Bond](https://mtg.wtf/card/al/56); [Gaea's Liege](https://mtg.wtf/card/al/105); [Jade Statue](https://mtg.wtf/card/al/253); [Rock Hydra](https://mtg.wtf/card/al/172); [Veteran Bodyguard](https://mtg.wtf/card/al/225)
* LEB: [Creature Bond](https://mtg.wtf/card/be/56); [Gaea's Liege](https://mtg.wtf/card/be/105); [Jade Statue](https://mtg.wtf/card/be/255); [Rock Hydra](https://mtg.wtf/card/be/173); [Veteran Bodyguard](https://mtg.wtf/card/be/227)
* LEG: [Emerald Dragonfly](https://mtg.wtf/card/lg/98); [Great Defender](https://mtg.wtf/card/lg/185)
* LRW: [Cairn Wanderer](https://mtg.wtf/card/lw/105); [Purity](https://mtg.wtf/card/lw/37)
* ME4: [Rock Hydra](https://mtg.wtf/card/me4/133); [Veteran Bodyguard](https://mtg.wtf/card/me4/32)
* MIR: [Mangara's Tome](https://mtg.wtf/card?q=%21Mangara's+Tome)
* MRD: [Hum of the Radix](https://mtg.wtf/card/mi/122)
* PLC: [Jodah's Avenger](https://mtg.wtf/card/pc/42); [Riftmarked Knight](https://mtg.wtf/card/pc/14); [Spellshift](https://mtg.wtf/card/pc/47); [Venarian Glimmer](https://mtg.wtf/card/pc/52)
* PLS: [Planar Overlay](https://mtg.wtf/card/ps/28)
* SCG: [Dawn Elemental](https://mtg.wtf/card/sc/7); [Metamorphose](https://mtg.wtf/card/sc/40)
* STH: [Mortuary](https://mtg.wtf/card?q=%21Mortuary)
* USG: [Lifeline](https://mtg.wtf/card/us/299)
* VIS: [Eye of Singularity](https://mtg.wtf/card/vi/104)
* WTH: [Aboroth](https://mtg.wtf/card/wl/59); [Avizoa](https://mtg.wtf/card/wl/35); [Infernal Tribute](https://mtg.wtf/card/wl/15)