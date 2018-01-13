# Release 1.4.27V0 (2018-01-13)

## NEW FEATURES

### User interface (UI)

* The player designations (e.g. City's Blessing)  are displayed in the player tooltip

### Deck editor

* Fixed wrong images download for two side cards (clean cards*.db and images needed).

### Other

* Fix RIX Land Rarity
* Fixed undoing individual blocker declarations for multi-blockers

### ABILITY FIXES

* Fixed cards with annihilator ability that can't sacrifice other cards ([#4389](https://github.com/magefree/mage/issues/4389));
* Fixed cards with creature permanent selection than can't select other cards ([#4402](https://github.com/magefree/mage/issues/4402));
* Made Changeling take effect in all zones.

### CARD FIXES

* Kumena, Tyrant of Orazca - fixed than it place counter to all cards instead only merfolk.
* Oathsworn Vampire - Fixed a possible exception bug.
* Reckless Rage - Fixed damge dealing to the creatures.
* Warkite Marauder - Fixed wrong defender target handling (fixes #4354). 
* Angrath, the Flame-Chained - Fixed that it's -3 ability did sac with conv. mana cost of >= 3 instead of <= 3.
* Dead Man's - Fixed that cards were exiled from controllers lib instead of enchanted objects owner library (fixes #4374).
* Pirate's Pillage - Fixed wrong random discard (see #4365) 
* Raging Regisaur - Fixed wrong stats and text (see #4358) 
* Release to the Wind - Fixed wrong card name Return to the Wind
* Temple Altisaur - Fixed that the prevention effect was applied to all creatures, not just Dinosaurs (fixes #4364).
* Tilonalli's Crown - Fixed typo in the card name
* Voracious Vampire - Fixed missing ability text.
* Fixed ClassCastException for Baron Von Count.
* Champion of Dusk -Fixed that it did Not Count Itself as a Vampire on ETB Effect.
* Fixed Rimefeather Owl.
* Fixed Remembrance.
* Pride of Conquerors -Fix.
* Prohibit fix 
* Fixed some possible null pointer exceptions (found in server log). Market Festival, Kindred Summons, Profane Processions, New Blood, Kindred Charge , Bishop of Binding, Metzal Tower of Triumph, Chrome Mox

(fixed after 11d)

* Daretti, Ingenious Iconoclast - Fixed wrong third text (fixes #4405).
* See Red - Fixed that it was wrongly sacrificed ([#4395](https://github.com/magefree/mage/issues/4395))
* Slaughter the Strong - Fixed that all creatures were sacrificed.
* World at War - Fixed that its extra Main Phase was not executed (fixes #4382).

## ADDED CARDS

* Camouflage in Unlimited Edition
* Chicken ALa King
* Chicken Egg in Unglued
* Curse Artifact in The Dark
* Erosion in The Dark
* Fasting in The Dark
* Fowl Play in Unglued
* Giant Shark in The Dark
* Goblin Tutor in Unglued
* Growth Spurt in Unglued
* Hungry Hungry Heifer in Unglued
* Incoming
* Inquisition in The Dark
* Jack In the Mox
* Jumbo Imp in Unglued
* Krazy Kow in Unglued
* Paper Tiger in Unglued
* Poultrygeist in Unglued
* Pure Reflection in Invasion
* Rock Lobster in Unglued
* Scissors Lizard in Unglued
* Sporogenesis in Urza's Saga
* Strategy Schmategy
* Sword of the Ages in Masters Edition III
* The Cheese Stands Alone in Unglued
* Timmy Power Gamer
* Urza's Science Fair Project in Unglued
