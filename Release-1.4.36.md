# Release 1.4.36V3 (2019-06-22)

## New
* Added new draft cube: MTGO Vintage Cube June 2019;

## Other
* Australian Highlander: updated points list (#5845);
* Images: fixed images download from scryfall for cards with special numbers;
* MH1 drafts: fixed that promo Flusterstorm can be founded in MH1 boosters;

### Abilities fixes and improves
* Alternative spell abilities - added support to cast card with modes in commander, awaken, jump-start, spectacle, retrace and surge abilities;
* Commander - fixed that spells with dynamic/X targets doesn't work from command zone (#5852);
* Oathbreaker - fixed that signature spell can moves to graveyard instead forced move to command zone (#5819);
* Kicker ability - added support of X and mana cost interactions like Rosheen Meanderer + Verdeloth the Ancient combo (#3538);
* Flashback ability -- added support of additional cost like flashback with kicker combo (#5389);
* Buyback ability - fixed that it doesn't work after rollbacks (#5835, #5836);
* Pay X abilities - fixed that it spends all available mana pool instead only needed;
* Pay X abilities - added support of interactions with other X effects like Rosheen Meanderer's mana usage for "pay X to prevent";
* Do unless any player pays - fixed that it asks to pay remaining players even after pay;

### Card fixes
* Caged Sun - fixed wrong text;
* Crooked Scales - fixed that card can freeze game;
* Cut the Tethers - fixed that it doesn't return cards to hand;
* Ephemerate - fixed that it returning creatures to the battlefield tapped;
* Hollow Specter - fixed that it doesn't reveal/discard cards on target player disconnects;
* Magnetic Mountain - added AI play support;
* Mudslide - added AI play support;
* Rites of Refusal - added AI play support;
* Rosheen Meanderer - fixed that it can't use mana for "you may pay X" like Flameblast Dragon's effect (#5206);
* Rosheen Meanderer - fixed that mana can be pay for mana cost only instead any cost with X (#3538);
* Rushing River - improved text hints in dialog;
* Seasoned Pyromancer - fixed that it forcing discard of entire hand;
* Soulhunter Rakshasa - fixed that it being able to target planeswalkers;
* Unbound Flourishing - fixed that it can copy spells without X;
* Vicious Offering - improved target message (#4913);


# Hotfix 1.4.36V2 (2019-06-08)

## Other
* Fixed missing banned check in Oathbreaker's decks;


# Hotfix 1.4.36V1 (2019-06-07)

## Other
* Tiny Leaders mode: added support of planeswalkers as commanders;
* Tiny Leaders mode: updated ban list;

## Abilities fixes
* Overload - fixed that some cards was able to cast overload price as instant instead sorcery (Winds of Abandon, Mind Rake, Scale Up);
* Move cards from battlefield - fixed that some abilities can duplicates moving cards (#4655);

## Cards fixes
* Alpine Guide - fixed that it search plains instead mountain;
* Blizzard Strix - fixed that ETB trigger not working;
* Blood Speaker - fixed that it able to search library after sacrificed/countered by another spell (#5833);
* Etchings of the Chosen - fixed that it not allowing a target to be chosen;
* Safe Haven - fixed that it able to return cards after sacrificed/countered by another spell (#5833);
* Scale Up - fixed that creatures doesn't lose types after overload pay, fixed removing abilities;
* Seasoned Pyromancer - fixed that it requiring controller to choose cards in hand when there aren't enough;
* Soulherder - fixed that it doesn't get counters on exile;
* Valiant Changeling - fixed that it counting opponent's creatures;
* Winds of Abandon - fixed not working ability;

# Release 1.4.36V0 (2019-06-06)

## Oathbreaker
* Added new popular game mode: [Oathbreaker](https://weirdcards.org/oathbreaker) (Duel and Multiplayer formats, #5678);
* Added support of 1+1 and 2+2 deck types (commanders + signature spells);

## Modern Horizons and other cards
* Added new set Modern Horizons (MH1) with 255 cards (#5607);
* Added new set M19 Gift Pack (G18) with 5 cards (#5779);
* Full cards list available in [github page](https://github.com/magefree/mage/wiki/Release-1.4.36#new-cards-list);

## Images download improves
* Improved images download from scryfall (now many old and rare sets available to to download);
* Fixed two face card images that it uses wrong image from random set;

## Other improves
* Commander: added support of lands as commander (#5795);
* Deck editor: added support to import decks in MTG: Arena format (*.mtga);

## Other fixes
* UI: improved hand request dialog (users can ask your hand once per game, reset it by re-activate button);
* UI: fixed that snow lands can be added in draft and sealed modes (#5831);

### Card fixes
* Arclight Phoenix - fixed that triggered ability being incorrectly optional (#5808);
* Cagemail - fixed that it incorrectly preventing blocking rather than attacking (#5807);
* Estrid's Invocation - fixed that it being able to copy opposing enchantments;
* Frenzied Fugue - fixed that it accumulated effects instead one trigger;
* Geode Golem - improved work with multiple commanders and lands;
* Orim's Prayer - fixed that it accumulated effects instead one trigger;
* The Wanderer - fixed that it preventing combat damage to its controller (#5804);

### New cards list

#### M19 Gift Pack (5 new cards):
* Angelic Guardian
* Angler Turtle
* Immortal Phoenix
* Rampaging Brontodon
* Vengeant Vampire

#### Modern Horizons (207 new cards):
* Abominable Treefolk
* Alpine Guide
* Amorphous Axe
* Answered Prayers
* Archmage's Charm
* Arcum's Astrolabe
* Aria of Flame
* Astral Drift
* Ayula's Influence
* Ayula, Queen Among Bears
* Azra Smokeshaper
* Bazaar Trademage
* Bellowing Elk
* Birthing Boughs
* Bladeback Sliver
* Blizzard Strix
* Bogardan Dragonheart
* Cave of Temptation
* Changeling Outcast
* Chillerpillar
* Cleaving Sliver
* Cloudshredder Sliver
* Collected Conjuring
* Collector Ouphe
* Conifer Wurm
* Cordial Vampire
* Crashing Footfalls
* Cunning Evasion
* Dead of Winter
* Deep Forest Hermit
* Defile
* Dregscape Sliver
* Echo of Eons
* Endling
* Enduring Sliver
* Ephemerate
* Etchings of the Chosen
* Everdream
* Excavating Anurid
* Eyekite
* Face of Divinity
* Faerie Seer
* Fallen Shinobi
* Farmstead Gleaner
* Feaster of Fools
* Fiery Islet
* First Sliver's Chosen
* First-Sphere Gargantua
* Fists of Flame
* Force of Despair
* Force of Negation
* Force of Rage
* Force of Vigor
* Force of Virtue
* Fountain of Ichor
* Frostwalk Bastion
* Frostwalla
* Generous Gift
* Geomancer's Gambit
* Giver of Runes
* Glacial Revelation
* Gluttonous Slug
* Goatnap
* Goblin Champion
* Goblin Engineer
* Goblin Oriflamme
* Goblin War Party
* Good-Fortune Unicorn
* Graveshifter
* Hall of Heliod's Generosity
* Headless Specter
* Hexdrinker
* Hogaak, Arisen Necropolis
* Hollowhead Sliver
* Ice-Fang Coatl
* Iceberg Cancrix
* Icehide Golem
* Igneous Elemental
* Impostor of the Sixth Pride
* Ingenious Infiltrator
* Irregular Cohort
* Kaya's Guile
* King of the Pride
* Knight of Old Benalia
* Lancer Sliver
* Lavabelly Sliver
* Lesser Masticore
* Lightning Skelemental
* Llanowar Tribe
* Magmatic Sinkhole
* Marit Lage's Slumber
* Martyr's Soul
* Mind Rake
* Mirrodin Besieged
* Mist-Syndicate Naga
* Mob
* Moonblade Shinobi
* Morophon, the Boundless
* Mother Bear
* Mox Tantalite
* Munitions Expert
* Murasa Behemoth
* Nature's Chant
* Ninja of the New Moon
* Nurturing Peatland
* On Thin Ice
* Oneirophage
* Orcish Hellraiser
* Ore-Scale Guardian
* Pashalik Mons
* Phantasmal Form
* Phantom Ninja
* Plague Engineer
* Planebound Accomplice
* Pondering Mage
* Prismatic Vista
* Putrid Goblin
* Pyrophobia
* Quakefoot Cyclops
* Rain of Revelation
* Ranger-Captain of Eos
* Rank Officer
* Ransack the Lab
* Ravenous Giant
* Reap the Past
* Recruit the Worthy
* Reprobation
* Return from Extinction
* Rhox Veteran
* Rime Tender
* Rotwidow Pack
* Ruination Rioter
* Saddled Rimestag
* Sadistic Obsession
* Savage Swipe
* Scale Up
* Scour All Possibilities
* Scrapyard Recombiner
* Scuttling Sliver
* Seasoned Pyromancer
* Segovian Angel
* Settle Beyond Reality
* Shatter Assumptions
* Shenanigans
* Silent Clearing
* Silumgar Scavenger
* Sisay, Weatherlight Captain
* Sling-Gang Lieutenant
* Smiting Helix
* Smoke Shroud
* Soul-Strike Technique
* Soulherder
* Spell Snuff
* Spinehorn Minotaur
* Spiteful Sliver
* Splicer's Skill
* Springbloom Druid
* Stirring Address
* Stream of Thought
* String of Disappearances
* Sunbaked Canyon
* Sword of Sinew and Steel
* Sword of Truth and Justice
* Talisman of Conviction
* Talisman of Creativity
* Talisman of Curiosity
* Talisman of Hierarchy
* Talisman of Resilience
* Tectonic Reformation
* Tempered Sliver
* The First Sliver
* Thornado
* Throatseeker
* Throes of Chaos
* Thundering Djinn
* Treefolk Umbra
* Treetop Ambusher
* Tribute Mage
* Trumpeting Herd
* Trustworthy Scout
* Twin-Silk Spider
* Twisted Reflection
* Umezawa's Charm
* Unbound Flourishing
* Undead Augur
* Universal Automaton
* Unsettled Mariner
* Urza, Lord High Artificer
* Valiant Changeling
* Vengeful Devil
* Venomous Changeling
* Vesperlark
* Viashino Sandsprinter
* Volatile Claws
* Wall of One Thousand Cuts
* Warteye Witch
* Watcher for Tomorrow
* Waterlogged Grove
* Weather the Storm
* Webweaver Changeling
* Windcaller Aven
* Winding Way
* Winds of Abandon
* Winter's Rest
* Wrenn and Six
* Yawgmoth, Thran Physician
* Zhalfirin Decoy