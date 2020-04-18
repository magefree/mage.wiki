# Release 1.4.42V7 (2020-04-19)

## New game modes
* Added new draft cube: [MTGA Cube 2020 April](https://magic.wizards.com/en/articles/archive/magic-digital/mtg-arena-cube-sealed-card-list-2020-04-03);
* Added special set: [Mystery Booster](https://mtg.gamepedia.com/Mystery_Booster) (it can be used in other game modes like drafts);

## Planechase mode improves
* Images: added images download for planes (tokens from Planechase Anthology);
* Game: added two missing planes in set (The Zephyr Maze and Trail of the Mage-Rings);
* UI: added plane hint in game logs (now you can see popup with full plane description);
* UI: added info about planechase mode in game's startup logs;

## AI improves
* Fixed wrong targeting for gain control abilities (#6340); 
* Fixed wrong targeting for Fraying Sanity (#6339); 
* Fixed rollback errors on play cards with target stack (Diplomatic Escort, Not of This World, etc);
* Fixed that computer can't use spells and abilities on opponent's pre-combat main step;
* Fixed rollback errors in games with non creature tokens (example: Food token, see #6331);
* Monte Carlo AI: fixed double triggers of blocker declared event (with activated block requirement effect, see #6367);

## Other fixes
* Game: updated ban list in Brawl, Legacy and Modern;
* UI: fixed font size in what's new button;
* UI: added euro server button;
* Server: improved compatibility with Java 9+ and OpenJDK 9+ versions in custom servers (#6197);

## Abilities fixes
* Can't attack or block until pay abilities - fixed missing card texts (Floodtide Serpent, Qal Sisma Behemoth);

## Cards fixes
* Divine Visitation - fixed that it triggers for any tokens, not creature tokens only;
* Jaded Response - fixed that it doesn't countering multicolored spell (#6414);
* Mind's Desire - fixed that it doesn't work with split cards (#6337);
* Seize the Soul - fixed that it can target any creatures instead nonwhite, nonblack;


# Release 1.4.42V6 (2020-03-04)

## Ignore list improved
* Added support of usernames with spaces (#6305);
* Increased max limit from 50 to 100;
* Added list size info on connection or command usage;

## Game logs improves
* Added turn number and step info in game logs;
* Added preferences to enable or disable turn number and step info in game logs (default: activated);
* Fixed that json logs can't be disabled without disable other logs in settings;

## Other
* Game: updated DuelCommander ban list (#6304);
* Game: updated Canadian Highlander points list;
* Game: fixed that declare blocker step skips all the time on disabled "STOP skip on any/zero blockers" preferences (#6308);
* Rules: chicken subtype replaced by bird subtype (Chicken à la King, Chicken Egg, Fowl Play, Free-Range Chicken, Poultrygeist);
* Cheat engine: added support of `@ref` command (replace `@ref` by commands from another group, [more info](https://github.com/magefree/mage/commit/67cf4bc5351246d8c50918d7739b8080f03d5820#comments));

## Abilities fixes
* Non basic mana abilities - fixed rollback errors in AI games (#6300); 
* Becomes basic lands - fixed that it applies on layer 6 instead layer 4 (fixed combos like Dryad of the Ilysian Grove + Oko, Thief of Crowns, see #6292);

## Cards fixes
* Abeyance - fixed that it prevents any player from casting instants or sorceries (#6316);
* Angel's Grace - fixed that it set life to 1 instead prevent it (#6297);
* Argothian Pixies - fixed wrong combat damage prevention from non-artifacts (#6320);
* Cream of the Crop - fixed not working library choose (#6321);
* Devouring Hellion - fixed that it not trigger on itself and another creature dies (#6325);
* Hateful Eidolon - fixed wrong interaction with creatures with attachment dies (like Shadowspear, see #6296);
* Manipulate Fate - fixed missing draw effect;
* Myr Galvanizer - fixed that it untapps opponent myr's too (#6314);
* Oran-Rief Hydra - fixed that it doesn't work if triggered land leaves/blinked the battlefield (#6299);
* Rowan Kenrith - fixed wrong first ability (#6328);
* Shadowspear - fixed text (#6286);
* Sunlit Hoplite - fixed not working +1/0 ability (#6288);
* Thran Turbine - fixed that you can't spend mana for abilities (#6307);
* Verix Bladewing - fixed missing kicker ability (#6322);


# Release 1.4.42V5 (2020-02-21)

## Other
* Game: improved forced join on connection problem (player must leave game, more info in join message);
* Game: improved fix command (more info and fixes);
* Game: improved game startup message (more info about private messages and players stats);

## Abilities fixes
* Cost increasing abilities - fixed rollback error (#6284); 

## Cards fixes
* Athreos, Shroud-Veiled - fixed rollback error on usage (#6289);
* Dead Man's Chest - fixed exile window text;
* Mangara's Tome - fixed exile window text;
* Utopia Mycon - fixed unnecessary target choose;


# Release 1.4.42V4 (2020-02-15)

## Improved layers and combos
* Becomes creature abilities - fixed not working combos for some cards: Conspiracy, Opalescence, Necrotic Ooze, Starfield of Nyx and Yixlid Jailer (#6236);
* Becomes basic land abilities - fixed that it adds mana abilities in layer 6 instead layer 4, fixed combo of some cards like Spreading Seas, Blood Moon, Urborg, Tomb of Yawgmoth and etc (rule 305.7, see #6236);

## Improved monohybrid mana
* Fixed wrong manually pay by mana pool (it pays generic cost instead colored part of monohybrid);
* Fixed not working cost reduction effects (now monohybrid cost will be reduced correctly with some limitation, see #6130);

## Other
* Game: updated banned list for Centurion Commander (#6253);

## Abilities fixes
* Become target abilities - fixed that copy and change target dialogs can generate too much targetted events (as example: Bonecrusher Giants with a Clover can be overpowered, see #6158);
* Choose target card from hand abilities - fixed that some cards can't select cards from other player hand (Surgical Extraction, Extirpate and other, see #6210);
* Dynamic mana abilities - fixed missing mana text (affected cards like Priest of Titania);
* Prevent all damage - fixed wrong text;
* Put it in library abilities - fixed that that effect applies after source card blinked (Murderous Rider + Athreos, Shroud-Veiled and other, see #6270);
* Removing attacking creature from combat - implemented comprehensive rules 506.4c: if attacking planeswalker removed then attacking creature must stay in combat (#6245);
* Whenever you gain life abilities - fixed that creature with lifelink generates multiple gain life events instead one (Heliod, Sun-Crowned and other, see #6261);

## Cards fixes
* Chaos Wand - fixed that exiled spell can't be cast (#6241);
* Divine Visitation - fixed that it can't replace tokens (#6243);
* Irencrag Feat - fixed that it doesn't allow to cast first spell after it (#6265);
* Marsh Flitter - fixed that it can't sacrifice goblin;
* Medomai's Prophecy - fixed not working chapter 4 ability (#6262);
* Mogis, God of Slaughter - fixed missing damage on no creatures (#6232);
* Niv-Mizzet Reborn - fixed that it doesn't allow to select all possible cards, added logs about revealed cards (#6247);
* Sevinne's Reclamation - fixed that it can't cast copied card from graveyard (#6252);
* Skyfire Phoenix - fixed not working triggering ability (#6248);
* Stinging Lionfish - fixed that it can select any permanent instead non land (#6255);
* Turbulent Dreams - fixed that it discard but do not return (#6264);


# Release 1.4.42V3 (2020-02-01)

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
* Fixed that card lost selection and can't be selected again after transform button pressed;
* Fixed that it doesn't update card image and text after transform button pressed (#6217);

## Other
* UI: fixed that some user defined hotkeys can be broken after last update with abilities choose dialog;
* UI: improved prevention effect messages (now it shows source object name in message window);
* UI: added card hints about active requirement effects (permanent must attack or must block);
![shot_200129_070636](https://user-images.githubusercontent.com/8344157/73324899-fc491700-4265-11ea-91fe-cb3b1b4a8725.png)
* Game: added `/pings` chat command to show players and watchers ping info;
![shot_200131_223722](https://user-images.githubusercontent.com/8344157/73565120-5cb0a200-447a-11ea-8db1-ee6b8cfefcae.png)
* Client: added game logs rotation (`mageclient.log` file will be clean on too big size);
* Cheat engine: added special command [@activate opponent ability];

## AI improves
* Computer can play equipment/aura cards more frequent (computer can see and analyse all attached effects now);
* Computer can attach permanents with bad effects correctly (bad for opponents, good for itself);

## Abilities fixes
* Can't be target/attached effects - fixed that user gets multiple warning message about prevention effect;
* Can't cast prevention effects - fixed that UI marked affected cards as playable, but they're not;
* Delay triggered abilities - fixed that copied spell with multiple delayed triggered abilities can freeze the game or missing from stack (example: Arcane Denial with Isochron Scepter, #5437);
* Haunt ability - fixed that it applies after creature flickering (example: Cry of Contrition, see #6203);
* Infected counters - fixed rollback error on usage;
* Target card in hands - fixed that player can stuck/freeze the game if it must select cards from opponent's hand (related #6209);

## Cards fixes
* Agonizing Remorse - fixed not working loss life effect (#6202);
* Ashiok's Erasure - fixed that preventing cast ability doesn't work (#6228);
* Ayara, First of Locthwain - fixed that it can choose itself (#6229);
* Bloodthirsty Blade - fixed wrong text;
* Bolas's Citadel - fixed that it can't play cards with cycling (#6215);
* Catalyst Stone - fixed rollback error on usage (#6220);
* Dawn Evangel - fixed not working triggered ability;
* Driven // Despair - fixed wrong text (#6204);
* Etali, Primal Storm - fixed rollback error on empty library;
* Extractor Demon - fixed wrong text (#6219);
* Flicker of Fate - fixed that it return permanents tapped;
* Gadwick, the Wizened - fixed that it doesn't draw cards on ETB;
* Gargos, Vicious Watcher - fixed that it doesn't triggers on targeting aura (#6238);
* Glory Bearers - fixed that it boost itself too;
* God Eternal Kefnet - fixed rollback error on empty library;
* Hatefull Eidolon - fixed not working draw effect (#6205);
* Karn Liberated - fixed that a with Karn's ability exiled commander was not put to battlefield after game restart;
* Magus of the Moon Bug - fixed wrong effect applies (#5500);
* Smash to Smithereens - fixed that it doesn't make damage (#6216);
* Specter's Shriek - fixed that it can't select cards from opponent's hand (#6209);
* Thassa's Oracle - fixed wrong text (#6223); 
* Vivien's Arkbow - fixed that it can't choose cards to put it on battlefield (#6225);
* War's Toll - fixed that is applies restriction attack effect from any zone (from command, hand, etc);
* Whirlwind Denial - improved log messages about pay action, fixed wrong counter controller (#6200);

## ADDED CARDS
* Spectral Shield;
* Barbed Wire;


# Release 1.4.42V2 (2020-01-18)

## Choose abilities dialog improves
 * Added hotkeys to select options (1-9 for choice, SPACE/ENTER for done, BACKSPACE for cancel);
 * "Up to" modes choose dialog - added "done" button in dialog;
 * "Up to" modes choose dialog - fixed that user can't cancel if already selected one mode;
 * Added extra info about source object, selected and remaining modes to select, ability number for hotkey;
 * Fixed that mode choose dialog doesn't close on cancel (#6199);
![shot_200118_062435](https://user-images.githubusercontent.com/8344157/72657309-270cb300-39bc-11ea-8b33-85d20e3453f5.png)

## Abilities fixes
* Cast without paying its mana cost - fixed that some cards can freeze the game on disconnected player or non castable cards (Mizzix's Mastery and other);

## Cards fixes
* Bonfire of the Damned - fixed that it always damaging players even when a planeswalker is targeted;
* Erebos, Bleak-Hearted - fixed that it triggering by opposing creatures;
* Gadwick, the Wizened - fixed that it doesn't draw the cards;
* Kroxa, Titan of Death's Hunger - fixed that it sacrifice itself on escape cast too;
* Lagonna-Band Storyteller - fixed not working ability (#6192);
* Mandate of Peace - fixed that it can freeze then game with can't countered cards (#6162);
* Mizzix's Mastery - fixed that it can't choose targets (#6193);
* Mogis, God of Slaughter - fixed that it doesn't make damage if nothing to sacrifice;
* Rise to Glory - fixed that controller can't choose between two options (#6198);
* Seasoned Pyromancer - fixed that it can't be casted from graveyard;
* Tectonic Giant - fixed that it doesn't triggering on attack (#6194);


# Release 1.4.42V1 (2020-01-16)

![shot_200116_190904](https://user-images.githubusercontent.com/8344157/72536444-b0749600-3893-11ea-90fc-4e5d7d0c3daf.png)

## New cards
* Added 121 new cards from Theros Beyond Death (THB) set, now it is completed;

## Other
* Game: updated ban list in Modern (Mox Opal, Mycosynth Lattice, Oko, Thief of Crowns);
* Game: updated cards [after oracle and rules from 10.01.2020](https://magic.wizards.com/en/articles/archive/news/oracle-changes-2020-01-10) (#6170);
* Deck editor: cards from CELD and ELD sets moved to one ELD set;
* Deck editor: fixed error message "layout mismatch" for decks with special cards number (PUMA set and other);
* Server: fixed not started games in some cases;

## Abilities fixes
* Choose card in hand - fixed rollback error for some cards like Nicol Bolas, Dragon-God and many other;
* Deals damage to player - fixed that some cards deals combat damage instead non-combat;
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
* Marisi, Breaker of the Coil - fixed that it can't cast ability;
* Mogis, God of Slaughter - fixed that it deals combat damage, fixed wrong AI targeting;
* Momentary Blink - fixed that it return creature under controller instead owner;
* Nicol Bolas, Dragon-God - +1 ability: fixed that opponent can skip exile step, fixed that AI selects wrong cards/permanents;
* Oreskos Explorer - fixed rollback error;
* Panopticon Plane - fixed draw card abilities;
* Polukranos, Unchained - fixed that it not getting counters when entering from a zone other than the stack;
* Rashmi, Eternities Crafter - fixed not working ability (#6189);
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

## ADDED CARDS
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


# Release 1.4.42V0 (2020-01-09)

## New cards
* 95 new cards from Theros Beyond Death (THB);

## Freezes and stability improves
* Tournaments: fixed that games never starts if player got connection problem (disconnected player will force to join after 10 seconds and lose the game now, #6150);
* Game: no more game freezes on commanders from disconnected players in started games;
* Game: no more game freezes for disconnected players in started games (on mulligan, yes/no choices, etc);
* Game: improved /fix command to support disconnected/freezed players;
* Game: fixed priority lost for some abilities, fixed priority lost in declare attackers/blockers step;
* Added auto-chat messages about connection problem with opponents (checks player status every minute);
* Network data optimization (missing data compress for some server's responses);
* US server upgraded for less restarts (us.xmage.today);

## Tapped for mana improves
* Fixed that it can give too much mana (Mana Reflection and many other cards: #5943, #6106, #6102, #5935, #5385);
* Fixed that it asks players to choose in random moments;

## Adventure and split cards improves
* Split cards shows left and right mana cost now (in deck editor, hand, etc);
* Adventure cards shows adventure and normal cost now (in deck editor, hand, etc);
* Adventure cards shows adventure spell name in deck editor's list now;
* Adventure cards exile windows now show player name;
* Improved game logs (card hint works with adventure spell now, added original card info to cast's log);
* Added adventure spell info in permanent's rules on battlefield;
* Fixed wrong card name on the stack in image render mode;
* Added missing adventure card type info in rules (instant or sorcery);

![shot_200109_082038](https://user-images.githubusercontent.com/8344157/72037867-f68c9100-32b8-11ea-96d0-7eaaf754ded0.png)

## AI improves
* Buyback abilities - fixed that computer can't cast cards with buyback for normal cost (AI doesn't use buyback now);
* Kicker abilities - fixed that computer can't cast cards with kicker for normal cost (AI doesn't use kicker now);
* Replicate abilities - fixed that computer can freeze the game after play card with replicate (AI doesn't use it now);
* Target of an opponent's choice abilities - fixed that computer was able to cancel card cast, fixed wrong target chooses (Evangelize, Echo Chamber, Arena, Preacher, etc);
* Fixed that computer can't target a card on the battlefield if it contains tokens;
* Gain control abilities - fixed wrong target chooses by computer (selects weakest permanent instead of most powerful);
* Added old experimental Monte Carlo AI version to distributing (#6114);

## Other
* Game: Canadian Highlander - updated card points;
* Game: Centurion Commander - fixed missing banned cards Gaea, Mishra, Sensei and Yawgmoth;
* Game: Duel Commander - fixed missing banned card Yuriko;
* Images: fixed wrong images download for 6ED set;
* Deck editor: fixed missing loading cursor;
* Deck editor: fixed that RTR cards doesn't show in pioneer format filter;
* Deck editor: added new xmage export format with extra info about cards (color, CMC, types - #6110);

## Abilities fixes
* Commander change zone - fixed a problem of triggered effects that detect if a creature was exiled but the creature ended in a another zone (e.g. commander) (#5905);
* Council's Dilemma abilities - improved display of vote;
* Enters battlefield, played land triggered abilities - fixed multiple rollback errors on missing target;
* Explore abilities - fixed that it doesn't receive +1/+1 counter on empty library (#6127);
* Gain abilities - fixed wrong apply order for changeling and creature type depended effects (example: Amorphous Axe and Tempered Sliver combo, #6147);
* Gain control abilities - fixed that effect applied after effect's source leaves the battlefield (example: Varchild, Betrayer of Kjeldor with entering to battlefield creatures);
* Gain control abilities - fixed wrong targets for controlled permanent's abilities in some use cases;
* Lost abilities - fixed that some cards can remove abilities forever (example: Yixlid Jailer - #1147);
* Play from non hand zone - added missing spell choose dialogs (if card have alternative spells);
* Play top card from library - fixed rare rollback error with empty library;
* Play top card from library - fixed that player can see next top card before casting current top card (example: Bolas's Citadel);
* Play top card from library - fixed that unplayable lands marks as playable;
* Put card from hand to battlefield - fixed missing rule text about tapped (example: Arboreal Grazer);
* Until your next turn effects - fixed that continuous effects of lost/leaved players can be discarded by combat or some cards before next turn starts;

## Cards fixes
* Bolas's Citadel - fixed that it can't play cards with mana and other abilities;
* Carpet of Flowers - fixed that it doesn't trigger again after any zone change (#5315);
* Daxos, Blessed by the Sun - fixed triggering off of noncreature permanents;
* Distant Memories - fixed missing opponents asking in multiplayer (#6135);
* Emry, Lurker of the Loch - fixed that allows lands to be cast (#6137);
* Enchanted Evening - fixed not working combo with Starfield of Nyx (#6136);
* Ereboss Intervention - fixed that it boosting instead unboosting targets;
* Expropriate - fixed a problem that the prompt text of the select permanent selection to get the control of the permanent was not shown;
* Fae of Wishes // Granted - fixed that adventure spell targets non lands instead non creatures (#6123);
* Faerie Artisans - fixed a problem that the triggering permanent was not copied if it already left the battlefield (#5904);
* Gadwick, the Wizened - fixed that it killed with his draw ability on the stack if X is 0 and you draw no cards (#6149);
* Gargos, Vicious Watcher - fixed wrong triggering (#5918);
* Interplanar Beacon - fixed that it allow to add same mana (#6157);
* Legion's End - fixed that it exiling noncreature permanents;
* Lim-Dul's Vault - fixed that AI can freeze the game;
* Ludevic, Necro-Alchemist - fixed that it doesn't triggers after controller's damage, fixed that it doesn't triggers on no damage, fixed that it draws on controller's damage
* Militia Bugler - fixed that it puts cards in any order instead random;
* Murderous Rider - fixed that it not going to bottom of the library on death (#6117);
* Nicol Bolas, God-Pharaoh - fixed rollback error if someone disconnects while choosing cards to exile;
* Nicol Bolas, God-Pharaoh - fixed that -4 ability can target own stuff;
* Nissa, Vastwood Seer - fixed a bug of the Nissa, Sage Animist that the animated lands lost the creature type as soon as Nissa was cast again from command zone or from hand (#5677);
* Oath of Mages - fixed that damage replace events works incorrectly with it (example: Torbran's effect ignored);
* Opportunistic Dragon - fixed that the can't attack or block effect was not discarded if the Opportunistic Dragon left the battlefield;
* Questing Beast - fixed rollback error on damage prevent (#6116);
* Shared Fate - fixed endless loop if it was on the battlefield;
* Thopter Assembly - fixed that it doesn't returns to hand if no other thopters on battlefield;
* Tragic Arrogance - fixed a problem that under some circumstances permanents of the wrong player were sacrificed;
* War's Toll - fixed the implementation of the restriction effect;
* Yarok's Fenlurker - fixed rollback error with empty hand;

### ADDED CARDS
* Anax, Hardened in the Forge
* Allure of the Unknown
* Altar of the Pantheon
* Aphemia, the Cacophony
* Arasta of the Endless Web
* Archon of Falling Stars
* Archon of Sun's Grace
* Arena Trickster
* Ashiok's Erasure
* Atris, Oracle of Half-Truths
* Blood Aspirant
* Brine Giant
* Callaphe, Beloved of the Sea
* Careless Celebrant
* Chainweb Aracnir
* Cling to Dust
* Dalakos, Crafter of Wonders
* Dawn Evangel
* Devourer of Memory
* Drag to the Underworld
* Dreamshaper Shaman
* Dryad of Ilysian Grove
* Eat to Extinction
* Eidolon of Obstruction
* Enigmatic Incarnation
* Erebos's Intervention
* Erebos, Bleak-Hearted
* Escape Velocity
* Eutropia the Twice-Favored
* Fateful End
* Final Death
* Gallia of the Endless Dance
* Glimpse of Freedom
* Haktos the Unscarred
* Heliod, Sun-Crowned
* Hero of the Pride
* Ichthyomorphosis
* Inspire Awe
* Kiora Bests the Sea God
* Klothys, God of Destiny
* Kunoros, Hound of Athreos
* Mantle of the Wolf
* Mire Triton
* Nadir Kraken
* Naiad of Hidden Coves
* Nessian Boar
* Nylea's Intervention
* Nylea, Keen-Eyed
* Nyx Herald
* Nyx Lotus
* Omen of the Forge
* Omen of the Sea
* Omen of the Sun
* One with the Stars
* Oread of Mountain's Blaze
* Ox of Agonas
* Pharika's Spawn
* Phoenix of Ash
* Pious Wayfarer
* Polukranos, Unchained
* Purphoros's Intervention
* Purphoros, Bronze-Blooded
* Renata, Called to the Hunt
* Reverent Hoplite
* Rise to Glory
* Scavenging Harpy
* Sea God's Scorn
* Setessan Petitioner
* Shimmerwing Chimera
* Shoal Kraken
* Siona, Captain of the Pyleas
* Soul-Guide Lantern
* Stinging Lionfish
* Storm's Wrath
* Sweet Oblivion
* Taranika, Akroan Veteran
* Tectonic Giant
* Thassa's Oracle
* Thassa, Deep-Dwelling
* The Binding of the Titans
* The Birth of Meletis
* The First Iroan Games
* The Triumph of Anax
* Thirst for Meaning
* Thryx, the Sudden Storm
* Towering-Wave Mystic
* Treacherous Blessing
* Tymaret Calls the Dead
* Tymaret, Chosen from Death
* Underworld Breach
* Vexing Gull
* Warden of the Chained
* Wavebreak Hippocamp
* Whirlwind Denial
* Woe Strider