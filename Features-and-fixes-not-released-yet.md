# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## New cards
* Added two new cards: Spectral Shield (ICE) and Barbed Wire (MMQ);

## New game mode - Freeform Unlimited Commander
* Useful to test EDH Cube decks and other cards (#6211);
* No deck size limit;
* No color identity limit;
* No singleton rule;
* No commander type limit;
* Any amount of commanders in sideboard;

## Double face card improves
* Fixed that face down card displays without image (now it shows default card's back);
* Fixed that it doesn't update card image and text after transform button pressed (#6217);
* Fixed that card lost selection and can't be selected again after transform button pressed;

## Other
* Cheat engine: added special command [@activate opponent ability];
* UI: added card hints about active requirement effects (permanent must attack or must block);
![shot_200129_070636](https://user-images.githubusercontent.com/8344157/73324899-fc491700-4265-11ea-91fe-cb3b1b4a8725.png)
* Server: added `/pings` chat command to show players and watchers ping info;
![shot_200131_223722](https://user-images.githubusercontent.com/8344157/73565120-5cb0a200-447a-11ea-8db1-ee6b8cfefcae.png)
* Client: added game logs rotation (`mageclient.log` file will be clean on too big size);

## AI improves
* Computer can play equipment/aura cards more frequent (computer can see and analyse all attached effects now);
* Computer can attach permanents with bad effects correctly (bad for opponents, good for itself);

## Abilities fixes
* Can't be target/attached effects - fixed that user gets multiple warning message about prevention effect;
* Infected counters - fixed rollback error on usage;
* Delay triggered abilities - fixed that copied spell with multiple delayed triggered abilities can freeze the game or missing from stack (example: Arcane Denial with Isochron Scepter, #5437);
* Target card in hands - fixed that player can stuck/freeze the game if it must select cards from opponent's hand (related #6209);
* Haunt ability - fixed that it applies after creature flickering (example: Cry of Contrition, see #6203);

## Cards fixes
* Gargos, Vicious Watcher - fixed that it doesn't triggers on targeting aura (#6238);
* Flicker of Fate - fixed that it return permanents tapped;
* Bloodthirsty Blade - fixed wrong text;
* Hatefull Eidolon - fixed not working draw effect (#6205);
* Etali, Primal Storm - fixed rollback error on empty library;
* God Eternal Kefnet - fixed rollback error on empty library;
* Glory Bearers - fixed that it boost itself too;
* Ayara, First of Locthwain - fixed that it can choose itself (#6229);
* Ashiok's Erasure - fixed that preventing cast ability doesn't work (#6228);
* Thassa's Oracle - fixed wrong text (#6223); 
* Vivien's Arkbow - fixed that it can't choose cards to put it on battlefield (#6225);
* Gadwick, the Wizened - fixed that it doesn't draw cards on ETB;
* Catalyst Stone - fixed rollback error on usage (#6220);
* Whirlwind Denial - improved log messages about pay action;
* Dawn Evangel - fixed not working triggered ability;
* Bolas's Citadel - fixed that it can't play cards with cycling (#6215);
* War's Toll - fixed that is applies restriction attack effect from any zone (from command, hand, etc);
* Extractor Demon - fixed wrong text (#6219);
* Smash to Smithereens - fixed that it doesn't make damage (#6216);
* Specter's Shriek - fixed that it can't select cards from opponent's hand (#6209);
* Magus of the Moon Bug - fixed wrong effect applies (#5500);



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
