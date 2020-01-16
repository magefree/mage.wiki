# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## Other
* Deck editor: fixed error message "layout mismatch" for decks with special cards number (PUMA set and other);
* Deck editor: cards from CELD and ELD sets moved to one ELD set;
* Game: updated ban list in Modern (Mox Opal, Mycosynth Lattice, Oko, Thief of Crowns);
* Game: updated cards [after oracle and rules from 10.01.2020](https://magic.wizards.com/en/articles/archive/news/oracle-changes-2020-01-10) (#6170);
* Server: fixed not started games in some cases;

## Abilities fixes
* Transform abilities - fixed a problem with wrong P/T of permanets that transform back again to the original source card (#6156);
* Target opponent or planeswalker abilities - fixed rollback error while AI plays that cards;
* Escape abilities - removed additional cost text from card rules;
* Deals damage to player - fixed that some cards deals combat damageinstead non-combat;
* Target card from exile - fixed rollback error while AI try to play some cards with targets from exile;
* Sagas abilities - fixed that some sagas from THB set not working;
* My turn condition - added card hints about turn;
* Tapped for mana abilities - fixed that it cause rollback error if you cast second card with that effect (Nyxbloom Ancient, etc);
* Escape abilities - fixed missing game log about cast with Escape;
* Escape abilities - fixed that it can't cast cards with targets;
* Choose card in hand - fixed rollback error for some cards like Nicol Bolas, Dragon-God and many other;
* Moving commanders between zones - added game log about moving (Leadership Vacuum and other);

…not reported in the game log.

## Cards fixes
* Kiss, Dissident Mage - Fixed that it did not exile from graveyard casted split cards;
* Momentary Blink - fixed that it return creature under controller instead owner;
* Conqueror's Galleon - fixed that it returns under owner control instead your;
* Colfenor's Urn - fixed wrong text;
* Thryx, the Sudden Storm - fixed missing cost reduction ability was not added to the card;
* Soulfire Grand Master - fixed that it doesn't work for adventure or split cards (#6182);
* Wild Evocation - fixed that it doesn't work with split or adventure cards (#6184);
* Displace - fixed that it return cards under your control instead owner;
* Thassa, Deep-Dwelling - fixed text;
* Yorvo, Lord of Garenbrig - fixed that it doesn't add +1 counter is green creature dies before resolve;
* Mogis, God of Slaughter - fixed that it deals combat damage, fixed wrong AI targeting;
* Haktos the Unscarred - fixed that protection ability not working correctly;
* Identity Thief - fixed wrong copy effect (#6177);
* Thirst for Meaning - fixed that it doesn't allow to discard artifact card as pay;
* Thirst for Knowledge - fixed that it doesn't allow to discard enchantment card as pay;
* Serra the Benevolent - fixed wrong text for +2 ability;
* Huatli, Dinosaur Knight - fixed wrong text for -7 ability;
* Chainweb Aracnir - fixed rollback error on ETB;
* Brawl - fixed rollback error on gain ability usage;
* Sludge Strider - fixed rollback error on card usage;
* Crypsis - fixed rollback error on card usage;
* Gallia of the Endless Dance - fixed missing boost ability;
* Polukranos, Unchained - fixed that it not getting counters when entering from a zone other than the stack;
* Goblin Clearcutter - fixed that tapped for mana replacement effects ignore his mana;
* Chrom Mox - fixed that tapped for mana replacement effects ignore his mana;
* Oreskos Explorer - fixed rollback error;
* Nicol Bolas, Dragon-God - +1 ability: fixed that opponent can skip exile step, fixed that AI selects wrong cards/permanents;
* Panopticon Plane - fixed draw card abilities;
* Scroll of Fate - fixed rollback bug;
* Marisi, Breaker of the Coil - fixed that it can't cast ability;
* Aether Gust - fixed that AI targets own objects first (#6159);
* Vivien, Arkbow Ranger - fixed target handling of +1 ability;
* Kiss, Dissident Mage - Fixed that it did not exile from graveyard casted split cards;

## NEW FEATURES
### Cubes
### Tokens
### Cards
### User interface (UI)
### Images
### Deck editor
### Gameplay

## FIXES ----------------------------
### User interface (UI)
### Images
### Deck editor
### Viewer
### AI
### Other
### SET FIXES

### GENERAL FIXES



### CARD FIXES

### ADDED CARDS