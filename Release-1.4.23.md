### Release 1.4.23v6 (2017-05-21)

**FIXES**

* EDH Power level fix

**CARD FIXES**

* Bruna, Light of Alabaster - Fixed that the check what aura could be selected was not correct (e.g. Daybreak Coronet condition).
* Compelling Deterrence - Fixed that static effects of the card that goes to hand did not end before the discard happens
* Crescendo of War - fixed so only controlled creatures got the power boost
* Curse of Vengeance - Fixed that the effects of the curse were not correctly applied after the target player dies.
* Hapatra, Vizier of Poisons - Fixed that it was not triggering off of Infect.
* Nest of Scarabs - fixed when -1/-1 counters are placed on opponent's creatures, triggers. (Currently only works on -1/-1 counters on own creatures)
* Primeval Titan - fixed triggered ability as "may" ability
* Spirit Mirror - Fixed that last abilit could wrongly only target Refelection tokens.
* Urborg Justice - Fixed that tokens going to graveyard were not counted.

**Added cards (1)**

* Infernal Darkness

### Release 1.4.23v5 (2017-05-18)

**NEW FEATURES**

* Addded the possibility to show emblem and token images in the Viewer
* Added a new cube to the public servers: Sam Black's No Search Cube

**FIXES**

* Fixed cascading into a splitcard CMC evaluation.
* Improved shuffling
* Added sorting by EDH Power Level to Deck Editor
* EDH Power Level list updates
* Added a simple check for infinite loops so that if players confirm the game ends in a draw.
* Fixed various "exile instead if it would die" cards.

**CARD FIXES**

* Brain in a Jar - Fixed that first ability fizzled when it was sacrificed before the ability resolved.
* Colfenor's Urn - Fixed to make it creature put into own graveyard.
* Gate to the Afterlife - fixed triggered on nontoken creatures entering rather than leaving the battlefield
* Higure, the Still Wind - Fixed that the searched card was not revealed.
* Kaseto, Orochi Archmage - fixed so changelings also get the +2/+2 buff
* Lotus Vale - Fixed a bug that it did not working properly.
* Martyr's Bond - Fixed so sacrifice effect does not target (hexproof / shroud / protection)
* Nest of Scarabs - Fixed that it does not produce tokens when -1/-1 counters are placed on creatures.
* Pithing Needle - Fixed a bug that it did not respect the players range.
* Quicksilver Fountain - fixed let you target any land, instead of what you controlled
* Roil Elemental - Fixed triggered ability that did not work correctly for copied Roi Elementals.
* Rooftop Storm - Fixed wrong alternate cost handling.
* Shadow of the Grave - Fixed watcher for all cards cycled or discarded on the turn played.
* Shelldock Isle - fixed hideaway activation to check for any library meeting criteria
* Simic Guildmage - Fixed that the aura moving ability was not working.
* Steel Hellkite - fixed the watcher for damage received was falsely looking at lifeloss events.
* Steam Augury - removed wrong target object.
* The Gitrog Monster - Fixed that triggered ability was not handled correctly after a control change.
* Triumph of the Hordes - fixed also gave non creatures infect and trample
* Vizier of the Menagerie - Fixed that it was possible to casts all creatures at instant speed.
* Witchbane Orb - fixed destroying curse attached to player on enter battlefield

**Added cards (28)**

* Bloodletter Quill
* Burnt Offering
* Chant Of Vitu Ghazi
* Circu, Dimir Lobotomist
* Copper Leaf Angel
* Entangler
* Excruciator
* Flash Conscription
* Gangrenous Zombies
* Gatherer Of Graces
* Gaze Of The Gorgon
* Ghosts Of The Innocent
* Grifters Blade
* Heat Stroke
* Indentured Oaf
* Instill Furor
* Kyren Negotiations
* Lethal Vapors
* Mark Of Eviction
* Misfortunes Gain
* Natural Balance
* Nullstone Gargoyle
* Path Of Peace
* Quickchange
* Reroute
* Twisted Justice
* Woodwraith Corrupter
* Zephyr Spirit

### Release 1.4.23v4 (2017-04-30)

**FIXES**

* Fixed handling of standard set rotation.

**CARD FIXES**

* Approach Of The Second Sun - Fixed that it did not always correctly determined if a player has won.
* Bontu the Glorified - Fixed that it was possible to sacrifice non creature permanents.
* DreadshipReef - Fixed that the 3rd ability did not create mana.
* Nest of Scarabs - Fixed that it does not produce tokens when -1/-1 counters are placed on creatures.
* Squandered Resources - Fixed that the ability was no mana ability.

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