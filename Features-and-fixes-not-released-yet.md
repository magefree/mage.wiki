# Features and fixes not released yet

## NEW FEATURES

### Images
* Added svg symbols download from scryfall (HQ mana icons)

### Deck editor
* Added new deck list import format: [deckstats.net](http://deckstats.net/) (support `//sideboard`, `SB:` and `#comment` tags in text format);
* Added message dialog with errors and problems on deck import/load (show line number and problem);

### Cards
* Added cards from [unstable set](https://scryfall.com/sets/ust);

## FIXES

### Images
* Fixed face images weren't working (https://redd.it/7e0rpg)

### Deck editor
* Added loading cursors on import, load, generate deck process;
* Fixed double window popup on cancel/close import from clipboard window;
* Added new checks on text import format (too many empty lines, too big card's amount: more then 100);

### Viewer
* Fixed error on viewing sets with non standard card numbers like "103b";

### Other
* Fixed card's errors when game or images installed to path with `$` (dollar) symbol;

## CARD FIXES

* Fumigate - Fixed that the destroy effect was not handled separate from the life gaining effect (fixes #4250).
* Mass Mutiny - Fixed a traget problem (only one target) (fixes #4265).

TODO: ADD OTHER CARD FIX INFORMATION TO THE LIST