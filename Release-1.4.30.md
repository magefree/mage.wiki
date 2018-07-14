# Release 1.4.30V7 (2018-07-14)

## NEW FEATURES

 * Full M19 implementation
 * Added MTGO Vintage Cube June 2018 to config.xml

### Deck editor

 * New Mana Distribution graphic display in the 'M' Button (the 'Mana Analyser') in Deck Editor

### Gameplay

  * Fixed the constant dialog boxes of 'Choose replacement effect to resolve first' which occurred when two of your replacement effects were identical (such as controlling two Mana Reflections)
  * Allow activating equip ability.

## FIXES

### User interface (UI)
 * Add info about image download sources and modes

### Images

 * Fixed svg symbols download from scryfall (#5135);
 * Fixed card numbers (wrong images download from scryfall) in 2 old sets:
   * POR - Portal;
   * P02 - Portal Second Age.
 * Added localized card images download from scryfall source

### SET FIXES
 * Fix M19 - Basic lands vs Taplands now generated with the proper odds for packs
 * Fix 1 on 1 Brawl life total

### CARD FIXES

 * Fix power/toughness for Dark-Dweller Oracle
 * Fix Ajani Adversary of Tyrants +1
 * Fix Ajani, Adversary of Tyrants emblem not triggering (fixes #5115)
 * Fix Alpine Moon causing a rollback
 * Fix Archon of Valor's Reach not working for Planeswalkers
 * Fix Area of Influence
 * Fix Brine Shaman
 * Fix Chaos Wand
 * Fix Council's Judgment choice ambiguity
 * Fix Departed Deckand p/t
 * Fix Fell Specter not having power or toughness (fixes #5052)
 * Fix Heat Stroke
 * Fix Jace, the Living Guildpact not having a third ability
 * Fix Mindblade Render not triggering
 * Fix Nightmare's Thirst giving +X/+X instead of -X/-X (fixes #5050)


 * Fix Novice Knight not working correctly
 * Fix One with the Machine counting all permanents and not just artifacts
 * Fix Order of Succession
 * Fix Preeminent Captain putting creatures into play untapped
 * Fix Riftsweeper issue
 * Fix Rite of Belzenlok token not damaging its controller
 * Fix Rowan Kenrith emblem not triggering (fixes #5109)
 * Fix Runic Armasaur triggering off of your abilities
 * Fix Rush of Knowledge counting all permanents (fixes #5069)
 * Fix Sages of the Anima moving cards to battlefield rather than hand (fixes #5080)
 * Fix Sarkhan Fireblood's loyalty costs
 * Fix Sarkhan's Unsealing second ability
 * Fix Skyrider Patrol confirmation text
 * Fix Talons of Wildwood giving +2/+2 instead of +1/+1
 * Fix Tezzeret, Artifice Master emblem not triggering
 * Fix The Eldest Reborn
 * Fix Vaevictis Asmadi, the Dire's triggered ability triggering incorrectly and not properly forcing sacrifice
 * Fix Vivien Reid's second ability cost
 * Fix Vivien of the Arkbow's second ability
 * Fix Young Pyromancer text
 * Fix card numbers in P02 - Portal Second Age (#4628)
 * Fix card numbers in POR - Portal (#4628)
 * Fix dual lands generation in the Core Set 2019 boosters
 * Fix equip and fortify abilities
 * Fix reflexive triggers triggering more than once
 * Fix some his or her to their
 * Fix svg symbols download from scryfall (#5135);
 * Fix that MaxCardNumberInBooster filter is applied incorrectly and only part of the commons is used for booster generation in the Core Set 2019, Dragon's Maze and Fate Reforged sets
 * Fix wrong P/T values of Aegis of the Heavens.
 * Fix Herald of Faith (life gain from 1 to 2)
 * Fix Revitalize life gaining, 3 instead of 4.
 * Fix Sinbirds Invocation - use standard method card card moving.
 * Fix The Ur-Dragon - Reworked triggered ability.
 * Fix to ungendered wording
 * Fix Dragon Egg's subtypes
 * Fix Legacy banlist (https://magic.wizards.com/en/articles/archive/news/july-2-2018-banned-restricted-update-2018-07-02)
 * Fix Steamflogger Boss's text, Fix its filter
 * Fix how Standard and Brawl share legality
 * Fix isActivePlayer where possible, some minor text fixes
 * Performance fix - ManaOptions #5023
 * Performance fix - Some rework/fixes/optimizations of calculation of available mana.

## ADDED CARDS

* Aether Web in Time Spiral
* Aetherflame Wall in Time Spiral
* Aetherplasm in Guildpact
* Azorius Ploy in Dissension
* Balduvian Fallen in Coldsnap
* Booby Trap in Tempest
* Burn the Impure in Mirrodin Besieged
* Conjurer's Ban in Guildpact
* Cover of Winter in Coldsnap
* Cyclopean Giant in Time Spiral
* Dichotomancy in Planar Chaos
* Fertile Imagination in Dissension
* Flash Foliage in Dissension
* Giant Albatross in Homelands
* Giant Oyster in Time Spiral "Timeshifted"
* Gift of Growth in Dominaria
* Ivory Gargoyle in Masters Edition II
* Joven's Ferrets in Masters Edition II
* Keeper of the Beasts in Exodus
* Metamorphic Alteration in Core Set 2019
* Molten Firebird in Planar Chaos
* Muse Vessel in Dissension
* Nettling Curse in Dissension
* Nightcreep in Dissension
* Orcish Mine in Homelands
* Plated Pegasus in Time Spiral
* Predatory Focus in Guildpact
* Premature Burial in Time Spiral
* Rakdos Augermage in Dissension
* Rakdos Riteknife in Dissension
* Sea Troll in Homelands
* Serra Inquisitors in Homelands
* Shape of the Wiitigo in Coldsnap
* Street Savvy in Dissension
* Swift Silence in Dissension
* Thick-Skinned Goblin
* Thought Dissector in Darksteel
* Throne of Geth in Scars of Mirrodin
* Truth Or Tale
* Vigean Intuition in Dissension
* Word of Command in Unlimited Edition
* Wreath of Geists in Innistrad

# Release 1.4.30V6 (2018-06-24)

## NEW FEATURES

### Images

 * Added localized card images download from [scryfall](https://scryfall.com/) source;
 * Added custom download mode for list of images (example: [#5029](https://github.com/magefree/mage/issues/5029));

## FIXES

### User interface (UI)

 * Improved images download dialog with more info about sources and modes;

### Other

* Some rework/fixes/optimizations of calculation of available mana.

### CARD FIXES

* Sunbirds Invocation - use standard method card card moving (could cause exceptions).
* The Ur-Dragon - Reworked triggered ability (could cause exceptions).

## ADDED CARDS

* Aegis of the Heavens in Core Set 2019
* Aether Tunnel in Core Set 2019
* Aethershield Artificer in Core Set 2019
* Arcane Encyclopedia in Core Set 2019
* Delirium in Mirage
* Detection Tower in Core Set 2019
* Doublecast in Core Set 2019
* Druid of Horns in Core Set 2019
* Dwarven Sea Clan in Homelands
* Fraying Omnipotence in Core Set 2019
* Gallant Cavalry in Core Set 2019
* Greenwood Sentinel in Core Set 2019
* Grim Feast in Mirage
* Heart Wolf in Homelands
* Hired Blade in Core Set 2019
* Inferno Hellion in Core Set 2019
* Mirror Golem in Mirrodin
* Mourner's Shield in Mirrodin
* Neurok Transmuter in Darksteel
* Prophecy in Homelands
* Psychic Corrosion in Core Set 2019
* Ravenous Harpy in Core Set 2019
* Rhox Oracle in Core Set 2019
* Rysorian Badger in Homelands
* Suncleanser in Core Set 2019
* Talons of Wildwood in Core Set 2019
* Tezzeret Artifice Master
* Thorn Lieutenant in Core Set 2019
* Transmogrifying Wand in Core Set 2019
* Vampire Neonate in Core Set 2019

# Release 1.4.30V5 (2018-06-21)

## NEW FEATURES

### Gameplay
 * Added new game cube "MTGO Vintage Cube June 2018";

### Cards
 * Added new set "Core Set 2019";
 * Added new set "Commander Anthology Volume II";

## FIXES

### Other

* Fixed a problem that tapped for mana event was sent twice (fixes problem of 2 created spirits for Forbidden Orchard).
* Fixed some problems with available mana calculation.

### CARD FIXES

* Gorm the Great -  Fixed Gorm requiring a blocker from another player if both players are attacked at once and the first player can't fulfill the block requirement (#5025)
* Reyhan, Last of the Abzan - Fixed that the triggered ability did not only work for controlled creatures.
* Topple - Fixed filter handling that modified staticFilters.
* Some exceptions that could happen for various cards.

## ADDED CARDS

*	Abnormal Endurance in Core Set 2019
*	Aerial Engineer in Core Set 2019
*	Aggressive Mammoth in Core Set 2019
*	Ajani Adversary of Tyrants
*	Ajani Wise Counselor
*	Ajani's Influence in Core Set 2019
*	Ajani's Last Stand in Core Set 2019
*	Ajani's Welcome in Core Set 2019
*	Alpine Moon in Core Set 2019
*	Amulet of Safekeeping in Core Set 2019
*	Angel of the Dawn in Core Set 2019
*	Arcades the Strategist
*	Arisen Gorgon in Core Set 2019
*	Aven Wind Mage in Core Set 2019
*	Aviation Pioneer in Core Set 2019
*	Barbarian Bully in Judgment
*	Barishi in Weatherlight
*	Blood Divination in Core Set 2019
*	Bogstomper in Core Set 2019
*	Bone Dragon in Core Set 2019
*	Brawl Bash Ogre
*	Bristling Boar in Core Set 2019
*	Cavalry Drillmaster in Core Set 2019
*	Chaos Wand in Core Set 2019
*	Chromium the Mutable
*	Cleansing Nova in Core Set 2019
*	Colossal Majesty in Core Set 2019
*	Commando Raid in Onslaught
*	Court Cleric in Core Set 2019
*	Dark Dweller Oracle
*	Declare Dominance in Core Set 2019
*	Demanding Dragon in Core Set 2019
*	Demon of Catastrophes in Core Set 2019
*	Departed Deckhand in Core Set 2019
*	Desecrated Tomb in Core Set 2019
*	Diamond Mare in Core Set 2019
*	Dismissive Pyromancer in Core Set 2019
*	Draconic Disciple in Core Set 2019
*	Dragon's Hoard in Core Set 2019
*	Dryad Greenseeker in Core Set 2019
*	Elvish Clancaller in Core Set 2019
*	Elvish Rejuvenator in Core Set 2019
*	Epicure of Blood in Core Set 2019
*	Essence Leak in Invasion
*	Exclusion Mage in Core Set 2019
*	Fell Specter in Core Set 2019
*	Fiery Finish in Core Set 2019
*	Fountain of Renewal in Core Set 2019
*	Gearsmith Guardian in Core Set 2019
*	Ghastbark Twins in Core Set 2019
*	Gigantosaurus in Core Set 2019
*	Goblin Trashmaster in Core Set 2019
*	Goreclaw Terror of Qal Sisma
*	Gravewaker in Core Set 2019
*	Graveyard Marshal in Core Set 2019
*	Havoc Devils in Core Set 2019
*	Herald of Faith in Core Set 2019
*	Heroic Reinforcements in Core Set 2019
*	Hieromancer's Cage in Core Set 2019
*	Hungering Hydra in Core Set 2019
*	Infernal Reckoning in Core Set 2019
*	Isareth the Awakener in Core Set 2019
*	Isolate in Core Set 2019
*	Kargan Dragonrider in Core Set 2019
*	Lathliss Dragon Queen
*	Lena Selfless Champion
*	Leonin Vanguard in Core Set 2019
*	Leonin Warleader in Core Set 2019
*	Lich's Caress in Core Set 2019
*	Lightning Mare in Core Set 2019
*	Liliana the Necromancer
*	Liliana Untouched By Death
*	Liliana's Contract in Core Set 2019
*	Liliana's Spoils in Core Set 2019
*	Loafing Giant in Invasion
*	Lure of Prey in Mirage
*	Marauder's Axe in Core Set 2019
*	Meteor Golem in Core Set 2019
*	Militia Bugler in Core Set 2019
*	Mirror Image in Core Set 2019
*	Mistcaller in Core Set 2019
*	Mystic Archaeologist in Core Set 2019
*	Nexus of Fate in Core Set 2019
*	Nicol Bolas the Arisen
*	Nicol Bolas the Ravager
*	Nightmare's Thirst in Core Set 2019
*	Novice Knight in Core Set 2019
*	One With the Machine
*	Open the Graves in Core Set 2019
*	Palladia Mors the Ruiner
*	Patient Rebuilding in Core Set 2019
*	Pillar Tombs of Aku in Visions
*	Plague Mare in Core Set 2019
*	Pledge of Loyalty in Invasion
*	Poison Tip Archer
*	Prodigious Growth in Core Set 2019
*	Psychic Symbiont in Core Set 2019
*	Regal Bloodlord in Core Set 2019
*	Remorseful Cleric in Core Set 2019
*	Resplendent Angel in Core Set 2019
*	Riddlemaster Sphinx in Core Set 2019
*	Root Snare in Core Set 2019
*	Runic Armasaur in Core Set 2019
*	Sai Master Thopterist
*	Samite Alchemist in Homelands
*	Saproling Infestation in Invasion
*	Sarkhan Dragonsoul
*	Sarkhan Fireblood
*	Sarkhan's Dragonfire in Core Set 2019
*	Sarkhan's Unsealing in Core Set 2019
*	Sarkhan's Whelp in Core Set 2019
*	Satyr Enchanter in Core Set 2019
*	Searing Rays in Invasion
*	Serra's Guardian in Core Set 2019
*	Shield Mare in Core Set 2019
*	Siegebreaker Giant in Core Set 2019
*	Sigiled Sword of Valeron in Core Set 2019
*	Silverbeak Griffin in Core Set 2019
*	Skalla Wolf in Core Set 2019
*	Skeleton Archer in Core Set 2019
*	Skilled Animator in Core Set 2019
*	Skyrider Patrol in Core Set 2019
*	Sparktongue Dragon in Core Set 2019
*	Spit Flame in Core Set 2019
*	Star Crowned Stag
*	Stitcher's Supplier in Core Set 2019
*	Stormscale Anarch in Dissension
*	Strangling Spores in Core Set 2019
*	Supreme Phantom in Core Set 2019
*	Surge Mare in Core Set 2019
*	Suspicious Bookcase in Core Set 2019
*	Take Vengeance in Core Set 2019
*	Tezzeret Cruel Machinist
*	Tezzeret's Gatebreaker in Core Set 2019
*	Tezzeret's Strider in Core Set 2019
*	Thud in Core Set 2019
*	Two Headed Zombie
*	Ursine Champion in Core Set 2019
*	Vaevictis Asmadi the Dire
*	Valiant Knight in Core Set 2019
*	Vampire Sovereign in Core Set 2019
*	Viashino Pyromancer in Core Set 2019
*	Vigilant Baloth in Core Set 2019
*	Vine Mare in Core Set 2019
*	Vivien of the Arkbow in Core Set 2019
*	Vivien Reid in Core Set 2019
*	Vivien's Invocation in Core Set 2019
*	Vivien's Jaguar in Core Set 2019
*	Volley Veteran in Core Set 2019

# Release 1.4.30V4 (2018-06-10)

## FIXES

### User interface (UI)

* Updated the default US server link.

### Other

* Fixed that commanders of players were not removed if a player left a game. 
* Fixed a problem that continuous effects of objects of players that left the game were not removed immediately.
* Fixed implementation of triggered abilities that target based on a damaged player.

### SET FIXES

* Elvish Visionary - Fixed rarity for Duel Decks: Nissa vs. Ob Nixilis.

### CARD FIXES

* Board the Weatherlight - Fixed that the cards left were not returned in random order.
* Frenetic Sliver -Fixed its ability causing coin flips when its source isn't on the battlefield.
* Pir's Whim - Fixed a bug that prevented it from working correctly.
* Sasaya's Essence - Fixed not correctly working mana production. 
* Virtuss Maneuver - Fixed a bug that prevented it from working correctly.

## ADDED CARDS

* Aggressive Instinct in Global Series: Jiang Yanggu & Mu Yanling
* Ancestor Dragon in Global Series: Jiang Yanggu & Mu Yanling
* Armored Whirl Turtle in Global Series: Jiang Yanggu & Mu Yanling
* Bogardan Phoenix in Visions
* Breath of Fire in Global Series: Jiang Yanggu & Mu Yanling
* Cleansing Screech in Global Series: Jiang Yanggu & Mu Yanling
* Colorful Feiyi Sparrow in Global Series: Jiang Yanggu & Mu Yanling
* Confidence From Strength
* Dragon's Presence in Global Series: Jiang Yanggu & Mu Yanling
* Drown In Shapelessness
* Earth Origin Yak
* Earthshaking Si in Global Series: Jiang Yanggu & Mu Yanling
* Extravagant Spirit in Mercadian Masques
* Feiyi Snake in Global Series: Jiang Yanggu & Mu Yanling
* Ferocious Zheng in Global Series: Jiang Yanggu & Mu Yanling
* Fire Omen Crane
* Hardened Scale Armor
* Heavenly Qilin in Global Series: Jiang Yanggu & Mu Yanling
* Journey for the Elixir in Global Series: Jiang Yanggu & Mu Yanling
* Leopard Spotted Jiao
* Marble Priest in Legends
* Moon Eating Dog
* Nine Tail White Fox
* Purple Crystal Crab
* Qilin's Blessing in Global Series: Jiang Yanggu & Mu Yanling
* Reckless Pangolin in Global Series: Jiang Yanggu & Mu Yanling
* Rhythmic Water Vortex in Global Series: Jiang Yanggu & Mu Yanling
* Sacred White Deer in Global Series: Jiang Yanggu & Mu Yanling
* Screeching Phoenix in Global Series: Jiang Yanggu & Mu Yanling
* Stormcloud Spirit in Global Series: Jiang Yanggu & Mu Yanling
* Vivid Flying Fish in Global Series: Jiang Yanggu & Mu Yanling

# Release 1.4.30V3 (2018-06-06)

## FIXES 

### Other

* Fixed some problems with mana effects (e.g. Gemstone Cavern, River of Tears).
* Added some logic to prevent targeting problems (maybe it helps).

### ABILITY FIXES

* Fixed a possible exception of ComboAttack.

### CARD FIXES

* Charmed Griffin - Fixed that the cards did not come under control of the choosing player instead always under control of the controller of Charmed Griffin.
* Driven // Despair - Fixed giving abilities to all permanents and not just creatures.
* Generous Patron - Fixed that it did not trigger.
* Gideon Jura - Fixed a problem of Gideon Jura's +2 ability not forcing to attack the planeswalker.
* Grafted Exoskeleton - Fixed that if it left the battlefield it doesn't sacrifice its creature (fixes #4997).
* Llanowar Scout - Fixed that it did only allowing basic lands (fixes #5011) .
* Undying Flames - Fixed that it did not exiling cards.

## ADDED CARDS

* Apex of Power in Core Set 2019
* Assembly Hall in Mercadian Masques
* Barbed Foliage in Mirage
* Battle Cry in Ice Age
* Bazaar of Wonders in Mirage
* Blizzard in Ice Age
* Brine Seer in Urza's Destiny
* Chameleon Blur in Time Spiral
* Chariot of the Sun in Mirage
* Cinder Crawler in Exodus
* Cinder Seer in Urza's Destiny
* Desperate Research in Invasion
* Dreams of the Dead in Masters Edition II
* Durkwood Tracker in Time Spiral
* Endemic Plague in Onslaught
* Ferocity in Mercadian Masques
* Floodgate in Mirage
* Fungus Elemental in Weatherlight
* Gorm the Great in Battlebond
* Ivy Seer in Urza's Destiny
* Jasmine Seer in Urza's Destiny
* Juju Bubble in Visions
* Krovikan Elementalist in Ice Age
* Megatherium in Mercadian Masques
* Metathran Aerostat in Invasion
* Misers Cage
* Mountain Titan in Ice Age
* Nightshade Seer in Urza's Destiny
* Petrified Wood Kin
* Pyric Salamander in Mirage
* Ravenous Vampire in Mirage
* Salvager of Secrets in Core Set 2019
* Scent of Brine in Urza's Destiny
* Scent of Cinder in Media Inserts
* Scent of Ivy in Urza's Destiny
* Scent of Nightshade in Urza's Destiny
* Shimmering Efreet in Visions
* Skyscanner in Core Set 2019
* Sovereign's Bite in Core Set 2019
* Spiritual Sanctuary in Legends
* Wall of Mist in Core Set 2019
* Well Laid Plans
* Whalebone Glider in Ice Age

# Release 1.4.30V2 (2018-05-31)

## NEW FEATURES

### Gameplay

* Updated Duel Commander banlist.

## FIXES 

### Other

* Fixed effects that use opponents' life loss, including Rakdos, Lord of Riots and Neheb the Eternal.
* Fixed a problem with Dash not giving Haste to the creature beginning with the second use of Dash (fixes #4985).

### SET FIXES

* Fixed some Battlebond rarities.

### CARD FIXES

* Angel of Glory's Rise - Fixed it did not bringing back Humans.
* Chrome Mox - Fixed wrong netMana handling, that produced too much mana.
* Kederekt Parasite- Fixed dealing damage unconditionally.
* Kheru Mind Eater - Fixed that it did reveal the card it exiled (fixes #4974).
* Matter Reshaper - Fixed not working
* Obzedat, Ghost Council - fixed not gaining haste when it comes back.
* Pir, Imaginative Rascal - Fixed counter replacement effects with Doubling Season.
* Sakura-Tribe Scout - Fixed it did only allowing basic lands.
* The Ur-Dragon - fixed only allowing lands to be put into play.
* Time of Ice - Fixed not keeping things tapped.
* Will Kenrith - Fixed first ability duration and second ability not working.


## ADDED CARDS

* Arcane Artisan in Battlebond
* Catalyst Elemental in Core Set 2019
* Combo Attack in Battlebond
* Daybreak Chaplain in Core Set 2019
* Dwarven Priest in Core Set 2019
* Dwindle in Core Set 2019
* Frilled Sea Serpent in Core Set 2019
* Fumble in Battlebond
* Gearsmith Prodigy in Core Set 2019
* Goblin Instigator in Core Set 2019
* Goblin Motivator in Core Set 2019
* Hostile Minotaur in Core Set 2019
* Knight of the Tusk in Core Set 2019
* Knight's Pledge in Core Set 2019
* Loxodon Line Breaker in Core Set 2019
* Onakke Ogre in Core Set 2019
* Revitalize in Core Set 2019
* Rustwing Falcon in Core Set 2019
* Scholar of Stars in Core Set 2019
* Trusty Packbeast in Core Set 2019
* Uncomfortable Chill in Core Set 2019
* Victory Chimes in Battlebond
* Virtus's Maneuver in Battlebond
* Warping Wurm in Mirage

# Release 1.4.30V1 (2018-05-28)

## FIXES

### Other

* Fixed colorless commanders not being able to use a single type of basic land (fixes #4973).
* Fixed implementation of team-controlled effects.
* Updated Adam Styborski's Pauper Cube.

### CARD FIXES

* Corrosive Ooze - Fixed a bug game breaking bug if it is in the deck.
* Muldrotha, the Gravetide - Fixed a problem that the cast usage was checked by player instead by source (fixes #4969).

## ADDED CARDS

* Grothama, All-Devouring in Battlebond
* Khorvath's Fury in Battlebond
* Purging Scythe in Urza's Saga
* Regna's Sanction in Battlebond
* Runed Arch in Ice Age
* Stolen Strategy in Battlebond
* Thrilling Encore in Battlebond

# Release 1.4.30V0 (2018-05-27)

## NEW FEATURES

### Images

 * Fixed card numbers in 16 old sets (added support to download correct images from scryfall)
 * Affected sets: Limited Edition Alpha (LEA), Unlimited Edition (2ED), Arabian Nights (ARN), Antiquities (ATQ), Revised Edition (3ED), Legends (LEG), The Dark (DRK), Fallen Empires (FEM), Ice Age (ICE), Homelands (HML), Mirage (MIR), Visions (VIS), Weatherlight (WTH), Fifth Edition (5ED), Tempest (TMP), Stronghold (STH)

### Gameplay

 * Added new deck types for constructed mode: Old School 93/94 (4 new variations) and Modern without banned cards
 * Planechase should be now available for Tournaments (as well as matches)

### Cards

 * Added tokens from Commander 2017 (C17) and Dominaria (DOM);
 * Added most cards of Battlebond set (242/254) cards .

## FIXES ----------------------------

### User interface (UI)

* Fixed the pre-tournament game lobby window not restoring column widths and order.
* Fixed the pre-tournament game lobby window not restoring the chat divider bar location.
* Under The Hood: Refactored how window dividers, filters, and column widths are saved and restored in general.

### Images

* Fixed viewer's error with tokens not displaying (Mirage and other)
* Fixed some tokens.
* Fixed card numbers in 16 old sets (added support to download correct images from scryfall) - Affected sets: Limited Edition Alpha (LEA), Unlimited Edition (2ED), Arabian Nights (ARN), Antiquities (ATQ), Revised Edition (3ED), Legends (LEG), The Dark (DRK), Fallen Empires (FEM), Ice Age (ICE), Homelands (HML), Mirage (MIR), Visions (VIS), Weatherlight (WTH), Fifth Edition (5ED), Tempest (TMP), Stronghold (STH)

### Deck editor

* Fixed deck import that can't recognize some cards with umlauts in name
* Fixed a bug that the card list could not be sorted by color text

### AI

* Some improvments to the AI's mana handling (conditional or multiple mana producing sources).

### Other

* Fixed a problem with the Wish cards of Judgement set where spell copies are incorrectly exiled with the original spell.
* Fixed NPE in Riptide Replicator and Volrath's Laboratory tokens
* Fixed token ability (id handling) and token cardType (reset was not correctly done) handling (this fixed problems with copying Planeswalker with Helm of the Host).
* Fixed that cast conditions of legendary sorceries were checked correctly if you cast a card owned by another player e.g. from exile (fixes #4921).

### ABILITY FIXES

* Fixed 8 cards with "attached permanent becomes creature" effect that it adds colors instead replace it:
  * Affected cards: Awaken the Ancient, Corrupted Zendikon, Crusher Zendikon, Deep Freeze, Guardian Zendikon, Living Terrain, Vastwood Zendikon, Wind Zendikon;

### CARD FIXES

* Abundance - fixed reaveal handling and log messages (fixes #4892).
* City in a Bottle - fixed that ability doesn't apply for some cards with umlauts in name.
* Corrosive Ooze - Fixed handling of destroying of equipments.
* Dauntless Bodyguard - fixed not giving indestructible.
* Grab The Reins - Fixed Sacrifice bug (fixes #4912).
* Herald's Horn - Correctly reduces chosen type of controlled spells again after wrong change in last release as mentioned multiple times in #4895.
* Hunting Wilds - fixed that it doesn't remove colors from forest on kicked.
* Karplusan Hound - fixed that it did damage everything.
* Lich's Mastery - fixed possible auto-win effects.
* Siren Reaver - Fixed that it doesn't always cost reduce (fixes #4914).
* Starlit Sanctum - Fixed not working activated lose life ability.
* Summon the Pack - fixed that it gives black color to cards.
* Teferi, Hero of Dominaria - fixed its untap trigger.
* Wall of Deceit - fixed not working "Turn face down" ability.
* Woodwraith Corrupter - fixed that it doesn't change target colors.

## ADDED CARDS

*	Anti Magic Aura in Fifth Edition and Legends
*	Archfiend of Despair in Battlebond
*	Archon of Valors Reach in Battlebond
*	Arena Rector in Battlebond
*	Aurora Champion in Battlebond
*	Aven Warcraft in Judgment
*	Azra Bladeseeker in Battlebond
*	Azra Oddsmaker in Battlebond
*	Battlefield Medic in Onslaught
*	Blaring Captain in Battlebond
*	Blaring Recruiter in Battlebond
*	Bloodborn Scoundrels in Battlebond
*	Bountiful Promenade in Battlebond
*	Bramble Sovereign in Battlebond
*	Brightling in Battlebond
*	Bring Down in Battlebond
*	Bull Rush Bruiser in Battlebond
*	Cephalid Snitch in Torment
*	Chakram Retriever in Battlebond
*	Chakram Slinger in Battlebond
*	Charging Binox in Battlebond
*	Cheering Fanatic in Battlebond
*	Clockwork Steed in Masters Edition II
*	Death Mask Duplicant in Darksteel
*	Decorated Champion in Battlebond
*	Defensive Maneuvers in Onslaught
*	Dwarven Lightsmith in Battlebond
*	Electryte in Urza's Saga
*	Enslaved Horror in Mercadian Masques
*	Fan Favorite in Battlebond
*	Flayed Nim in Mirrodin
*	Funeral March in Masters Edition II
*	Game Plan in Battlebond
*	Gang Up in Battlebond
*	Gauntlets of Chaos in Masters Edition III
*	Generous Patron in Battlebond
*	Greater Werewolf in Homelands
*	Grim Reminder in Mirrodin
*	Huddle Up in Battlebond
*	Impetuous Protege in Battlebond
*	Inner Demon in Battlebond
*	Ironclaw Curse in Homelands
*	Jaded Response in Apocalypse
*	Jiang Yanggu in Global Series 1
*	Jubilant Mascot in Battlebond
*	Jungle Wayfinder in Battlebond
*	Khorvath Brightflame in Battlebond
*	Krav the Unredeemed in Battlebond
*	Kyren Archive in Mercadian Masques
*	Last One Standing in Battlebond
*	Lava Field Overlord in Battlebond
*	Ley Weaver in Battlebond
*	Lore Weaver in Battlebond
*	Luxury Suite in Battlebond
*	Magma Hellion in Battlebond
*	Mask of the Mimic in Stronghold
*	Mercadian Atlas in Mercadian Masques
*	Mindblade Render in Battlebond
*	Morphic Pool in Battlebond
*	Mu Yanling in Global Series 1
*	Najeela the Blade Blossom in Battlebond
*	Nihilistic Glee in Dissension
*	Nimbus Champion in Battlebond
*	Okaun, Eye of Chaos in Battlebond
*	Out of Bounds in Battlebond
*	Pir, Imaginative Rascal in Battlebond
*	Pir's Whim in Battlebond
*	Play of the Game in Battlebond
*	Proud Mentor in Battlebond
*	Regna the Redeemer in Battlebond
*	Relic Bind in Legends
*	Rowan Kenrith in Battlebond
*	Rushblade Commander in Battlebond
*	Saltwater Stalwart in Battlebond
*	Sea of Clouds in Battlebond
*	Sentinel Tower in Battlebond
*	Serra Bestiary in Masters Edition IV
*	Sickle Dancer in Battlebond
*	Skystreamer in Battlebond
*	Snapping Thragg in Onslaught
*	Soaring Show Off in Battlebond
*	Soulblade Corrupter in Battlebond
*	Soulblade Renewer in Battlebond
*	Spellseeker in Battlebond
*	Spellweaver Duo in Battlebond
*	Spire Garden in Battlebond
*	Stadium Vendors in Battlebond
*	Stunning Reversal in Battlebond
*	Sylvia Brightspear in Battlebond
*	The Crowd Goes Wild in Battlebond
*	Thrasher Brute in Battlebond
*	Together Forever in Battlebond
*	Toothy, Imaginary Friend in Battlebond
*	Vampire Charmseeker in Battlebond
*	Venomous Breath in Mercadian Masques
*	Virtus the Veiled in Battlebond
*	Visions in Legends
*	Wall of Dust in Legends
*	Weight of Spires in Dissension
*	Will Kenrith in Battlebond
*	Zndrsplt, Eye of Wisdom in Battlebond
*	Zndrsplt's Judgment in Battlebond
