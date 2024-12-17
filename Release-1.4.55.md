# Release 1.4.55V3 (2024-12-16)

## Hot-fix release and December banned cards
New hot-fix release contains December 16 banned and restricted cards list. It includes ~6 new cards from Baldur's Gate, Duskmourn, Foundations and other sets, some ability and card fixes too.

## Other fixes
* game: updated bans list for [December 16 changes](https://magic.wizards.com/en/news/announcements/banned-and-restricted-december-16-2024);
* client: added java version and charset info to error report;
* client: improved default run scripts for better compatibility with non-ascii paths, increased default memory limit to 2 GB (#13121);

## Ability fixes
* Dies, destroy, leaves and sacrifice triggers - fixed that it doesn't work on itself for some cards (#13089);
* When you cast this spell - fixed that it required double cost for cards with alternative costs like Evoke (example: Nulldrifter, #12843);

## Card fixes
* Come Back Wrong - fixed game error on usage with tokens (#13056);
* Elvish Branchbender - fixed that it works after blink (#13064);
* First Responder - fixed that it doesn't add counters;
* Gornog, the Red Reaper - fixed that it doesn't trigger on attack (#13100);
* Havengul Laboratory // Havengul Mystery - fixed that it doesn't transform back on creature leaves;
* Itlimoc, Cradle of the Sun - added card hint with additional info;
* Orim's Chant - fixed game error on kick usage (#13130);
* Pol Jamaar, Illusionist - fixed not working draw effect (#13106);
* Shivan Dragon - fixed wrong card name in J21 set (#13138);

## New cards
* Alchemy Horizons: Baldur's Gate:
  * Mirror of Life Trapping
* Commander Legends: Battle for Baldur's Gate:
  * Hezrou
* Duskmourn: House of Horror Commander:
  * The Master of Keys
* Foundations:
  * Banner of Kinship
  * Quilled Greatwurm
* Mystery Booster 2:
  * Hish of the Snake Cult

***

# Release 1.4.55V2 (2024-12-01)

## Triggers hot fix and 8 new cards
New hot fix contains fixed regression error with triggers. Also it includes ~8 new cards from DSK, DSC, LEG and MB2 sets.

## Other fixes
* GUI, chat: fixed wrong text style on preference's enabled profanity filter (#13063);

## Ability fixes
* Triggered abilities - fixed that it can trigger from hand or library (#13089);

## Card fixes
* Alesha, Who Laughs at Fate - fixed wrong boost (#13092);
* Pollywog Prodigy - fixed game error on usage (#13097);

## New cards
* Duskmourn: House of Horror:
  * The Tale of Tamiyo
* Duskmourn: House of Horror Commander:
  * Fear of Sleep Paralysis
* Legends:
  * Firestorm Phoenix
* Mystery Booster 2:
  * Gobland
  * Indicate
  * Mox Poison
  * Wisedrafter's Will
  * Wrath of Leknif

***

# Release 1.4.55V1 (2024-11-30)

## Foundations and 221 new cards
New release contains 221 new cards, most from Foundations, but also includes new cards from DFT, DSK, DSC, MKC and other. New real life booster generations for old sets and improved target auto-choice by GUI. And of course it has many fixes for abilities and cards.

## Improved booster generation
Added [real life booster collation and runs](https://www.lethe.xyz/mtg/collation/) in old and new sets instead generic rarity distribution:
* APC, DMR, EXO, INV, JUD, LCI;
* LRW, MOM, NPH, ODY, ONE, ONS;
* SHM, TMP, TOR, ULG, USG, VIS;

## GUI improves and fixes
* game: improved auto-choose logic for single targets, added more compatible use cases, e.g. auto-choose target opponent in duel game (#13036, #12466, #12784);
* game: added default card hint to see day/night and next turn transform conditions (use player panel to see that hints #8414);
* game: added card popup support in choose target amount dialogs (example: damage distribution, #9827);
* game: fixed black background instead card hint popup on some java versions (#12857);
* table: improved save/load config for new table dialog (miss player types, AI skill level and deck files params, #12981);
* table: improved save/load config for new tourney dialog (miss num seats, decks, skill, player types and other params, #12981);
* other: added new error dialog for more use cases;
* other: improved text color in dark theme for better readability (#12873);
* preferences: removed outdated settings with images download threads (it's 5 by default now);

## Other fixes
* game: updated rules for first/second main phases (#12788);
* game: updated bans list like Tamiyo, Inquisitive Student from commander (#12948);
* game: added reprints to Wilds of Eldraine Commander;
* images: fixed very slow download finish in some use cases;
* server: improved stability, improved disconnection logs, fixed some race conditional bugs and freezes;

## Ability fixes
* Whenever, Whenever one or more - improved combo support with multiple events at the same time, now it will generate one or multiple triggers due card rules (example: Exquisite Blood, #13057, #10805);
* Leaves-the-battlefield triggers - improved combo support with sacrifice cost, mass removal and other actions with source remove (no trigger bugs, #13088);
* If xxx triggers, that ability triggers an additional time - fixed that it doesn't work on blink/remove (example: Harmonic Prodigy, Annie Joins Up, Clara Oswald, Echoes of Eternity);
* Hideaway - improved combo support with multiple/copied hideaway effects (#13009);
* Recover abilities - fixed that it doesn't ask to pay a cost on multiple triggers;

## Card fixes
* Diresight - fixed wrong draw amount;
* Enduring Courage - fixed miss boost effect (#12937);
* Enduring xxx - fixed that it return card under wrong player (example: Enduring Courage);
* Erestor of the Council - fixed that it wasn't drawing a card;
* Florian, Voldaren Scion - added card hint;
* Keen-Eyed Curator - fixed not working boost effect (#13022);
* Landscaper Colos - fixed that it able to use own graveyard;
* Legion's Initiative - fixed that it is not working and left your creatures in exile for ever (#12900);
* Mage Hunter's Onslaught - fixed that it doesn't work in some use cases;
* Marchesa, Resolute Monarch - fixed that it trigger on wrong damage (#12994);
* Master of the Wild Hunt - reworked to use single damage dialog instead multiple calls, added card hints (#9827);
* Popular Entertainer - fixed that it doesn't trigger on damage (#13060);
* Tatsunari, Toad Rider - fixed that ability doesn't allow reach creatures to block (#13059);
* The Mindskinner - fixed that it doesn't mill, fixed wrong damage prevent (#12928);
* The Raven's Warning - fixed wrong targeting on trigger;
* Verrak, Warped Sengir - improved combo support with phyrexian style effects like K'rrik, Son of Yawgmoth (#10119);
* Wick's Patrol - fixed wrong targeting on trigger;
* Zimone, Mystery Unraveler - improved targeting;

## New cards
* Foundations - added 126 new cards;
* Foundations Jumpstart - added 52 new cards:
* Aetherdrift:
  * Brightglass Gearhulk
  * Daretti, Rocketeer Engineer
  * Earthrumbler
* Assassin's Creed:
  * Become Anonymous
  * Ezio Auditore da Firenze
* Bloomburrow:
  * Dragonhawk, Fate's Tempest
  * Festival of Embers
  * Jackdaw Savior
  * The Infamous Cruelclaw
* Duskmourn: House of Horror:
  * Fear of Abduction
  * Ghost Vacuum
  * Grab the Prize
  * Irreverent Gremlin
  * Leyline of Transformation
  * Meathook Massacre II
  * Niko, Light of Hope
  * Omnivorous Flytrap
  * The Rollercrusher Ride
  * Unstoppable Slasher
* Duskmourn: House of Horror Commander:
  * Curator Beastie
  * Formless Genesis
  * Giggling Skitterspike
  * Glitch Interpreter
  * Redress Fate
  * Seance Board
  * Shriekwood Devourer
  * The Lord of Pain
  * Valgavoth, Harrower of Souls
  * Zimone, Mystery Unraveler
* Fallout:
  * Grim Reaper's Sprint
  * Overencumbered
* Murders at Karlov Manor Commander:
  * Boltbender
  * Havoc Eater
  * Hot Pursuit
  * Ransom Note
* Mystery Booster 2:
  * Stone Drake
* Wilds of Eldraine Commander:
  * Tegwyll's Scouring
* Secret Lair Drop:
  * Black Panther, Wakandan King
  * Captain America, First Avenger
  * Iron Man, Titan of Innovation
  * Storm, Force of Nature
  * Wolverine, Best There Is
* Unknown Event:
  * More of That Strange Oil