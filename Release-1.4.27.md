# Release 1.4.27V4b (2018-02-15)

## FIXES

### Gameplay

* Fixed a bug that spells could be cast without paying their costs by canceling the spell cast process.

# Release 1.4.27V4 (2018-02-14)

## NEW FEATURES

### User interface (UI)

* Changed the connect/disconnect button to include the text directly in the menu button.

### Gameplay

* Banned & Restricted update - Feb 12, 2018 

## FIXES

### Images

* Some improvements to the download of token images.

### Other

* Fixed a bug that could lock the game if you should pick more cards from shown cards from your library than cards left in your library (e.g. Dig Through Time).
* Fixed a problem that instead putting cards to library bottom the cards cease to exist (e.g. Ancient Stirrings).
* Fixed a bug that turn rollback did not work correctly, if player was in a buy cost process that included possible rollback (fixes #4510).
* Subtypes of tokens were not set back correctly after a subtype changing effect did end (e.g. Arcane Adaptation).

### ABILITY FIXES

* Bestow - Fixed a problem that if the target of a bestow enchantment aura got illegal, the bestow permanent did not change back to be a creature.
* Fixed that soulbond arrow to paired card was not shown and improved soulbond text on permanent.

### CARD FIXES

* Armageddon Clock - Fixed that no doom counters were added (fixes #4480).
* Drain Life - Fixed tool tip text.
* Golden Guardian - Fixed that the death trigger did not work correctly.
* Grave Scrabbler - Fixed that it was also possible to return a card from graveyard even if not cast by madness.
* Induced Amnesia - Fixed a bug that the exiled cards were not returned back to hand.
* Lunge - Fixed that damage was dealt twice to targets.
* Mirror-Mad Phantasm - Fixed that you wrongly directly lost if there was no Mirror-Mad Phantasm at all in your library while revealing the cards from top of it.
* Mitotic Manipulation - Fixed a bug that no card could be put onto the battlefield.
* Mox Diamond - Fixed a bug that the card disappeard if no land was sacrificed.
* Protean Raider - Fixed that its enter the battlefield ability was wrongly implemented as a triggered ability.
* Sunbird's Invocation- Fixed (#4501).
* Tempt with Reflections - Fixed 

## ADDED CARDS

* Fruitcake Elemental in Happy Holidays
* Keeper of the Light in Exodus
* Season's Beatings in Happy Holidays
* Snow Mercy in Happy Holidays

# Release 1.4.27V3 (2018-02-06)

## FIXES

### User interface (UI)

* Fixed position of the "Attack All" button.

### Other

* Fixed that some look at cards effect did return the cards to the bottom instead of top of the library (e.g. Ponder).
* Fixed problem with possibility to undo some payed effects.
* Fixed a bug when token permanents were put on top or buttom of library (e.g. using activated ability of a copied Timestream Navigator).

### CARD FIXES

* Scourge of the Throne - Fixed that not only attacking creatures were untapped.
* Simic Manipulator- FIxed that it always failed to find a valid target for its tap ability.
* Tilonalli's Summoner - Fixed exile handling of created tokens.

## ADDED CARDS

* Johnny Combo Player
* Lodestone Bauble in Masters Edition II
* Nebuchadnezzar in Masters Edition III
* Spy Network in Onslaught
* Stangg in Masters Edition III

# Release 1.4.27V2 (2018-02-04)

## NEW FEATURES

### User interface (UI)

 * Added battlefield colorizing panel on player's priority for different phases ([#1201](https://github.com/magefree/mage/issues/1201));
 * Added settings to change battlefield colorizing: disable, one color, multicolor ([#1201](https://github.com/magefree/mage/issues/1201));
 * Improved battlefield feedback buttons size ([#1201](https://github.com/magefree/mage/issues/1201));
* Included range of influence display in message log at game startup;

## FIXES

### Deck editor

* Removed land set restriction on limited add land dialog ([#4373](https://github.com/magefree/mage/issues/4373));
* Fixed "layout mismatch" error on open some decks ([#4311](https://github.com/magefree/mage/issues/4311));

### Other

* Some fixes/changes to priority skip handling.
* Fixed client filter not showing MTGO 1v1 Commander tables.

### SET FIXES

### ABILITY FIXES

* Bushido - Fixed that it triggerd wrongly for each blocker instead of only once if blocked.

### CARD FIXES

* Coveted Peacock - Fixed that the Goad ability did not trigger.
* Expel from Orazca - Fixed that put to library was not optional.
* Lightning Storm - Fixed that abilities from stack abilities could be activated without cost paying (#4371).
* Sword of War and Peace - Fixed damage handling of triggered effect.
* Vermiculos - Fixed that its ability did only trigger for artifacts entering that are controlled by the controller of Vermiculos instead of all artifacts entering.


# Release 1.4.27V1 (2018-01-28)

## Fixes

### General

* Update connection dialog to point to Xmage.us from xmage.woogerworks.com.
* Added banned standard cards of 2018-01-15.
* Fixed errors with server lost of player priority on lagged game aka "all wait each other" ([#4448](https://github.com/magefree/mage/issues/4448));
* Fixed non working SVG icons on machines without java's JDK software ([#4410](https://github.com/magefree/mage/issues/4410));
* Fixed visible empty sets in new tournament dialog ([#4415](https://github.com/magefree/mage/issues/4415));
* Added logic to suppress failing callbacks to users that lost connection.
* Fixed some problems that produced exceptions that broke the current game.
* Readded message if user lost connection.

### SET FIXES

* RIX - Fixed number of cards in booster.

### ABILITY FIXES

* Ascend - Fixed that not all types of permanets were counted (e.g. Planeswalker).
* Fixed that combat damage triggered abilities go to stack during the related combat step.

### CARD FIXES

* Akki Coalflinger - Fixed tooltip text.
* Malakir Bloodwitch - Fixed that it gives life two times instead one.
* Mass Polymorph - Fixed that it move cards to hand instead exile ([#4420](https://github.com/magefree/mage/issues/4420));
* Infernal Genesis - Fix that incorrect Minion creature token was used (closes #4445)
* Jack-in-the-Mox - Fixed that ability could always be undone.
* Reyhan, Last of the Abzan - Fixed death trigger (fixes #4055) 
* Slaughter the Strong - Fix that controller chooses targets for all players (closes #4436).

## ADDED CARDS

* Equal Treatment in Torment
* Fasting in The Dark
* Fire and Brimstone in The Dark
* Keeper of the Dead in Exodus
* Lurker in The Dark
* Necropolis in The Dark
* Psychic Allergy in The Dark
* Purgatory in Mirage
* Retromancer in Urza's Saga
* Spitting Slug in Time Spiral "Timeshifted"
* Sulfuric Vapors in Urza's Saga
* Wand of Ith in The Dark
* War Barge in Time Spiral "Timeshifted"
* Worms of the Earth in The Dark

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
