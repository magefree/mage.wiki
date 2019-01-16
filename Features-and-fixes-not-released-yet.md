# Features and fixes not released yet

Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## NEW FEATURES

### Major changes  
 * Added full playable Ravnica Allegiance (RNA) set;
 * New images download dialog;
 * Many new features from unreleased 1.4.32V0 version like UMA set, improved draft AI and etc ([read more](https://github.com/magefree/mage/wiki/Release-1.4.32));

### User interface (UI)
 * Improved connection dialog, added new buttons to load BETA server and checks servers online status;
 * Added new images download dialog:
  * new option to download all modern cards;
  * new language selection (no needs to selects it in app's preferences);
  * new re-download mode (no needs to delete zip-files before download from new source or language);
  * new sorted sets list with codes, release dates and full search button;
  * all sets are sorted and have released date info;
  * new language support: Chinese Traditional;
 * Added working popup hints for buttons and cards while user in choose mode (useful for games);
 * Draft logs now compatible with MTGO format and can be viewer by third part like https://magic.flooey.org/ (#5450)
 * Added damage info on re-targeting targets (on copy);

### Images
 * Added tokens download from scryfall source (RNA and RIX, other sets will be later, see #4174);

### Deck editor
 * Added new import format: o8d from [OCTGN platform](http://octgngames.com/mtg/);
 * Added new import format: cod from [Cockatrice](https://github.com/Cockatrice/Cockatrice);

### Gameplay
 * Added "SCG Con Cube 2018 December"
 * Added "MTGO Vintage Cube December 2018"

### Cards

### Other

## FIXES ----------------------------

### User interface (UI)
 * Fixed that users can't watch tournament games;
 * Fixed that card viewer doesn't show emblems/planes on right page;
 * Fixed wrong table selection/open in lobby;

### Images

### Deck editor

### Viewer

### AI

### Other
* Fixed that freeform commander don't ignore banned cards from basic commander;
* Fixed that joke sets was legal in commander games;
* Fixed player target handling of TargetPermanentOrPlayer.java (fixes Shalai + Burning Sun's Avatar #5252 problem).
* Fixed a problem with TapEnchantedEffect that could cause cast exceptions (fixes #5509).


### SET FIXES

### ABILITY FIXES

* Fixed a problem with variable life costs (e.g. Toxic Deluge) and prevent pay life effects (e.g. Angel of Jubilation) that did not work for those spells.
* Fixed that the becomes land effects of Gaea's Liege and Graceful Antelope did not end when the effect creating source left the battlefield.
* Fixed wrong texts for draw card abilities;
* Fixed wrong re-targeting on copy complex cards;

### CARD FIXES

* Angel of Jubilation - Fixed that the effects of the Angel did not handle the range of affected players correctly.
* As Foretold - Fixed that it don't allow to choose which one to use if he/she has multiple cards in play (#5480)
* Burning-Tree Shaman - Fixed that damage was unpreventable;
* Circle of Affliction - Fixed that the triggered ability was wrongly also applied for damage dealt to other players.
* Drastic Revelation - Fixed that it discard not full hand;
* Glissa the Traitor - Fixed that trigger wasn't optional;
* Grave Betrayal - Fixed that it doesn't work (#5488)
* Harsh Mentor - Fixed that damage was unpreventable;
* Herald's Horn - Fixed that it doesn't check for correct type on upkeep (#5457)
* Immolation Shaman - Fixed that damage was unpreventable;
* Jace, Architect of Thought's - Fixed that the content of the second pile always showed all three cards.
* Kess, Dissident Mage - Fixed that it did not allow split cards from graveyard. Fixed some other problems with the card.
* Lord Windgrace - Fixed tooltip rule text.
* Loreseeker's Stone - Fixed that copies of the card don't increase the cost (#5499);
* Mishra's Self-Replicator - Fixed that ability asked twice for payment;
* Myth Unbound - Fixed the two working abilities(#5347).
* Oath Of Lieges - Fixed that copy of opponent's card don't work, fixed that it can shuffle lib without search;
* Old Fogey - Shortened the generated rule text, so that nothing was cut at the end of the text.
* Pattern Of Rebirth - Fixed that it can shuffle lib without search;
* Rakshasa Vizier - Fixed that it doesn't trigger at all on when using delve cards (#5479)
* Rowan Kenrith - Fixed that emblem doesn't work (#5474)
* Samurai of the Pale Curtain - Fixed that it's not replaces graveyard with exile;
* Scholar of Athreos - Fixed that damage was dealt instead of life loss.
* Simic Manipulator - Fixed that no legal targets for the activated ability (#5460)
* Thief of Sanity - Fixed handling of authorized player for the triggered ability.
* Vedalken Engineer - Fixed a problem that the promt to choose a color was unintended shown if player got priority.
* Much more fixes for new and old cards;

## ADDED CARDS

[Add on Release]
