# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## New cards and modes
* Added 30 adventure cards from Throne of Eldraine;
* Added 1 card from Onslaught (Crown of Fury);
* Added 30 cards from Theros Beyond Death;
* Added December 2019 Vintage Cube;

## Improved GUI
* Added playable card marks in look-at windows;
* Added playable mark for cards with non hand play, "as though" mana and dynamic alternative costs;
* Added playable mark for split cards;
* Fixed some bad layout (window height too big) of random booster draft tournament dialog;

## New AI
* Reworked computer's permanent targeting;
* Computer can select permanent targets more smarter (as example: boost own creatures and destroy opponent's creatures);
* Computer can use permanent targets more smarter with "up to" effects;
* Improved permanent target choices on card score (as example: boost most valuable, discard most weaker);
* Added support to play non-hand spells (revealed, looked-at, exiled);
* Added support to play "as though" mana and alternative costs;
* Fixed that it could freeze the game on non available targets;
* Fixed that it couldn't see all available targets;
* Fixed that it could target wrong permanents (as example: use opponent graveyard instead own);

## Reworked "as though" effects
* As though abilities - mproved combo support for non hand play, "as though" mana and dynamic alternative costs with split/adventure cards;
* Alternative costs - added multiple cards/effects support (old version supported only 1 active effect per player);
* AI can see and play that cards;

## Other fixes
* Fixed some general problems with detection of the power of died creatures and fixed a problem that counters were added to the wrong instance of a card (as example: Elenda, the Dusk Rose #6035);
* Fixed a problem that dies triggered abilities from tokens that were removed by an effect did nevertheless trigger (#5825);

## Abilities fixes
* Reveal cards and put to hand ability - fixed that it was able to move all cards to hand (Brass Herald);
* Copy spell for each other spell that it could target - fixed that copies of some spells can't be re-targets (#6096); 
* Frogify ability - fixed that AI cast it on own permanents (#6103);
* Return to hand - fixed that it could raise rollback error with commanders (#6101);
* Copy activated ability - fixed that it could raise error after triggering on copied permanents;
* Devotion abilities - added card hints about current devotion value;
* Target card abilities - fixed that some rare cards could raise rollback error or couldn't find any targets (as example: Dawnbreak Reclaimer);
* Exploit abilities - fixed that do not allows to search library at the end (#5925);
* Brimstone Volley - fixed wrong condition (#6080);
* Nicol Bolas, God-Pharaoh - fixed rollback error on +1 ability (#6078);
* Plasm Capture - fixed that it gives double mana (#6077);


## Cards fixes
* Enduring Ideal - improved filter prompt text;
* Icon of Ancestry - fixed that it allows choosing creatures of non-matching types (#5933);
* Yennett, Cryptic Sovereign - fixed that it doesn't draw card on declining revealed card to cast (#5926);
* Zada, Hedron Grinder - fixed that it doesn't allow to choose copies order (#6096);
* True-Name Nemesis - fixed that AI choose itself (#5929);
* Deathless Knight - fixed triggered ability;
* Deafening Silence - fixed that it allowed to cast two non-creature spells;
* Mysterious Pathlighter - fixed a problem with the adding of +1/+1 counters (#6095);
* Guardian Beast - fixed handling of prohibiting artifact control and wrong rule text (#5922);
* Empowered Autogenerator - fixed that it was able to generate any amount of counters after cancel (#5958);
* Spark Double - fixed that copy of spark contained legendary type (#6097);
* Ashiok, Nightmare Muse  - added dialog to select spell to cast on exiled card;
* Mindshrieker - fixed that AI always target itself for discard instead opponents (#6099);
* Ludevic, Necro-Alchemist - fixed that it triggers on controller turn too, added condition hint;
* Snarespinner - fixed wrong text;
* Sisay, Weatherlight Captain - fixed select prompt text;
* Drakuseth, Maw of Flames  - fixed that it could combine damage to one target (#6091);
* Master Splicer - fixed text;
* Dead Ringers - fixed error (#6084);


## NEW FEATURES
### Cubes
* December 2019 Vintage Cube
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
* Fixed wrong rarity of Concordia Pegasus in M20 (was uncommon now common).

### GENERAL FIXES

### CARD FIXES

### ADDED CARDS
Throne of Eldraine (30 cards):
* Adventure cards

Onslaught (1 card):
* Crown of Fury

Theros Beyond Death (30 cards):
* Ashiok, Nightmare Muse
* Ashiok, Sculptor of Fears
* Athreos, Shroud-Veiled
* Commanding Presence
* Daxos, Blessed by the Sun
* Deathbellow War Cry
* Demon of Loathing
* Eidolon of Philosophy
* Elspeth, Sun's Nemesis
* Elspeth, Undaunted Hero
* Grasping Giant
* Hero of the Winds
* Inevitable End
* Ironscale Hydra
* Klothys's Design
* Leonin of the Lost Pride
* Memory Drain
* Mire's Grasp
* Nyxborn Colossus
* Nyxborn Courser
* Serpent of Yawning Depths
* Setessan Champion
* Sphinx Mindbreaker
* Staggering Insight
* Terror of Mount Velus
* The Akroan War
* Treeshaker Chimera
* Underworld Rage-Hound
* Underworld Sentinel
* Victory's Envoy