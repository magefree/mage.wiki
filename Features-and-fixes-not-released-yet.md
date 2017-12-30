# Features and fixes not released yet

## NEW FEATURES

### User interface (UI)
* Added new choose dialog for mana color, creature types and etc:
  * Incremental search;
  * Keyboard hotkeys (up/down for select, enter for choose, escape for cancel/close);
  * Choose item by mouse double click;
  * Source card name visible for some choice dialogs;
  * Mana amount visible for selection color;
  * Cancel button on required choices now disabled;
* Updated connection dialog:
  * added icons, hints and button sizes was fixes;
  * added fast search flag/country button;

### Images
* Added svg symbols download from scryfall ([high quality icons](https://github.com/magefree/mage/pull/4203));

### Deck editor
* Added fast search set/expansion button;
* Added new deck list import format: [deckstats.net](http://deckstats.net/) (support `//sideboard`, `SB:` and `#comment` tags in text format);
* Added message dialog with errors and problems on deck import/load (show line number and problem);

### Gameplay
* added new tournament cube type: [MTGO Vintage Cube December 2017](https://magic.wizards.com/en/articles/archive/vintage-cube-cardlist);

### Cards
* Added new set: [Unstable](https://scryfall.com/sets/ust) (36 cards, :?: tokens)
* Added new set: [Explorers of Ixalan](https://scryfall.com/sets/e02) (47 cards, 1 token)
* Added new set: [Pro Tour Promos](https://scryfall.com/sets/ppro) (9 cards)
* Added new set: [Duel Decks: Merfolk vs. Goblins](https://scryfall.com/sets/ddt) (63 cards)

* Total new implemented cards: 112

## FIXES

### Images
* Fixed face images weren't working (https://redd.it/7e0rpg)
* Fixed wrong card numbers in sets: Tempest Remastered, Masters Edition IV, Urza's Legacy, Starter 2000, Star Wars, Limited Edition Beta, Fourth Edition;
* Fixed not working image downloading from [magidex.com](https://magidex.com/);
* Fixed land download from Wizards source (you need to delete the wrong land images in your image directory and download land images again if you see the wrong images).

### Deck editor
* Added loading cursors on import, load, generate deck process;
* Fixed double window popup on cancel/close import from clipboard window;
* Added new checks on text import format (too many empty lines, too big card's amount: more then 100);

### Viewer
* Fixed error on viewing sets with non standard card numbers like "103b";

### Other
* Fixed card's errors when game or images installed to path with `$` (dollar) symbol;
* Added Christmas logo from December 15 to January 15;
* Fixed a problem that subtypes were still present (e.g. for spell cost reduction) for cards cast face down (fixes #4277).

## SET FIXES
* Star Wars:
  * fixed that cards can't be added to deck (Darth Maul, Jedi Instructor);
* Tempest Remastered:
  * fixed that cards can't be added to deck (Legerdemain);
* Starter 2000: 
  * fixed that cards can't be added to deck (Goblin Hero, Hero's Resolve, Mountain);
  * added 2 missing cards (Rhox, Drudge Skeletons);
* Fourth Edition: 
  * fixed that cards can't be added to deck (Osai Vultures);
* Limited Edition Beta: 
  * fixed that cards can't be added to deck (Earth Elemental);
* World Magic Cup Qualifier: 
  * fixed that cards can't be added to deck (Inkmoth Nexus);
* Masters Edition IV:
  * added 12 alternative cards (4x Urza's Mine, 4x Urza's Power Plant, 4x Urza's Tower);
  * removed 2 wrong cards and added they to Pro Tour Promos (Liliana of the Veil, Snapcaster Mage)

## ABILITY FIXES

* Unearth - Fixed that a phased out creature were wrongly exiled by unearth.

## CARD FIXES

* Augur of Bolas - Fixed a problem with AI that can't choose the card from library.
* Cabal Ritual, Gemstone Caverns, River of Tears - Fixed a problem that the tap for mana event was sent twice for theses lands (fixes #4288).
* Curfew - Fixed targeting/protection issue.
* Fumigate - Fixed that the destroy effect was not handled separate from the life gaining effect (fixes #4250).
* Hollow One - Fixed counting of discarded/cycled cards if returned to hand during a turn.
* Mass Mutiny - Fixed a target problem (only one target) (fixes #4265).
* Mox Diamond - Fixed that the handling of token copys (e.g. by Mirrorworks) did not work correctly.
* Patron of the Nezumi - Fixed that the triggered ability did not work correctly for token permanents.
* Toxin Sliver - Fixed that the damaged creature was not destroyed.


:x:TODO: ADD OTHER CARD FIX INFORMATION TO THE LIST

## ADDED CARDS

*	Amateur Auteur in Unstable
*	Angrath, Minotaur Pirate in Rivals of Ixalan 
*	Angrath's Ambusher in Rivals of Ixalan
*	Angrath's Fury in Rivals of Ixalan
*	Arboria in Masters Edition III
*	As Luck Would Have It in Unstable
*	Ashnod's Cylix in Masters Edition II
*	Balduvian Frostwaker in Coldsnap
*	Baron Von Count in Unstable
*	Box of Freerange Goblins in Unstable
*	Branded Brawlers in Prophecy
*	Brass's Bounty in Rivals of Ixalan
*	Butcher Orgg in Onslaught
*	Buzzing Whack-a-Doodle in Unstable
*	Callous Oppressor in Onslaught
*	capital offense in Unstable
*	Captain's Hook in Rivals of Ixalan
*	Chittering Doom in Unstable
*	Corrosion in Visions
*	Crag Saurian in Mercadian Masques
*	Crow Storm in Unstable
*	Curious Killbot in Unstable
*	Death Charmer in Prophecy
*	Desolation in Visions
*	Doom Cannon in Onslaught
*	Dr. Julius Jumblemorph in Unstable
*	Earl of Squirrel in Unstable
*	Entrails Feaster in Onslaught
*	Excise in Prophecy
*	Faces of the Past in Scourge
*	Flay in Prophecy
*	Flint Golem in Nemesis
*	Fog Patch in Nemesis
*	Force Bubble in Scourge
*	Frontline Strategist in Scourge
*	Frostweb Spider in Coldsnap
*	GO TO JAIL in Unstable
*	Garbage Elemental C in Unstable
*	Garza's Assassin in Coldsnap
*	General Jarkeld in Ice Age
*	Glittering Lion in Prophecy
*	Glittering Lynx in Prophecy
*	Glyph of Life in Legends
*	Goblin Furrier in Coldsnap
*	Ground Pounder in Unstable
*	Hammer Helper in Unstable
*	Harvest Mage in Nemesis
*	Hollow Warrior in Prophecy
*	Hydradoodle in Unstable
*	Inhumaniac in Unstable
*	Kamahl's Summons in Onslaught
*	Keldon Battlewagon in Prophecy
*	Keldon Twilight in Planeshift
*	Krark's Other Thumb in Unstable
*	Landslide in Urza's Destiny
*	Last Rites in Premium Deck Series: Graveborn
*	Lingering Death in Scourge
*	Lobe Lobber in Unstable
*	Mad Science Fair Project in Unstable
*	Mana Cache in Nemesis
*	Mirror Strike in Prophecy
*	Mogg Toady in Nemesis
*	Mossdog in Nemesis
*	Oddly Uneven in Unstable
*	Orim's Cure in Mercadian Masques
*	Painiac in Unstable
*	Panglacial Wurm in Coldsnap
*	Retether in Planar Chaos
*	Revered Elder in Mercadian Masques
*	Rhystic Deluge in Prophecy
*	Rhystic Lightning in Prophecy
*	Rhystic Scrying in Prophecy
*	Rhystic Shield in Prophecy
*	Rhystic Syphon in Prophecy
*	Rimehorn Aurochs in Coldsnap
*	Rupture in Nemesis
*	Seeker in Legends
*	Shieldmage Elder in Onslaught
*	Shrouded Serpent in Prophecy
*	Sivvi's Valor in Nemesis
*	Snickering Squirrel in Unstable
*	Soldevi Steam Beast in Alliances
*	Sorrow's Path in The Dark
*	Soul Charmer in Prophecy
*	Spiritual Focus in Mercadian Masques
*	Squirrel-Powered Scheme in Unstable
*	Steel Squirrel in Unstable
*	Stromgald Spy in Alliances
*	Summon the Pack in Unstable
*	Swab Goblin in Rivals of Ixalan
*	Target Minotaur in Unstable
*	Tetzimoc, Primal Death in Rivals of Ixalan
*	The Big Idea in Unstable
*	The Immortal Sun in Rivals of Ixalan
*	Thresher Beast in Prophecy
*	Time Out in Unstable
*	Topple in Nemesis
*	Treacherous Link in Urza's Legacy
*	Tresserhorn Skyknight in Coldsnap
*	Vampire Champion in Rivals of Ixalan
*	Very Cryptic Command D in Unstable
*	Veteran Brawlers in Prophecy
*	Vona's Hunger in Rivals of Ixalan
*	Vraska, Scheming Gorgon in Rivals of Ixalan
*	Vraska's Conquistador in Rivals of Ixalan
*	Vraska's Scorn in Rivals of Ixalan
*	Walking Sponge in Urza's Legacy
*	Wall of Vipers in Prophecy
*	Warpath in Mercadian Masques
*	Wild Mammoth in Nemesis
*	Willing Test Subject in Unstable
*	Wing Storm in Prophecy
