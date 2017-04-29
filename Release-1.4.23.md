### Release 1.4.23v4 (2017-04-30)

**FIXES**

* Fixed handling of standard set rotation.

**CARD FIXES**

* Approach Of The Second Sun - Fixed that it did not always correctly determined if a player has won.
* Bontu the Glorified - Fixed that it was possible to sacrifice non creature permanents.
* DreadshipReef - Fixed that the 3rd ability did not create mana.
* Nest of Scarabs - Fixed that it does not produce tokens when -1/-1 counters are placed on creatures.
* Squandered Resources - Fixed that the ability was no mana ability (fixes #3259).

### Release 1.4.23v3 (2017-04-25)

**FIXES**

* Aftermath - Fixed a bug that caused problems with zone check.
* Fixed some possible null pointer exceptions.

**CARD FIXES**

* Sundial of the Infinite - Fixed a bug that stalled the game if the end the turn was activated.
* The Mimeoplasm - * Fixed that it allows choosing same creature twice.
* Vizier of Remedies - Fixed a possible null pointer exception.
* Wirefly Hive - fixed tokens to have flying

### Release 1.4.23v2 (2017-04-23)

**FIXES**

* Battle Screech, Cabal Therapy, Dread Return (et al) - Fixed various cards with "Flashback: Tap..." or "Flashback: Sacrifice..."
* Fixed the handling of comparing characteristics concerning split cards (related to the recent rule changes).

**CARD FIXES**

* Abeyance - Fixed possible null pointer exception.
* Angel of Sanctions - Fixed that embalm token does not return exiled permanent on death.
* Approach Of The Second Sun - Fixed incorrect inform players message.
* Cruel Reality - Fixed that it gives player option when it shouldn't.
* Decimator Beetle - Fixed a problem.
* Hapatra, Vizier of Poisons - Fixed that 2nd ability should only trigger on you placing the counters.
* Mimic Vat - Fixed possible null pointer exception.
* Scarab Feast - Fixed that card type was Sorcery instead of Instant.
* Time to Reflect - Fixed possible null pointer exception.
* Wandering Fumarole - Fixed wrong color of the animated land.
* Liliana, Death Majesty - Fixed -3 ability for adding Zombie type
* Permeating Mass - Fixed when blocks creature with */* such as Dungrove Elder, the copy has the correct P/T

### Release 1.4.23v1 (2017-04-18)

**NEW FEATURES**

* New Save/load option for tournament and match tables.

**FIXES**

* Fixed a bug that prevented the display of supertypes.
* Fixed a bug that prevented the 'Right Mouse Click' menu itmes 'Always Yes'/No' to show.

**CARD FIXES**

* Bontu The Glorified - fixed mana cost
* Bounty of the Luxa - Fixed handling of triggered ability if Bounty of the Luxa left the battlefield before resolving.
* Grim Strider - Fixed so no longer has flying.
* Harsh Mentor - Fixed wrong casting costs.
* Magus of the Moon - fixed affecting basic lands
* Nissa, Steward of Elements - fixed activated costs
* Plague Belcher - fixed triggered ability
* Rhonas's Monument - Fixed wrong target definition.
* Oracle's Vault - Fixed play for free ability
* Soulstinger - Fixed a bug that a -1/-1 counter was put on target even if Soulstinger had no counters on it.
* Trespasser's Curse - fixed triggers
* Vizier of Deferment - Fixed null pointer exception.

### Release 1.4.23v0 (2017-04-17)

**NEW FEATURES**

* Added Amonkhet (Entire Set)
* Added Legacy Cube April 2017.

**FIXES**

* Correct type line rendering for split cards with different types on each half.
* Fix - art rendering for Aftermath, Split, and Fuse cards on the stack
* Fix - crew effect of vehicles
* Fix - end turn logic and removing of stack objects.
* Fix - flashback ability and variable non mana costs.
* Fix - not giving counter option to non-opponent players that are not the spell's controller
* Fix - replacement effects that add counters were applied more than once to the same EntersTheBattlefield event.
* Fix - wrong client preferences tab reference.
* Fixed - scope issue when logging in
* Fixed Mistform creature types 
* LoseAbilityAllEffect() now works with rule 611.2c.
* Offering - Fixed that offering could not be activated as instant, cancel during offering mana payment now restores also the sacrificed permanent.
* Fixed a problem that hybrid mana symbols were not shown.
* Fix Flagbearer to not require triggered abilities to target a flagbearer
* Fixed AI handling of cost reduction of reductions defined with "up to" causing game locks.
* Fixed a bug that mana pool was carried over to next game (e.g. using Savage Ventmaw).


**CARD FIXES**

* Fix All Hallow's Eve
* Fix Arachnuns Web 
* Fix Bonds of Mortality 
* Fix Bound // Determined + Child of Alara 
* Fix C16 WUBR deck
* Fix Celestial Dawn 
* Fix Chandra, Pyromaster only casting cards, not playing. 
* Fix Declaration In Stone.
* Fix Elsewhere Flask and Terraformer.  Rule 611.2c.
* Fix Endrek Sahr
* Fix Eye of the Storm.  It should resolve even if the triggered spell is not on the stack.
* Fix Firecat blitz
* Fix Flagbearer 
* Fix Game of Chaos 
* Fix Genju cards (rule 611.2c)
* Fix Goblin Grenade
* Fix Greel, Mind Raker.
* Fix Hangerback Walker 
* Fix Hellcarver Demon.
* Fix Indomitable Creativity.
* Fix Isperia the Inscrutable
* Fix Karn Liberated.
* Fix Kira, Great Glass-Spinner
* Fix Maralen of the Mornsong.
* Fix Misthollow Griffin
* Fix Nykthos, Shrine to Nyx
* Fix Offering 
* Fix Pathbreaker Ibex
* Fix Phyrexian Broodlings
* Fix Rivals' Duel
* Fix Skyfire Kirin
* Fix Spellskite - Target could not always be changed to Spellskite if other modes already targeted Spellskite.
* Fix Stitcher's Graft 
* Fix Thran Turbine
* Fix Undead Alchemist
* Fix Vision Charm second ability
* Fix Zur's Weirdling.

**Added cards (20 + 269 Amonkhet cards)** 

* All Amonkhet cards 

* All Hallow's Eve
* Azorius AEthermage
* Bronze Bombshell
* Charisma
* Chronomantic Escape
* Citadel of Pain
* Dismantle
* Divining Witch
* Festering March
* Ice Cave
* Keldon Firebombers
* Lavamancer's Skill
* Lightning Coils
* Machinate
* Myr Incubator
* Noetic Scales
* Ogre Leadfoot
* Quicksilver Fountain
* Reality Strobe
* Soul Burn