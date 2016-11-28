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
Aboroth
Avizoa
Benediction Of Moons
Cairn Wanderer
Canal Courier
Ceta Sanctuary
Chimeric Egg
Council Guardian
Creature Bond
Crown Hunter Hireling
Custodi Lich
Dawn Elemental
Emerald Dragonfly
Entourage Of Trest
Eye Of Singularity
Gaeas Liege
Garrulous Sycophant
Great Defender
Hum Of The Radix
Infernal Tribute
Jade Statue
Jodahs Avenger
Keeper Of Keys
Knights Of The Black Rose
Lifeline
Luminesce
Mangaras Tome
Marchesas Decree
Metamorphose
Mortuary
Palace Jailer
Palace Sentinels
Planar Overlay
Protector Of The Crown
Purity
Queen Marchesa
Regal Behemoth
Riftmarked Knight
Rock Hydra
Sanguine Praetor
Skyline Despot
Spellshift
Thorn Of The Black Rose
Throne Of The High City
Throne Warden
Venarian Glimmer
Veteran Bodyguard
Web Of Inertia