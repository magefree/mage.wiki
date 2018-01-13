# Features and fixes not released yet

## NEW FEATURES

### User interface (UI)

### Images

### Deck editor

### Gameplay

### Cards

## FIXES ----------------------------

### Images

* Fixed wrong images download for two side cards (clean cards*.db and images needed).

### Deck editor

### Viewer

### AI

### Other

### SET FIXES

### ABILITY FIXES

### CARD FIXES

(fixed with 11b)
* Kumena, Tyrant of Orazca - fixed than it place counter to all cards instead only merfolk.
* Oathsworn Vampire - Fixed a possible exception bug.
* Reckless Rage - Fixed damge dealing to the creatures.
* Warkite Marauder - Fixed wrong defender target handling (fixes #4354). 

(fixed with 11c)
* Angrath, the Flame-Chained - Fixed that it's -3 ability did sac with conv. mana cost of >= 3 instead of <= 3.
* Dead Man's - Fixed that cards were exiled from controllers lib instead of enchanted objects owner library (fixes #4374).
* Pirate's Pillage - Fixed wrong random discard (see #4365) 
* Raging Regisaur - Fixed wrong stats and text (see #4358) 
* Release to the Wind - Fixed wrong card name Return to the Wind
* Temple Altisaur - Fixed that the prevention effect was applied to all creatures, not just Dinosaurs (fixes #4364).
* Tilonalli's Crown - Fixed typo in the card name
* Voracious Vampire - Fixed missing ability text.
* Fixed ClassCastException for Baron Von Count.
* Made Changeling take effect in all zones.

(fixed with 11d)
* Champion of Dusk -Fixed that it did Not Count Itself as a Vampire on ETB Effect.
* Fixed Rimefeather Owl.
* Fixed Remembrance.
* Fix RIX Land Rarity
* Pride of Conquerors -Fix.
* Prohibit fix 
* Fixed undoing individual blocker declarations for multi-blockers
* Fixed some possible null pointer exceptions (found in server log). Market Festival, Kindred Summons, Profane Processions, New Blood, Kindred Charge , Bishop of Binding, Metzal Tower of Triumph, Chrome Mox

(fixed after 11d)
* Fixed cards with annihilator ability that can't sacrifice other cards ([#4389](https://github.com/magefree/mage/issues/4389));
* Fixed cards with creature permanent selection than can't select other cards ([#4402](https://github.com/magefree/mage/issues/4402));

* Daretti, Ingenious Iconoclast - Fixed wrong third text (fixes #4405).
* See Red - Fixed that it was wrongly sacrificed ([#4395](https://github.com/magefree/mage/issues/4395))
* Slaughter the Strong - Fixed that all creatures were sacrificed.
* World at War - Fixed that its extra Main Phase was not executed (fixes #4382).

## ADDED CARDS

TODO: Added the list of added cards
