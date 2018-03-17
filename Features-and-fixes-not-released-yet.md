# Features and fixes not released yet

## NEW FEATURES

### User interface (UI)

* Added hotkeys to pick number dialog (choose value by [ENTER] key);
* Improved "add mana in any combination" dialog (more info, colorizing, card example: Manamorphose);
* Added the display of live over the player avatar image (set on/off in preferences). 
* Untapping lands in response to a trigger is somewhat painful. Allow lands to be targeted automatically.

### Images


### Deck editor

* Saved the search checkbox options to reload the settings on next start of deck editor.
* Land Dialog - Added deck size value and images of mana symbols.

### Gameplay


### Cards

## FIXES ----------------------------

### User interface (UI)

* Fixed a bug that the mana symbols for monocolored hybrid mana (e.g. {2/w}) were not shown.
* Fixed a problem that a tooltip window was shown of cards from panels in the back.

### Images

* Fixed a problem with download of Unhinged card images with a card name.

### Deck editor

### Viewer

### AI

* Fixed a problem that the AI did not care for maximum allowed mana payment for X mana costs.
* Fixed a problem of the AI that it could cast cards with flashback without paying the costs.

### Other

* Saved table spectator setting to preferences.
* Fixed that commander replacement effect was wrongly only applied once (rule 903.9 - fixes #4585).
* Fixed a problem that triggered abilities that face down permanents got from other sourced did not trigger (fixes #4571).

### SET FIXES
* Alliances (ALL):
  * Fixed old style card numbers to new style (scryfall compatible);
  * Gorilla Shaman, Storm Shaman - fixed wrong rarity;

### ABILITY FIXES

* Miracle - Fixed a problem with miracle casting costs.

### CARD FIXES

* Cultivate - Fixed possible null pointer exception.
* Defiant Vanguard - Fixed that it works with Cloudshift type effects now also (fixes #4572).
* Dinosaur Hunter - Fixed a bug caused by the triggered ability.
* It That Betrays - Fixed that target handling of second triggered ability did not work correct (fixes #4568).
* Kindred Summons - Fixed that no creatures were put onto the battlefield.
* Pulmonic Sliver - Fixed that the put in the graveyard ability was not handled optional.
* Skirk Commando - Fixed triggered ability.
* Skullmane Baku - Fixed not working unboost ability (fixes #4599).
* Skyshrout War Beast - Fixed wrong P/T calculation because of wrong land filter.
* Sokenzan Renegade - Fixed a bug (#4614).


## ADDED CARDS

* Casting of Bones in Alliances
* Catalyst Stone in Odyssey
* Cytoshape in Dissension
