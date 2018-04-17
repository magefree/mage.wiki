# Features and fixes not released yet

## NEW FEATURES
 * Planechase is now available with 20 planes implemented.  Available as an option for new matches.  View available planes in the Card Viewer under Planechase Anthology.

### User interface (UI)
 * Added clickable links in message of the day panel (#4681);

### Images
 * Added localized card images download for Russian, Korean and Portuguese from wizards.com;

### Deck editor

### Gameplay

### Cards

### Other
 * Cheat engine: added optional set code in card's command (example: battlefield:Human:Island:HOU:1);
 * Added two new sample Planeswalker decks: "Huatli, Dinosaur Knight" and "Nissa, Genesis Mage";

## FIXES ----------------------------

### User interface (UI)

 * Fixed card hint window hangs and does not hide when the mouse move out (#4692)
 * Fixed summoning sickness mark in card viewer (#4514)
 * Fixed a problem in which card viewer would not retain selected tokens or cards option when switching between page sizes (#4514)
 * Fixed a problem that entchantments enchanting entchantments were not shown on the battlefield.

### Images


### Deck editor

### Viewer

### AI


### Other

* Added to all toUpperCase/toLowerCase calls the Locale.ENGLISH to prevent problems with some languages (e.g. Turkish).
* Fixed a problem that a gained "is all creature types" from continous effects were not propertly reset on permanents.

### SET FIXES

### ABILITY FIXES

* Morph - Fixed that turning creatures face up didn't restore their subtypes (fixes #4566).

### CARD FIXES

* Alhammarret, High Arbiter - Fixed not working ability that prevents spell casting (fixes #4561).
* Cowardice - Fixed not working target trigger (#4465)
* Deep Analysis - Fixed that its flashback costs did not work with mana casting cost modification effects (fixes #4677).
* Gallows at Willow Hill - fixed incorrectly creating a token for the artifact's controller instead of the target creature's controller.
* Kongming, 'Sleeping Dragon' - Unified spelling for all sets it is included.
* Mizzixs Mastery - Fixed a bug of that could lead to a endless loop if a player left the game.
* Planar Guide - Fixed handling of exiling and returning the creatures in a not correct way (fixes #4740).
* Vindictive Lich - Fixed that it did only execute the first effect (fixes #4742).

## ADDED CARDS
* Volcanic Wind in Mercadian Masques
* Woolly Mammoth in Ice Age
* Word of Undoing in Ice Age
* Wormfang Newt in Judgment
* Wormfang Turtle in Judgment
* Zombie Mob in Mirage

### (Placeholder) To find added cards since the last release:
<verbatim>
c:\xmage_release\mage\Utils>find_new_cards.pl

Assuming the tag command is on: "C:\Program Files (x86)\Git\bin\git.exe" tag

To generate from head to :
   ...
   xmage_1.4.28V0, press 85:
   xmage_1.4.28V1, press 86:
Choose your preferred tag: 86
</verbatim>
