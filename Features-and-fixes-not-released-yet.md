# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## NEW FEATURES
### Tokens
* Added new tokens support in scryfall download (C19, GRN, DOM, XLN, HOU, AKH, AER, KLD, EMN, SOI, OGW, BFZ);
* Fixed wrong Elemental token images in BFZ and OGW cards (Omnath, Locus of Rage, Seed Guardian, Chandra Flamecaller);
* Fixed missing Goblin token in DOM;
* Fixed missing Bird Illusion token in GRN;
* Fixed same Zombie token image in C19;
* Removed unnecessary tokens from AKH, HOU and EMN (card duplicates);

### Cards
* Added new Commander 2019 cards: Mandate of Peace, Chainer, Nightmare Adept, K'rrik, Son of Yawgmoth
* Added other XXX new cards;
* Added new set: Game Night 2019;
### User interface (UI)
### Images
* Added support to download Throne of Eldraine collector cards;
### Deck editor
### Gameplay
* Added two new formats: Pioneer and Centurion Commander;
* Updated ban list and points list in all formats;
* Added Commander 2019 sample decks (look at `/sample-decks/Commander/Commander 2019/`);
* Updated Freeform Commander Duel life total to 40 (#6010);
### Other

## FIXES ----------------------------
### User interface (UI)
### Images
### Deck editor
### Viewer
### AI
### Other
* Put cards into the graveyard - fixed that it do not allows to select order for 2-3 cards;
* Loses all abilities - fixed that "becomes creature" effect doesn't remove card type (Oko, Thief of Crowns and etc - #6051);
* When enchanted creature dies, return to hand - fixed that it can triggers on exile from graveyard like Necrogenesis (Demonic Vigor and etc - #6034);
* Dredge ability - fixed that it allow to dredge for controller instead owner (Animate Dead bug - #6037);
* Spells and abilities can't cause you to sacrifice/discard - fixed that it doesn't apply on emblems, stack and other objects (Sigarda, Host of Herons, Tajuru Preserver and Tamiyo, Collector of Tales);
### SET FIXES
### CARD FIXES
* Pollenbright Wings - fixed that it untaps all controller lands after attacking (#5126);
* Watcher for Tomorrow - fixed that it triggers on death instead leave the battlefield (#5854);
* Wall of Stolen Identity - fixed error (#6053);
* Leyline of Abundance - fixed that it triggers on opponents too (#6052);
* Oakhame Adversary - fixed that it doesn't reduce cost by 2 (#6025);
* Identity Thief - fixed that it can die on targeting another copy (#6028);
* Deafening Silence - fixed that it doesn't work (#6031);
* Tezzeret, Cruel Machinist - fixed that last ability doesn't work (#6033);
* Repeated Reverberation - fixed that it doesn't create copies after planeswalker use up all the loyalties (#6049);
* Mesmeric Fiend - fixed error on enter the battlefield trigger;
* Yarok's Fenlurker - fixed error on empty hand;
* Gift of Doom - fixed that it doesn't work (#6045);
* Pernicious Deed - fixed that it doesn't trigger cards with dies attachment trigger like Skullclamp (#6047);
* Escaped Shapeshifter - fixed that it doesn't count Escaped Shapeshifter to apply effect;
* Krenko, Mob Boss - fixed that it counting only goblin creatures instead any goblins;
* Leadership Vacuum - fixed error;
* Elsha of the Infinite - fixed error;
* Irresistible Prey - fixed not working "must be block" ability (#4980);
* Obzedat, Ghost Council - fixed incorrectly interacting with other exile effects;
* Ayara, First of Locthwain - fixed that it trigger on any black permanents instead creatures (#6013);
* Syr Konrad, the Grim - fixed that it trigger on controller graveyard instead any (#6012);
* Ember Cleave - fixed wrong text about first strike instead double (#6008);
* Syr Faren, the Hengehammer - fixed that it gives dynamic boost instead static;
* Kenrith, the Returned King - fixed wrong black ability (#6007);
* Lochmere Serpent - fixed that it doesn't targeting cards in graveyards;
* Thrill of Possibility - fixed wrong text;
* Covetous Urge - fixed that it allowing any card to be cast;
* The Cauldron of Eternity - fixed wrong text;
* Elfhame Sanctuary - fixed that it doesn't revealing the card it finds;
* Shriekhorn - fixed wrong text;
* Training Grounds - fixed that it applying to noncreature permanents;

### ADDED CARDS