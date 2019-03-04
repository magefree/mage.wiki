# Release 1.4.33V4b (2019-03-04)

## NEW FEATURES

### Cards
* Added first 2 cards from set Modern Horizons (MH1), it's available for modern formats;

## FIXES ----------------------------

### Images
* Chronicles (CHR) - fixed wrong card numbers/images and added 5 missing cards;

### SET FIXES
* Fixed that GS1 set was legal in standard (Global Series: Jiang Yanggu & Mu Yanling);

### CARD FIXES
* Teferi, Hero of Dominaria - fixed broken 3rd ability (#5609);
* Momir - fixed rare error with emblem;

## ADDED CARDS
* Cabal Therapist in Modern Horizons
* Serra the Benevolent in Modern Horizons


# Release 1.4.33V4 (2019-03-01)
1.4.33V4a contains hotfix for broken new tourney dialog;

## NEW FEATURES

### Cards
* Added 2 new cards from old sets (Null Chamber and Peace Talks);

### Images
* Improved symbols download window:
  * fixed that mana symbols don't refresh after download finished (#5592, no more xmage restarts);
  * fixed that window don't close after download finished;

### Performance
* Improved network performance (traffic reduced from lobby by 60%);
* Improved connection performance on new release, no more empty cards on startup;

## FIXES ----------------------------

### AI
* Fixed infinite AI choose if there are not enough different targets, e.g. Biomantic Mastery (#5023);
* Fixed infinite AI choose on invalid targets (#5023);
* Fixed infinite AI choose to cast wrong card with Epic Experiment (#5023);

### Other
* Improved card images loading/drawing (#5587);
* Fixed errors on non escaped symbols in usernames/emails/passwords;

### ABILITY FIXES
* Fixed cards with skip untap optional ability that cause game freezes (#5606);

### CARD FIXES
* Bruna, Light of Alabaster - fixed error (#5599);
* Combustible Gearhulk - fixed that it allows selects who will make choice (#5588);
* Consume the Meek - fixed that damage is regenerated instead not;
* Domri, Chaos Bringer - fixed that it saves +1 mana's trigger for next turns (#5582);
* Endure - fixed error on wrong selection (#5584);
* Expropriate - fixed implementation;
* Goblin Flotilla - fixed text;
* Heroism - fixed error on disconnected player;
* Horn of Plenty - fixed implementation;
* Karador, Ghost Chieftain - fixed that it allows to play creatures like Dryad Arbor from graveyard (#5586);
* Living Death - fixed that it don't moves cards to exile at the same time;
* Nettlevine Blight - fixed that it don't re-attached (#5603);
* Riptide Chronologist - fixed error (#5602);
* Rivals' Duel - fixed implementation;
* Teferi, Hero of Dominaria - fixed error with put on top library ability (#5601);

## ADDED CARDS
* Null Chamber in Mirage
* Peace Talks in Visions


# Release 1.4.33V3 (2019-02-09)

## NEW FEATURES

### Cards
* Added 6 new cards from old sets;
* Added new set Ravnica Allegiance Guild Kits (GK2) with 15 cards;
* Added new set Mythic Edition (MED) with 16 cards;

### User interface (UI)
* Add dynamic hints for cards (#5580):
  * Use text card's popup hint to see it (mouse wheel can switch it between text and image mode);
  * Support for static, value, condition and iconized hints;
  * Auto-hints for restriction effects (can't block, can't attack, etc);
  * Many hints for cards with city blessing, delirium, spectacle, ferocious, lost life, creatures count, gates, etc;

## FIXES ----------------------------

### User interface (UI)
* Fixed missing svg symbols (13, 14 and Q -- download it again from symbols main menu);

### Deck editor
* Fixed sets list update after first time server connects (on new release);
* Fixed mtggoldfish deck format to support split card names (#5518); 

### Viewer
* Fixed sets list update after first time server connects (on new release);

### Other
* Fixed server lags (memory issue for users with low memory);
* Fixed blocker step skips on planeswalker only attacks (#5572);
* Fixed premodern format with missing Exodus set (#5301);
* Fixed missing premodern deck in default server's config (#5301);
* Fixed that choose creature type dialog don't shows custom sets (#5569);

### CARD FIXES
* Accursed Witch - fixed error with transform ability (#5571);
* Curse cards - fixed that it triggers on planeswalker attack only (#5566);
* Field of Souls - fixed wrong text;
* Kess Dissident Mage - fixed error (#5563);
* Polluted Bonds - fixed wrong text;
* Restless Dreams - fixed that it can't return cards (#5577);
* Thousand-Year Storm - fixed multiple copies processing (#5578);
* Wojek Siren - fixed that it boosts 2/0 instead 1/1;

## ADDED CARDS
* Awesome Presence in Alliances
* Benthic Explorers in Masters Edition III
* Diseased Vermin in Alliances
* Fatal Lore in Alliances
* Misfortune in Alliances
* Phantasmal Sphere in Alliances


# Release 1.4.33V2 (2019-02-01)

## NEW FEATURES

### Cards
* Added 16 new cards from old sets;

### User interface (UI)
* Added draft rating info in Card Viewer;
* Added draft rating info in Deck Editor (new column);
* AI bots uses that rating system for drafts (newest sets gets data from http://www.draftaholicsanonymous.com/ , other sets is auto-generated);
* Tables with free seats always shows on top of the games list;

## FIXES ----------------------------

### User interface (UI)
* Fixed wrong icons alignment in main menu with big fonts;

### Other
* Australian Highlander game mode was updated with new points and fixed;

### ABILITY FIXES
* Exile - fixed that phase out permanents can be exiled (#5560);
* Morph ability - fixed error on AI play;

### CARD FIXES
* Benthic Biomancer - fixed that triggered ability being optional;
* Energy Vortex - fixed wrong mana cost;
* Gisela, Blade of Goldnight - fixed that it can prevent damage from unpreventable damage sources (#5554);
* High Alert - fixed that it allows opposing defenders to attack;
* Hurkyl's Recall - fixed implementation;
* Immolation Shaman - fixed that ability can be activated only once;
* Nahin, The Harbinger - fixed error;
* Nivmagus Elemental - fixed that it can't target copied spells (#5440);
* Tasigur, the Golden Fang - fixed that it not working with Silent Gravestone in play;

## ADDED CARDS
* Brine Hag in Legends
* Catacomb Dragon in Mirage
* Chandra, Gremlin Wrangler in Heroes of the Realm
* Energy Vortex in Mirage
* Ether Well in Mirage
* Guiding Spirit in Visions
* Jeweled Torque in Mercadian Masques
* Lava Storm in Weatherlight
* Lost Order of Jarkeld in Masters Edition II
* Malignant Growth in Mirage
* Prismatic Boon in Mirage
* Rats' Feast in Judgment
* Razor Pendulum in Mirage
* Superior Numbers in Mirage
* Venarian Gold in Legends
* Wall of Shadows in Legends

# Release 1.4.33V1c (2019-01-26)

## NEW FEATURES

### Cards
* Added 3 new cards;

### User interface (UI)
* Added free seats colorozing in tables list (green color on free seats to joins);

## FIXES ----------------------------

### User interface (UI)
* Fixed that chat messages history was editable;
* Fixed wrong row selecting and cell hints in tables list;

### Images
* Fixed not working svg symbols download (symbols from main menu);

### Other
* Fixed error/freeze on broken server connection;

### ABILITY FIXES
* Fixed that you can't cast cards from opponent exile zone (#5547, #5546);
* Rules updates to January 2019;

### CARD FIXES
* Drain Life, Soul Burn - rules updates;
* Flagbearer - rules updates;
* Gustha's Scepter - fixed implementation;
* Hostage Taker and other cards - fixed that you can't cast cards from opponent exile zone;
* Imprisoned in the Moon - fixed error;
* Intet, The Dreamer - fixed that it not allow cast without no mana;
* Kess, Dissident Mage - fixed that it was broken;
* Kheru Spellsnatcher - improved with special list for no mana cost cards;
* Minion of the Wastes, Nameless Race - improved implementation;
* Phyrexian Processor - fixed implementation;
* Psychic Surgery - fixed that it putting cards on bottom of library;
* Remembrance - fixed that you can't search after creatures dies (#5549);
* Revenge - fixed that it uses star wars set card data instead RNA;
* Rhythm of the Wild - fixed that it not giving Riot to creatures that weren't cast;

## ADDED CARDS
* Blazing Effigy in Legends
* Infinite Authority in Legends
* Voodoo Doll in Masters Edition III

# Release 1.4.33V1 (2019-01-22)

## NEW FEATURES

### Cards
* Added 9 new cards including Urza, Academy Headmaster;

### User interface (UI)
* Lobby: added game name and seats number columns to tables list;
* Lobby: added cell hints to current and finished tables list, players list;
* Lobby: table selection is no longer reset after refresh;
* Game: improved target select messages for multi-mode cards;

### Gameplay
* Modern banned list updates: added Krark-Clan Ironworks;

## FIXES ----------------------------

### Images
* Improved error messages on download, added auto-cancel on too many errors;

### AI
* Added RNA cards ratings for AI draft;

### Other
* Fixed a problem with commander game restart e.g. from Karn Liberated.

### ABILITY FIXES
* Aftermath - Fixed that aftermath cards were no longer castable from graveyard (fixes #5539).
* Fixed some cards which didn't put things on the bottom in a random order;
* Improved coin flip messages and logs;

### CARD FIXES
* Ajani's Pridemate - Fixed "may" text for latest gatherer updates;
* Angelic Voices - Fixed boost condition not checking only for creature permanents.
* As Foretold - Fixed error on play;
* Bedazzle - Fixed not dealing damage;
* Biomancer's Familiar - Fixed cost reduction affects non-creature abilities;
* Cephalid Pathmage - Fixed that ability not being useable.
* Daretti, Ingenious Iconoclast - Fixed card text;
* Domri, Chaos Bringer - Fixed not triggering emblem;
* Growth-Chamber Guardian - Fixed not triggering when it enters with counters;
* Krark's Thumb - Fixed that it's not working with multiple copies;
* Macabre Mockery - Fixed not forcing sacrifice at end step;
* Parallel Thoughts - Fixed handling of replacement effect (was not optional).
* Plaguecrafter - Fixed sacrifice text;
* Price of Fame - Fixed not receiving cost reduction;
* Regal Behemoth - Fixed error on rollback;
* Silhana Wayfinder - Fixed not putting back cards in a random order;
* Tidehollow Sculler - Fixed error on play;
* Urza's Ajani - Fixed ability targetting issue;
* Vengeful Dreams - Fixed that no target could be selected.
* Xantcha, Sleeper Agent - Fixed error on play;

## ADDED CARDS
* Aggression in Ice Age
* Chaos Lord in Ice Age
* Glyph of Delusion in Legends
* Ichneumon Druid in Legends
* Knowledge Vault in Masters Edition III
* Life Matrix in Legends
* Seraph in Masters Edition
* Urza, Academy Headmaster
* Wiitigo in Masters Edition II

# Release 1.4.33V0 (2019-01-16)

## NEW FEATURES

### Major changes
 * Added full playable Ravnica Allegiance (RNA) set;
 * ~1000 new unique cards (v31 + v32);
 * New images download dialog;
 * Many new features from unreleased 1.4.32V0 version like UMA set, improved draft AI and etc ([read more](https://github.com/magefree/mage/wiki/Release-1.4.32));

### User interface (UI)
 * Improved connection dialog, added new buttons to load BETA server and checks servers online status;
 * Added new images download dialog:
  * new option to download all modern cards;
  * new language selection (no needs to selects it in app's preferences);
  * new re-download mode (no needs to delete zip-files before download from new source or language);
  * new sorted sets list with codes, release dates and full search button;
  * all sets are sorted and have released date info;
  * new language support: Chinese Traditional;
 * Added working popup hints for buttons and cards while user in choose mode (useful for games);
 * Draft logs now compatible with MTGO format and can be viewer by third part like https://magic.flooey.org/ (#5450)
 * Added damage info on re-targeting targets (on copy);

### Images
 * Added tokens download from scryfall source (RNA and RIX, other sets will be later, see #4174);

### Deck editor
 * Added new import format: o8d from [OCTGN platform](http://octgngames.com/mtg/);
 * Added new import format: cod from [Cockatrice](https://github.com/Cockatrice/Cockatrice);

### Gameplay
 * Added "SCG Con Cube 2018 December"
 * Added "MTGO Vintage Cube December 2018"

## FIXES ----------------------------

### User interface (UI)
 * Fixed that users can't watch tournament games;
 * Fixed that card viewer doesn't show emblems/planes on right page;
 * Fixed wrong table selection/open in lobby;

### Other
* Fixed that freeform commander don't ignore banned cards from basic commander;
* Fixed that joke sets was legal in commander games;
* Fixed player target handling of TargetPermanentOrPlayer.java (fixes Shalai + Burning Sun's Avatar #5252 problem).
* Fixed a problem with TapEnchantedEffect that could cause cast exceptions (fixes #5509).

### ABILITY FIXES

* Fixed a problem with variable life costs (e.g. Toxic Deluge) and prevent pay life effects (e.g. Angel of Jubilation) that did not work for those spells.
* Fixed that the becomes land effects of Gaea's Liege and Graceful Antelope did not end when the effect creating source left the battlefield.
* Fixed wrong texts for draw card abilities;
* Fixed wrong re-targeting on copy complex cards;

### CARD FIXES

* Angel of Jubilation - Fixed that the effects of the Angel did not handle the range of affected players correctly.
* As Foretold - Fixed that it don't allow to choose which one to use if he/she has multiple cards in play (#5480)
* Burning-Tree Shaman - Fixed that damage was unpreventable;
* Circle of Affliction - Fixed that the triggered ability was wrongly also applied for damage dealt to other players.
* Drastic Revelation - Fixed that it discard not full hand;
* Glissa the Traitor - Fixed that trigger wasn't optional;
* Grave Betrayal - Fixed that it doesn't work (#5488)
* Harsh Mentor - Fixed that damage was unpreventable;
* Herald's Horn - Fixed that it doesn't check for correct type on upkeep (#5457)
* Immolation Shaman - Fixed that damage was unpreventable;
* Jace, Architect of Thought's - Fixed that the content of the second pile always showed all three cards.
* Kess, Dissident Mage - Fixed that it did not allow split cards from graveyard. Fixed some other problems with the card.
* Lord Windgrace - Fixed tooltip rule text.
* Loreseeker's Stone - Fixed that copies of the card don't increase the cost (#5499);
* Mishra's Self-Replicator - Fixed that ability asked twice for payment;
* Myth Unbound - Fixed the two working abilities(#5347).
* Oath Of Lieges - Fixed that copy of opponent's card don't work, fixed that it can shuffle lib without search;
* Old Fogey - Shortened the generated rule text, so that nothing was cut at the end of the text.
* Pattern Of Rebirth - Fixed that it can shuffle lib without search;
* Rakshasa Vizier - Fixed that it doesn't trigger at all on when using delve cards (#5479)
* Rowan Kenrith - Fixed that emblem doesn't work (#5474)
* Samurai of the Pale Curtain - Fixed that it's not replaces graveyard with exile;
* Scholar of Athreos - Fixed that damage was dealt instead of life loss.
* Simic Manipulator - Fixed that no legal targets for the activated ability (#5460)
* Thief of Sanity - Fixed handling of authorized player for the triggered ability.
* Vedalken Engineer - Fixed a problem that the promt to choose a color was unintended shown if player got priority.
* Much more fixes for new and old cards;

## ADDED CARDS

* Aeromunculus in Ravnica Allegiance
* Aether Tide in Exodus
* Amplifire in Ravnica Allegiance
* Angel of Grace in Ravnica Allegiance
* Angelic Exaltation in Ravnica Allegiance
* Applied Biomancy in Ravnica Allegiance
* Archway Angel in Ravnica Allegiance
* Arrester's Admonition in Ravnica Allegiance
* Arrester's Zeal in Ravnica Allegiance
* Awaken the Erstwhile in Ravnica Allegiance
* Axebane Beast in Ravnica Allegiance
* Azorius Knight-Arbiter in Ravnica Allegiance
* Azorius Locket in Ravnica Allegiance
* Azorius Skyguard in Ravnica Allegiance
* Bankrupt in Blood in Ravnica Allegiance
* Basilica Bell-Haunt in Ravnica Allegiance
* Bedeck // Bedazzle
* Bedevil in Ravnica Allegiance
* Benthic Biomancer in Ravnica Allegiance
* Biogenic Ooze in Ravnica Allegiance
* Biogenic Upgrade in Ravnica Allegiance
* Biomancer's Familiar in Ravnica Allegiance
* Blade Juggler in Ravnica Allegiance
* Bladebrand in Ravnica Allegiance
* Bloodmist Infiltrator in Ravnica Allegiance
* Bolrac-Clan Crusher in Ravnica Allegiance
* Bring to Trial in Ravnica Allegiance
* Burn Bright in Ravnica Allegiance
* Burning-Tree Vandal in Ravnica Allegiance
* Captive Audience in Ravnica Allegiance
* Carnival // Carnage
* Carrion Imp in Ravnica Allegiance
* Catacomb Crocodile in Ravnica Allegiance
* Cavalcade of Calamity in Ravnica Allegiance
* Charging War Boar in Ravnica Allegiance
* Chillbringer in Ravnica Allegiance
* Cindervines in Ravnica Allegiance
* Civic Stalwart in Ravnica Allegiance
* Clamor Shaman in Ravnica Allegiance
* Clan Guildmage in Ravnica Allegiance
* Clear the Mind in Ravnica Allegiance
* Clear the Stage in Ravnica Allegiance
* Cloak of Confusion in Masters Edition II
* Cocoon in Legends
* Code of Constraint in Ravnica Allegiance
* Collision // Colossus
* Combine Guildmage in Ravnica Allegiance
* Consecrate // Consume
* Consign to the Pit in Ravnica Allegiance
* Contempt in Stronghold
* Coral Commando in Ravnica Allegiance
* Cry of the Carnarium in Ravnica Allegiance
* Cult Guildmage in Ravnica Allegiance
* Cunning in Exodus
* Dagger Caster in Ravnica Allegiance
* Dead Revels in Ravnica Allegiance
* Debtors' Transport in Ravnica Allegiance
* Deface in Ravnica Allegiance
* Depose // Deploy
* Deputy of Detention in Ravnica Allegiance
* Dizzying Gaze in Exodus
* Domri's Nodorog in Ravnica Allegiance
* Domri, Chaos Bringer in Ravnica Allegiance
* Domri, City Smasher in Ravnica Allegiance
* Dovin's Acuity in Ravnica Allegiance
* Dovin's Automaton in Ravnica Allegiance
* Dovin's Dismissal in Ravnica Allegiance
* Dovin, Architect of Law in Ravnica Allegiance
* Dovin, Grand Arbiter in Ravnica Allegiance
* Dread Wight in Masters Edition IV
* Drill Bit in Ravnica Allegiance
* Electrodominance in Ravnica Allegiance
* Elite Arrester in Ravnica Allegiance
* Emergency Powers in Ravnica Allegiance
* End-Raze Forerunners in Ravnica Allegiance
* Enraged Ceratok in Ravnica Allegiance
* Errant Minion in Ice Age
* Essence Capture in Ravnica Allegiance
* Ethereal Absolution in Ravnica Allegiance
* Expose to Daylight in Ravnica Allegiance
* Eyes Everywhere in Ravnica Allegiance
* Faerie Duelist in Ravnica Allegiance
* Feint in Legends
* Feral Maaka in Ravnica Allegiance
* Final Payment in Ravnica Allegiance
* Fireblade Artist in Ravnica Allegiance
* Flames of the Raze-Boar in Ravnica Allegiance
* Font of Agonies in Ravnica Allegiance
* Footlight Fiend in Ravnica Allegiance
* Forbidding Spirit in Ravnica Allegiance
* Frenzied Arynx in Ravnica Allegiance
* Freyalise Supplicant in Ice Age
* Freyalise's Winds in Masters Edition III
* Frilled Mystic in Ravnica Allegiance
* Fyndhorn Druid in Alliances
* Galloping Lizrog in Ravnica Allegiance
* Gargantuan Gorilla in Masters Edition
* Gate Colossus in Ravnica Allegiance
* Gatebreaker Ram in Ravnica Allegiance
* Gates Ablaze in Ravnica Allegiance
* Gateway Sneak in Ravnica Allegiance
* Gaze of Pain in Ice Age
* Get the Point in Ravnica Allegiance
* Ghor-Clan Wrecker in Ravnica Allegiance
* Giant Slug in Legends
* Glaciers in Ice Age
* Glass of the Guildpact in Ravnica Allegiance
* Glyph of Reincarnation in Legends
* Goblin Gathering in Ravnica Allegiance
* Grasping Thrull in Ravnica Allegiance
* Gravel-Hide Goblin in Ravnica Allegiance
* Grollub in Exodus
* Grotesque Demise in Ravnica Allegiance
* Growth Spiral in Ravnica Allegiance
* Growth-Chamber Guardian in Ravnica Allegiance
* Gruul Beastmaster in Ravnica Allegiance
* Gruul Locket in Ravnica Allegiance
* Gruul Spellbreaker in Ravnica Allegiance
* Guardian Project in Ravnica Allegiance
* Gustha's Scepter in Masters Edition II
* Gutterbones in Ravnica Allegiance
* Gyre Engineer in Ravnica Allegiance
* Haazda Officer in Ravnica Allegiance
* Hackrobat in Ravnica Allegiance
* Hero of Precinct One in Ravnica Allegiance
* Hidden Retreat in Stronghold
* High Alert in Ravnica Allegiance
* Homicidal Brute Watcher
* Humongulus in Ravnica Allegiance
* Hydroid Krasis in Ravnica Allegiance
* Ill-Gotten Inheritance in Ravnica Allegiance
* Illusionary Presence in Ice Age
* Illusionary Terrain in Ice Age
* Immolation Shaman in Ravnica Allegiance
* Impassioned Orator in Ravnica Allegiance
* Imperious Oligarch in Ravnica Allegiance
* Incubation // Incongruity
* Incubation Druid in Ravnica Allegiance
* Judith, the Scourge Diva in Ravnica Allegiance
* Justiciar's Portal in Ravnica Allegiance
* Kaya's Wrath in Ravnica Allegiance
* Kaya, Orzhov Usurper in Ravnica Allegiance
* Keeper of the Flame in Exodus
* Knight of Sorrows in Ravnica Allegiance
* Knight of the Last Breath in Ravnica Allegiance
* Krovikan Vampire in Masters Edition II
* Lavinia, Azorius Renegade in Ravnica Allegiance
* Lawmage's Binding in Ravnica Allegiance
* Lesser Werewolf in Masters Edition III
* Light Up the Stage in Ravnica Allegiance
* Lim-Dul's Cohort in Masters Edition IV
* Limited Resources in Exodus
* Lumbering Battlement in Ravnica Allegiance
* Macabre Mockery in Ravnica Allegiance
* Mass Manipulation in Ravnica Allegiance
* Mesmerizing Benthid in Ravnica Allegiance
* Mind Maggots in Exodus
* Mind Whip in Ice Age
* Ministrant of Obligation in Ravnica Allegiance
* Mirror March in Ravnica Allegiance
* Mogg Bombers in Stronghold
* Monstrous Hound in Exodus
* Musician in Masters Edition II
* Nikya of the Old Ways in Ravnica Allegiance
* Noxious Groodion in Ravnica Allegiance
* Oath of Lim-Dul in Ice Age
* Open the Gates in Ravnica Allegiance
* Orzhov Enforcer in Ravnica Allegiance
* Orzhov Locket in Ravnica Allegiance
* Orzhov Racketeers in Ravnica Allegiance
* Paroxysm in Exodus
* Persistent Petitioners in Ravnica Allegiance
* Pestilent Spirit in Ravnica Allegiance
* Phantasmal Mount in Masters Edition II
* Phyrexian Portal in Masters Edition II
* Pitiless Pontiff in Ravnica Allegiance
* Plague Wight in Ravnica Allegiance
* Plaza of Harmony in Ravnica Allegiance
* Precognitive Perception in Ravnica Allegiance
* Priest of Forgotten Gods in Ravnica Allegiance
* Prime Speaker Vannifar in Ravnica Allegiance
* Prowling Caracal in Ravnica Allegiance
* Prying Eyes in Ravnica Allegiance
* Pteramander in Ravnica Allegiance
* Puppet Master in Legends
* Quench in Ravnica Allegiance
* Rafter Demon in Ravnica Allegiance
* Ragefire in Ravnica Allegiance
* Rakdos Firewheeler in Ravnica Allegiance
* Rakdos Locket in Ravnica Allegiance
* Rakdos Roustabout in Ravnica Allegiance
* Rakdos Trumpeter in Ravnica Allegiance
* Rakdos, the Showstopper in Ravnica Allegiance
* Rally to Battle in Ravnica Allegiance
* Rampage of the Clans in Ravnica Allegiance
* Rampaging Rendhorn in Ravnica Allegiance
* Ransack in Stronghold
* Rapid Fire in Legends
* Ravager Wurm in Ravnica Allegiance
* Rebound in Stronghold
* Regenesis in Ravnica Allegiance
* Repudiate // Replicate
* Resolute Watchdog in Ravnica Allegiance
* Revival // Revenge
* Rhythm of the Wild in Ravnica Allegiance
* Rix Maadi Reveler in Ravnica Allegiance
* Rubble Reading in Ravnica Allegiance
* Rubble Slinger in Ravnica Allegiance
* Rubblebelt Recluse in Ravnica Allegiance
* Rubblebelt Runner in Ravnica Allegiance
* Rumbling Ruin in Ravnica Allegiance
* Sage's Row Savant in Ravnica Allegiance
* Sagittars' Volley in Ravnica Allegiance
* Samite Blessing in Stronghold
* Saruli Caretaker in Ravnica Allegiance
* Sauroform Hybrid in Ravnica Allegiance
* Savage Smash in Ravnica Allegiance
* Scarab of the Unseen in Alliances
* Scorchmark in Ravnica Allegiance
* Screaming Shield in Ravnica Allegiance
* Scuttlegator in Ravnica Allegiance
* Search for Survivors in Prophecy
* Senate Courier in Ravnica Allegiance
* Senate Griffin in Ravnica Allegiance
* Senate Guildmage in Ravnica Allegiance
* Sentinel's Mark in Ravnica Allegiance
* Seraph of the Scales in Ravnica Allegiance
* Sharktocrab in Ravnica Allegiance
* Sheltering Prayers in Prophecy
* Shimmer of Possibility in Ravnica Allegiance
* Silhana Wayfinder in Ravnica Allegiance
* Simic Ascendancy in Ravnica Allegiance
* Simic Locket in Ravnica Allegiance
* Skarrgan Hellkite in Ravnica Allegiance
* Skatewing Spy in Ravnica Allegiance
* Skeleton Scavengers in Stronghold
* Skewer the Critics in Ravnica Allegiance
* Skitter Eel in Ravnica Allegiance
* Sky Tether in Ravnica Allegiance
* Slimebind in Ravnica Allegiance
* Smelt-Ward Ignus in Ravnica Allegiance
* Smothering Tithe in Ravnica Allegiance
* Snow Devil in Ice Age
* Spawn of Mayhem in Ravnica Allegiance
* Spear Spewer in Ravnica Allegiance
* Sphinx of Foresight in Ravnica Allegiance
* Sphinx of New Prahv in Ravnica Allegiance
* Sphinx of the Guildpact in Ravnica Allegiance
* Sphinx's Insight in Ravnica Allegiance
* Spikewheel Acrobat in Ravnica Allegiance
* Spiny Starfish in Masters Edition III
* Spire Mangler in Ravnica Allegiance
* Spirit of the Spires in Ravnica Allegiance
* Splintering Wind in Alliances
* Steeple Creeper in Ravnica Allegiance
* Stench of Evil in Ice Age
* Stony Strength in Ravnica Allegiance
* Storm Elemental in Masters Edition II
* Storm Strike in Ravnica Allegiance
* Summary Judgment in Ravnica Allegiance
* Sunder Shaman in Ravnica Allegiance
* Swirling Torrent in Ravnica Allegiance
* Sworn Defender in Alliances
* Sylvan Brushstrider in Ravnica Allegiance
* Syndicate Guildmage in Ravnica Allegiance
* Syndicate Messenger in Ravnica Allegiance
* Tenth District Veteran in Ravnica Allegiance
* Territorial Boar in Ravnica Allegiance
* Teysa Karlov in Ravnica Allegiance
* The Haunt of Hightower in Ravnica Allegiance
* Theater of Horrors in Ravnica Allegiance
* Thirsting Shade in Ravnica Allegiance
* Thought Collapse in Ravnica Allegiance
* Thrash // Threat
* Tin Street Dodger in Ravnica Allegiance
* Titanic Brawl in Ravnica Allegiance
* Tithe Taker in Ravnica Allegiance
* Tome of the Guildpact in Ravnica Allegiance
* Trollbred Guardian in Ravnica Allegiance
* Twilight Panther in Ravnica Allegiance
* Unbreakable Formation in Ravnica Allegiance
* Undercity Scavenger in Ravnica Allegiance
* Undercity's Embrace in Ravnica Allegiance
* Verity Circle in Ravnica Allegiance
* Vindictive Vampire in Ravnica Allegiance
* Vizkopa Vampire in Ravnica Allegiance
* Volrath's Dungeon in Exodus
* Walking Dream in Stronghold
* Wall of Lost Thoughts in Ravnica Allegiance
* Warrant // Warden
* Watchful Giant in Ravnica Allegiance
* Wilderness Reclamation in Ravnica Allegiance
* Windstorm Drake in Ravnica Allegiance
* Wrecking Beast in Ravnica Allegiance
* Zegana, Utopian Speaker in Ravnica Allegiance
* Zhur-Taa Goblin in Ravnica Allegiance