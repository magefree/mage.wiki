# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## New cards
* Added 121 new cards from Theros Beyond Death (THB) set, now it completed;

## Other
* Game: updated ban list in Modern (Mox Opal, Mycosynth Lattice, Oko, Thief of Crowns);
* Game: updated cards [after oracle and rules from 10.01.2020](https://magic.wizards.com/en/articles/archive/news/oracle-changes-2020-01-10) (#6170);
* Deck editor: cards from CELD and ELD sets moved to one ELD set;
* Deck editor: fixed error message "layout mismatch" for decks with special cards number (PUMA set and other);
* Server: fixed not started games in some cases;

## Abilities fixes
* Choose card in hand - fixed rollback error for some cards like Nicol Bolas, Dragon-God and many other;
* Deals damage to player - fixed that some cards deals combat damageinstead non-combat;
* Escape abilities - fixed missing game log about cast with Escape;
* Escape abilities - fixed that it can't cast cards with targets;
* Escape abilities - removed additional cost text from card rules;
* Moving commanders between zones - added game log about moving (Leadership Vacuum and other);
* My turn condition - added card hints about turn;
* Sagas abilities - fixed that some sagas from THB set not working;
* Tapped for mana abilities - fixed that it cause rollback error if you cast second card with that effect (Nyxbloom Ancient, etc);
* Target card from exile - fixed rollback error while AI try to play some cards with targets from exile;
* Target opponent or planeswalker abilities - fixed rollback error while AI plays that cards;
* Transform abilities - fixed a problem with wrong P/T of permanets that transform back again to the original source card (#6156);

## Cards fixes
* Aether Gust - fixed that AI targets own objects first (#6159);
* Brawl - fixed rollback error on gain ability usage;
* Chainweb Aracnir - fixed rollback error on ETB;
* Chrom Mox - fixed that tapped for mana replacement effects ignore his mana;
* Colfenor's Urn - fixed wrong text;
* Conqueror's Galleon - fixed that it returns under owner control instead your;
* Crypsis - fixed rollback error on card usage;
* Displace - fixed that it return cards under your control instead owner;
* Gallia of the Endless Dance - fixed missing boost ability;
* Goblin Clearcutter - fixed that tapped for mana replacement effects ignore his mana;
* Haktos the Unscarred - fixed that protection ability not working correctly;
* Huatli, Dinosaur Knight - fixed wrong text for -7 ability;
* Identity Thief - fixed wrong copy effect (#6177);
* Kiss, Dissident Mage - Fixed that it did not exile from graveyard casted split cards;
* Kiss, Dissident Mage - Fixed that it did not exile from graveyard casted split cards;
* Marisi, Breaker of the Coil - fixed that it can't cast ability;
* Mogis, God of Slaughter - fixed that it deals combat damage, fixed wrong AI targeting;
* Momentary Blink - fixed that it return creature under controller instead owner;
* Nicol Bolas, Dragon-God - +1 ability: fixed that opponent can skip exile step, fixed that AI selects wrong cards/permanents;
* Oreskos Explorer - fixed rollback error;
* Panopticon Plane - fixed draw card abilities;
* Polukranos, Unchained - fixed that it not getting counters when entering from a zone other than the stack;
* Scroll of Fate - fixed rollback bug;
* Serra the Benevolent - fixed wrong text for +2 ability;
* Sludge Strider - fixed rollback error on card usage;
* Soulfire Grand Master - fixed that it doesn't work for adventure or split cards (#6182);
* Thassa, Deep-Dwelling - fixed text;
* Thirst for Knowledge - fixed that it doesn't allow to discard enchantment card as pay;
* Thirst for Meaning - fixed that it doesn't allow to discard artifact card as pay;
* Thryx, the Sudden Storm - fixed missing cost reduction ability was not added to the card;
* Vivien, Arkbow Ranger - fixed target handling of +1 ability;
* Wild Evocation - fixed that it doesn't work with split or adventure cards (#6184);
* Yorvo, Lord of Garenbrig - fixed that it doesn't add +1 counter is green creature dies before resolve;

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
* Acolyte of Affliction
* Agonizing Remorse
* Alirios, Enraptured
* Alseid of Life's Bounty
* Ashiok's Forerunner
* Aspect of Lamprey
* Aspect of Manticore
* Blight-Breath Catoblepas
* Bronze Sword
* Bronzehide Lion
* Calix, Destiny's Hand
* Captivating Unicorn
* Chain to Memory
* Daybreak Chimera
* Deny the Divine
* Destiny Spinner
* Discordant Piper
* Dreadful Apathy
* Dream Trawler
* Dreamstalker Manticore
* Eidolon of Inspiration
* Elite Instructor
* Elspeth Conquers Death
* Elspeth's Devotee
* Elspeth's Nightmare
* Enemy of Enlightenment
* Entrancing Lyre
* Favored of Iroas
* Final Flare
* Flicker of Fate
* Flummoxed Cyclops
* Fruit of Tizerus
* Funeral Rites
* Furious Rise
* Glory Bearers
* Gravebreaker Lamia
* Grim Physician
* Hateful Eidolon
* Heliod's Intervention
* Heliod's Punishment
* Hero of the Games
* Hero of the Nyxborn
* Heroes of the Revel
* Hydra's Growth
* Hyrax Tower Scout
* Ilysian Caryatid
* Impending Doom
* Incendiary Oracle
* Iroas's Blessing
* Irreverent Revelers
* Karametra's Blessing
* Kroxa, Titan of Death's Hunger
* Labyrinth of Skophos
* Lagonna-Band Storyteller
* Lampad of Death's Vigil
* Loathsome Chimera
* Medomai's Prophecy
* Mindwrack Harpy
* Minion's Return
* Mirror Shield
* Mischievous Chimera
* Mogis's Favor
* Moss Viper
* Mystic Repeal
* Nessian Hornbeetle
* Nessian Wanderer
* Nexus Wardens
* Nightmare Shepherd
* Nylea's Forerunner
* Nylea's Huntmaster
* Nyxbloom Ancient
* Nyxborn Brute
* Nyxborn Marauder
* Nyxborn Seaguard
* Omen of the Dead
* Omen of the Hunt
* Phalanx Tactics
* Pharika's Libation
* Pheres-Band Brawler
* Protean Thaumaturge
* Rage-Scarred Berserker
* Relentless Pursuit
* Riptide Turtle
* Rumbling Sentry
* Sage of Mysteries
* Satyr's Cunning
* Sentinel's Eyes
* Setessan Skirmisher
* Setessan Training
* Shadowspear
* Shatter the Sky
* Skola Grovedancer
* Skophos Maze-Warden
* Skophos Warleader
* Slaughter-Priest of Mogis
* Sleep of the Dead
* Soulreaper of Mogis
* Stampede Rider
* Starlit Mantle
* Stern Dismissal
* Storm Herald
* Sunlit Hoplite
* Sunmane Pegasus
* Swimmer in Nightmares
* Temple Thief
* Thassa's Intervention
* Thaumaturge's Familiar
* Threnody Singer
* Thundering Chariot
* Transcendent Envoy
* Triton Waverider
* Triumphant Surge
* Underworld Charger
* Underworld Fires
* Uro, Titan of Nature's Wrath
* Venomous Hierophant
* Voracious Typhon
* Warbriar Blessing
* Wings of Hubris
* Witness of Tomorrows
* Wolfwillow Haven