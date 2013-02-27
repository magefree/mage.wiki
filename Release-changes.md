## Release 1.0.X (not released yet)
[in development](https://github.com/magefree/mage/wiki/Changes-not-yet-released)
## Release 1.0.0 (27.02.2013)
### Fixes
**General**
* Fixed a bug that froze the client if you started to create a new game within 8 seconds after you finished the last game.
* Automatically generated decks use appropriate basic land if the deck is generated from limited sets.
* Conflux set icons will be shown properly now.
* Cards from the 8th and 9th box set edition were removed that interfere the regular cards from 8th and 9th edition.

**Card Editor**
* A new sort mode for piles was added that distincts the color combinations of multicolor cards.

**Game**
* Flipped cards from the Kamigawa cycle are properly displayed now in game.
* The tooltip text of exiled cards is no longer shown behind the card itself in the exile window.
* The tooltip text window is closed now, if the corresponding card under the mouse pointer moves away (e.g. from hand to battlefield).
* Shown target or connection arrows are removed from panel now properly after game ends or you if you switch to another panel/window.
* The display of the hand area is now properly resized and repositioned after changing the size of the mage window.
* The size of the tooltip window will now be increased if the text does not fit in the window using the default size (not working perfect yet).

**AI**
* Minor improvements to the blocking behaviour.
* If the AI has to make a choice it chooses now a random value instead of always the first possible value. 
* AI uses now some logic to choose a useful creature type if it has to choose one.
* AI handles now exiling cards if it's enchanted by Curse of Oblivion.

**Abilities/Effects**
* Fixed a bug with the handling of equipments and aura enchantments staying connected when the "attached to" object that was exiled and returned back to battlefield directly after (e.g. Cloudshift).
* Miracle cards are no longer revealed when the miracle ability is not used.
* Populate on an already populated token works now correct instead of creating a token with zero power and toughness.
* Human players have now to announce the value of X for spells that have a variable mana cost. Therefore cost reduction for X spells will work for human players (support for AI is still missing).
* Devour and Unleash - The replace effect does no longer remove the enter the battlefield event but only modify it.

**Cards**
* Alchemist's Refuge - It no longer allows to cast cards from zones where it's regularly not allowed to 
cast the cards from.
* All Is Dust * Now permanents from all players are destroyed not only the ones from controller of All Is Dust.
* Angel of Serenity - Fixed a bug that the enters the battlefield triggered ability was not resolved if all possible targets were selected. 
* Army of the Damned - Tokens enter the battlefield now tapped.
* Break of Day - Fateful hour condition will now only considered when the spell resolves and not also later in that turn.
* Chemister's Trick - Fixed a bug with overload that affected creature's not forced to attack.
* Conquering Manticore - Added missing flying ability.
* Curse of the Bloody Tome - Triggered ability triggers now in the correct phase.
* Consume Spirit - Gain life effect works now correct.
* Dragon Broodmother - The devour ability of the tokens triggers now also for tokens beyond the first one.
* Due Respect - The replace effect does no longer remove the enter the battlefield event but only modify it.
* Electrolyze - Deals now correctly 2 instead of 3 damages.
* Evil Twin - Fixed a bug that the twin did not get its except ability.
* Feast of Worms - Wrong card number was corrected (leaded to downloading of the wrong image).
* Fiend of the Shadows - Playing the exiled cards checks now for the rules for playing that card (e.g. 
timing restriction).
* Geistcatchers Rig - Its triggered ability works now.
* Greatbow Doyen - Its triggered ability for Archers works now also for creatures with changeling.
* Infinite Reflection - Fixed that the copy effect was applied also to the enchanted creature itself and to token permanents.
* Jace, Architect of Thought - It's first ability triggers now also if an own planeswalker or an ally or its planeswalker is attacked.
* Karn Liberated - The restart the game effect of the third ability does now work with the correct cards (without Sideboard) and game abilities and effects now work after the restart.
* Miran Mettle - Metalcraft condition will now only considered when the spell resolves and not also later in that turn.
* Nissas's Chosen - Its triggered ability applies now only for itself.
* Orb of Dreams - The replace effect does no longer remove the enter the battlefield event but only modify it.
* Primal Clay - Fixed that the P/T of the chosen comes into play type were not applied in the correct layer, leading to wrong results if combined with other layered effects.
* Prophetic Prism - Fixed mana ability.
* Reflecting Pool - Fixed the mana ability.
* Restoration Angel - AI uses now the enters the battlefield ability correct.
* Somberwald Sage - Gives now 3 mana of one color and game won't be locked anymore if used. 
* Serra Avenger - Corrected redundant tooltip text and restriction effect implementation.
* Torpor Orb - Enters the battlefield triggered abilities for creatures are correctly suppressed now.
* Tragic Slip - Morbid condition will now only considered when the spell resolves and not also later in that turn.
* Tomb Hex - Landfall condition will now only considered when the spell resolves and not also later in that turn.
* Urabrask the Hidden - The replace effect does no longer remove the enter the battlefield event but only modify it.
* Vampire Hexmage - Counters are removed correctly now.
* Volrath's Stronghold - A bug was fixed that led to a ClassCastException.
* Yeva, Natures Herald - It no longer allows to cast cards from zones where it's regulary not allowed to cast the cards from.

### Enhancements
**General**
* Added first parts for supporting a Commander Mode
* The add basic land function from deck editor for sealed or draft tournaments adds now the appropriate basic land for the sets of the selected boosters.
* All Gatecrash cards were added to the card pool.
* Gatecrash and the old Alpha, Beta, Revised and Unlimited sets were added to the set selection.

**Game**
* It's now possible to show the command zone for each player.
* If a player has an emblem, it's shown in the command zone of the player.
* Dialog windows for choices are shown centered now, instead at the left upper corner.
* Player enchants show now which player is enchanted by showing an arrow to the player.
* For multiple at the same time triggering abilities targets are shown in the tooltip text and by arrows.

**Newly supported keywords**
* Battalion, Bloodrush, Cipher, Evolve, Extort

**Example Decks**
* The 5 gatecrash intro pack decks were added.
* The 2 gatecrash event decks were added.
* Decks for standard and modern format from GPs or MTGO.

**New cards (xxx):**
Will be updated.

## Release 0.10.1 (28.12.2012)
### Fixes
**General**
* Also non basic land cards with various art are handled correct now.
* Using another than the default file path for images in the preferences works now.

**Card editor**
* Now no java exception is displayed when no color or no card type is selected for the card filter.

**Game**
* Improved size and position calculation of overlayed textbox when showing big card for the spell/ability on the stack.
* The vertical used area for showing the big card on the right panel was increased.
* The positions of the panel dividers are saved when closing a game and restored for the next game, if the size of the mage frame is unchanged.

**AI**
* Fixed AI freezing the game when it attacks with creatures that have trample 

**Abilities/Effects**
* Flashback - Flashback costs ar reduced now from cost reduction effects (e.g. Goblin Electromancer).
* Populate - Tokens copied with populate were copied with their boosted power/toughness values. Now only the base value is used for the copy.
* Kicker - Improved handling and tooltip texts.
* Multikicker - Improved handling and tooltip texts.
* Ability adding/removing effects - fixed some problemes where such effects were not applied in the correct timestamp order
* Fixed a bug that gained triggered abilities were gained multiple times under certain conditions

**Cards**
* Ad Nauseam - Cards taken from library are revealed now.
* Bear Umbra - Can target now also opponent creatures.
* CentaurOmenreader - Cost reduction effect works now.
* Conquering Manticore - add missing flying.
* Dark Confidant - Card handling corrected.
* Gemstone Mine - Comes into play effect now handled correct.
* Gravecrawler - Casting from graveyard is now only possible when you could cast it regulary.
* Myr Battlesphere - Handling of tapping corrected.
* Pyromancer Ascension - Copy effect corrected.
* Righteous Authority - Abilities are now abilities of the enchantment, P/T boost works correctly now after change of controller.
* Secluded Steppe - Adds now white mana.
* Vanguard's Shield - The number of blockable creatures is increased now (Issue #31).
* Some enchantments and equipments gained abilities to the permanents they are attached to. Now the abilties are handled correct as abilities of the enchantments and equipments (Lure, Heavy Arbalest, Infiltration Lens, Slow Motion, Canopy Cover, Blazing Torch). 

### Enhancements
**Newly supported keywords**
* Buyback
* Convoke
* Devour
* Modular
* Retrace
* Sunburst

**Example Decks**
* Some additional T2 Sample decks.

**New cards (334):**
* EVE: [Cenn's Enlistment](http://magiccards.info/query?q=Cenn's Enlistment); [Flame Jab](http://magiccards.info/query?q=Flame Jab); [Flickerwisp](http://magiccards.info/query?q=Flickerwisp); [Monstrify](http://magiccards.info/query?q=Monstrify); [Oona's Grace](http://magiccards.info/query?q=Oona's Grace); [Raven's Crime](http://magiccards.info/query?q=Raven's Crime); [Savage Conception](http://magiccards.info/query?q=Savage Conception); [Syphon Life](http://magiccards.info/query?q=Syphon Life)
* 10E: [Crucible of Worlds](http://magiccards.info/query?q=Crucible of Worlds); [Goblin Lore](http://magiccards.info/query?q=Goblin Lore); [Regeneration](http://magiccards.info/query?q=Regeneration); [Shatterstorm](http://magiccards.info/query?q=Shatterstorm)
* EXO: [Flowstone Flood](http://magiccards.info/query?q=Flowstone Flood); [Manabond](http://magiccards.info/query?q=Manabond); [Wood Elves](http://magiccards.info/query?q=Wood Elves)
* FEM: [High Tide](http://magiccards.info/query?q=High Tide)
* 5ED: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Disrupting Scepter](http://magiccards.info/query?q=Disrupting Scepter); [Flying Carpet](http://magiccards.info/query?q=Flying Carpet); [Goblin War Drums](http://magiccards.info/query?q=Goblin War Drums); [Imposing Visage](http://magiccards.info/query?q=Imposing Visage); [Regeneration](http://magiccards.info/query?q=Regeneration); [Shatterstorm](http://magiccards.info/query?q=Shatterstorm); [Stasis](http://magiccards.info/query?q=Stasis); [Stream of Life](http://magiccards.info/query?q=Stream of Life); [Wind Spirit](http://magiccards.info/query?q=Wind Spirit)
* MRD: [Chalice of the Void](http://magiccards.info/query?q=Chalice of the Void); [Chrome Mox](http://magiccards.info/query?q=Chrome Mox); [Glimmervoid](http://magiccards.info/query?q=Glimmervoid); [Goblin Charbelcher](http://magiccards.info/query?q=Goblin Charbelcher)
* APC: [AEther Mutation](http://magiccards.info/query?q=AEther Mutation); [Death Mutation](http://magiccards.info/query?q=Death Mutation); [Pernicious Deed](http://magiccards.info/query?q=Pernicious Deed)
* 7ED: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Disrupting Scepter](http://magiccards.info/query?q=Disrupting Scepter); [Ensnaring Bridge](http://magiccards.info/query?q=Ensnaring Bridge); [Flying Carpet](http://magiccards.info/query?q=Flying Carpet); [Goblin War Drums](http://magiccards.info/query?q=Goblin War Drums); [Infernal Contract](http://magiccards.info/query?q=Infernal Contract); [Patagia Golem](http://magiccards.info/query?q=Patagia Golem); [Regeneration](http://magiccards.info/query?q=Regeneration); [Stream of Life](http://magiccards.info/query?q=Stream of Life); [Vernal Bloom](http://magiccards.info/query?q=Vernal Bloom); [Wood Elves](http://magiccards.info/query?q=Wood Elves)
* ICE: [Glacial Chasm](http://magiccards.info/query?q=Glacial Chasm); [Imposing Visage](http://magiccards.info/query?q=Imposing Visage); [Polar Kraken](http://magiccards.info/query?q=Polar Kraken); [Regeneration](http://magiccards.info/query?q=Regeneration); [Tinder Wall](http://magiccards.info/query?q=Tinder Wall); [Wind Spirit](http://magiccards.info/query?q=Wind Spirit); [Zuran Orb](http://magiccards.info/query?q=Zuran Orb)
* ALL: [Elvish Spirit Guide](http://magiccards.info/query?q=Elvish Spirit Guide); [Force of Will](http://magiccards.info/query?q=Force of Will); [Helm of Obedience](http://magiccards.info/query?q=Helm of Obedience)
* 8ED: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Disrupting Scepter](http://magiccards.info/query?q=Disrupting Scepter); [Ensnaring Bridge](http://magiccards.info/query?q=Ensnaring Bridge); [Flying Carpet](http://magiccards.info/query?q=Flying Carpet); [Fodder Cannon](http://magiccards.info/query?q=Fodder Cannon); [Nantuko Disciple](http://magiccards.info/query?q=Nantuko Disciple); [Patagia Golem](http://magiccards.info/query?q=Patagia Golem); [Planar Portal](http://magiccards.info/query?q=Planar Portal); [Plow Under](http://magiccards.info/query?q=Plow Under); [Primeval Force](http://magiccards.info/query?q=Primeval Force); [Regeneration](http://magiccards.info/query?q=Regeneration); [Skull of Orm](http://magiccards.info/query?q=Skull of Orm); [Spitting Spider](http://magiccards.info/query?q=Spitting Spider); [Spreading Algae](http://magiccards.info/query?q=Spreading Algae); [Stream of Life](http://magiccards.info/query?q=Stream of Life); [Two-Headed Dragon](http://magiccards.info/query?q=Two-Headed Dragon); [Vernal Bloom](http://magiccards.info/query?q=Vernal Bloom); [Vine Trellis](http://magiccards.info/query?q=Vine Trellis); [Wood Elves](http://magiccards.info/query?q=Wood Elves)
* ARN: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Flying Carpet](http://magiccards.info/query?q=Flying Carpet); [Kird Ape](http://magiccards.info/query?q=Kird Ape)
* PC2: [Felidar Umbra](http://magiccards.info/query?q=Felidar Umbra); [Gluttonous Slime](http://magiccards.info/query?q=Gluttonous Slime); [Hellkite Hatchling](http://magiccards.info/query?q=Hellkite Hatchling); [Indrik Umbra](http://magiccards.info/query?q=Indrik Umbra); [Mycoloth](http://magiccards.info/query?q=Mycoloth); [Preyseizer Dragon](http://magiccards.info/query?q=Preyseizer Dragon); [Thorn-Thrash Viashino](http://magiccards.info/query?q=Thorn-Thrash Viashino); [Thromok the Insatiable](http://magiccards.info/query?q=Thromok the Insatiable); [Thunder-Thrash Elder](http://magiccards.info/query?q=Thunder-Thrash Elder)
* HOP: [Etched Oracle](http://magiccards.info/query?q=Etched Oracle); [Flamekin Harbinger](http://magiccards.info/query?q=Flamekin Harbinger); [Pentad Prism](http://magiccards.info/query?q=Pentad Prism); [Suntouched Myr](http://magiccards.info/query?q=Suntouched Myr); [Whiplash Trap](http://magiccards.info/query?q=Whiplash Trap)
* 9ED: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Disrupting Scepter](http://magiccards.info/query?q=Disrupting Scepter); [Kird Ape](http://magiccards.info/query?q=Kird Ape); [Regeneration](http://magiccards.info/query?q=Regeneration); [Stream of Life](http://magiccards.info/query?q=Stream of Life); [Wood Elves](http://magiccards.info/query?q=Wood Elves)
* 4ED: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Disrupting Scepter](http://magiccards.info/query?q=Disrupting Scepter); [Flying Carpet](http://magiccards.info/query?q=Flying Carpet); [Regeneration](http://magiccards.info/query?q=Regeneration); [Stasis](http://magiccards.info/query?q=Stasis); [Stream of Life](http://magiccards.info/query?q=Stream of Life)
* WWK: [Deathforge Shaman](http://magiccards.info/query?q=Deathforge Shaman); [Death's Shadow](http://magiccards.info/query?q=Death's Shadow); [Feral Contest](http://magiccards.info/query?q=Feral Contest); [Grotag Thrasher](http://magiccards.info/query?q=Grotag Thrasher); [Joraga Warcaller](http://magiccards.info/query?q=Joraga Warcaller); [Omnath, Locus of Mana](http://magiccards.info/query?q=Omnath, Locus of Mana); [Perimeter Captain](http://magiccards.info/query?q=Perimeter Captain); [Quest for the Goblin Lord](http://magiccards.info/query?q=Quest for the Goblin Lord); [Quest for the Nihil Stone](http://magiccards.info/query?q=Quest for the Nihil Stone); [Quest for Ula's Temple](http://magiccards.info/query?q=Quest for Ula's Temple); [Razor Boomerang](http://magiccards.info/query?q=Razor Boomerang); [Refraction Trap](http://magiccards.info/query?q=Refraction Trap); [Ricochet Trap](http://magiccards.info/query?q=Ricochet Trap); [Ruin Ghost](http://magiccards.info/query?q=Ruin Ghost); [Rumbling Aftershocks](http://magiccards.info/query?q=Rumbling Aftershocks); [Scrib Nibblers](http://magiccards.info/query?q=Scrib Nibblers); [Seer's Sundial](http://magiccards.info/query?q=Seer's Sundial); [Shoreline Salvager](http://magiccards.info/query?q=Shoreline Salvager); [Slavering Nulls](http://magiccards.info/query?q=Slavering Nulls); [Slingbow Trap](http://magiccards.info/query?q=Slingbow Trap); [Stone Idol Trap](http://magiccards.info/query?q=Stone Idol Trap); [Summit Apes](http://magiccards.info/query?q=Summit Apes); [Talus Paladin](http://magiccards.info/query?q=Talus Paladin); [Terastodon](http://magiccards.info/query?q=Terastodon); [Thada Adel, Acquisitor](http://magiccards.info/query?q=Thada Adel, Acquisitor); [Tomb Hex](http://magiccards.info/query?q=Tomb Hex); [Tuktuk Scrapper](http://magiccards.info/query?q=Tuktuk Scrapper); [Vastwood Animist](http://magiccards.info/query?q=Vastwood Animist); [Vastwood Zendikon](http://magiccards.info/query?q=Vastwood Zendikon); [Voyager Drake](http://magiccards.info/query?q=Voyager Drake); [Wrexial, the Risen Deep](http://magiccards.info/query?q=Wrexial, the Risen Deep)
* DST: [Arcbound Bruiser](http://magiccards.info/query?q=Arcbound Bruiser); [Arcbound Hybrid](http://magiccards.info/query?q=Arcbound Hybrid); [Arcbound Lancer](http://magiccards.info/query?q=Arcbound Lancer); [Arcbound Overseer](http://magiccards.info/query?q=Arcbound Overseer); [Arcbound Ravager](http://magiccards.info/query?q=Arcbound Ravager); [Arcbound Stinger](http://magiccards.info/query?q=Arcbound Stinger); [Arcbound Worker](http://magiccards.info/query?q=Arcbound Worker); [Leonin Bola](http://magiccards.info/query?q=Leonin Bola); [Reshape](http://magiccards.info/query?q=Reshape)
* PLC: [Saltblast](http://magiccards.info/query?q=Saltblast); [Simian Spirit Guide](http://magiccards.info/query?q=Simian Spirit Guide); [Sunlance](http://magiccards.info/query?q=Sunlance); [Urborg, Tomb of Yawgmoth](http://magiccards.info/query?q=Urborg, Tomb of Yawgmoth); [Voidstone Gargoyle](http://magiccards.info/query?q=Voidstone Gargoyle)
* INV: [Artifact Mutation](http://magiccards.info/query?q=Artifact Mutation); [Aura Mutation](http://magiccards.info/query?q=Aura Mutation); [Planar Portal](http://magiccards.info/query?q=Planar Portal); [Urborg Skeleton](http://magiccards.info/query?q=Urborg Skeleton)
* USG: [Energy Field](http://magiccards.info/query?q=Energy Field); [Exploration](http://magiccards.info/query?q=Exploration); [Rain of Filth](http://magiccards.info/query?q=Rain of Filth); [Spreading Algae](http://magiccards.info/query?q=Spreading Algae); [Time Spiral](http://magiccards.info/query?q=Time Spiral); [Turnabout](http://magiccards.info/query?q=Turnabout); [Vernal Bloom](http://magiccards.info/query?q=Vernal Bloom)
* MIR: [Cursed Totem](http://magiccards.info/query?q=Cursed Totem); [Enlightened Tutor](http://magiccards.info/query?q=Enlightened Tutor); [Infernal Contract](http://magiccards.info/query?q=Infernal Contract); [Mystical Tutor](http://magiccards.info/query?q=Mystical Tutor); [Patagia Golem](http://magiccards.info/query?q=Patagia Golem); [Regeneration](http://magiccards.info/query?q=Regeneration); [Worldly Tutor](http://magiccards.info/query?q=Worldly Tutor)
* VIS: [Elephant Grass](http://magiccards.info/query?q=Elephant Grass)
* LEG: [Karakas](http://magiccards.info/query?q=Karakas); [The Tabernacle at Pendrell Vale](http://magiccards.info/query?q=The Tabernacle at Pendrell Vale)
* FUT: [Intervention Pact](http://magiccards.info/query?q=Intervention Pact); [Kavu Primarch](http://magiccards.info/query?q=Kavu Primarch); [Pact of Negation](http://magiccards.info/query?q=Pact of Negation); [Pact of the Titan](http://magiccards.info/query?q=Pact of the Titan); [Slaughter Pact](http://magiccards.info/query?q=Slaughter Pact); [Street Wraith](http://magiccards.info/query?q=Street Wraith); [Summoner's Pact](http://magiccards.info/query?q=Summoner's Pact)
* LRW: [Caterwauling Boggart](http://magiccards.info/query?q=Caterwauling Boggart); [Flamekin Harbinger](http://magiccards.info/query?q=Flamekin Harbinger); [Gaddock Teeg](http://magiccards.info/query?q=Gaddock Teeg)
* ONS: [Astral Slide](http://magiccards.info/query?q=Astral Slide); [Catapult Master](http://magiccards.info/query?q=Catapult Master); [Chain of Vapor](http://magiccards.info/query?q=Chain of Vapor)
* SOK: [Gnat Miser](http://magiccards.info/query?q=Gnat Miser); [Ideas Unbound](http://magiccards.info/query?q=Ideas Unbound); [Locust Miser](http://magiccards.info/query?q=Locust Miser); [Minamo Scrollkeeper](http://magiccards.info/query?q=Minamo Scrollkeeper); [Trusted Advisor](http://magiccards.info/query?q=Trusted Advisor)
* BOK: [Faithful Squire](http://magiccards.info/query?q=Faithful Squire); [Jetting Glasskite](http://magiccards.info/query?q=Jetting Glasskite); [Kaijin of the Vanishing Touch](http://magiccards.info/query?q=Kaijin of the Vanishing Touch); [Kira, Great Glass-Spinner](http://magiccards.info/query?q=Kira, Great Glass-Spinner); [Minamo Sightbender](http://magiccards.info/query?q=Minamo Sightbender); [Psychic Spear](http://magiccards.info/query?q=Psychic Spear); [Shimmering Glasskite](http://magiccards.info/query?q=Shimmering Glasskite); [Soratami Mindsweeper](http://magiccards.info/query?q=Soratami Mindsweeper); [Sosuke's Summons](http://magiccards.info/query?q=Sosuke's Summons); [Sway of the Stars](http://magiccards.info/query?q=Sway of the Stars); [Tallowisp](http://magiccards.info/query?q=Tallowisp); [Teardrop Kami](http://magiccards.info/query?q=Teardrop Kami)
* CHK: [Blood Speaker](http://magiccards.info/query?q=Blood Speaker); [Cruel Deceiver](http://magiccards.info/query?q=Cruel Deceiver); [Devouring Greed](http://magiccards.info/query?q=Devouring Greed); [Devouring Rage](http://magiccards.info/query?q=Devouring Rage); [Gutwrencher Oni](http://magiccards.info/query?q=Gutwrencher Oni); [Ragged Veins](http://magiccards.info/query?q=Ragged Veins)
* ARB: [Dragon Broodmother](http://magiccards.info/query?q=Dragon Broodmother); [Gorger Wurm](http://magiccards.info/query?q=Gorger Wurm); [Marrow Chomper](http://magiccards.info/query?q=Marrow Chomper); [Meddling Mage](http://magiccards.info/query?q=Meddling Mage)
* ATQ: [Candelabra of Tawnos](http://magiccards.info/query?q=Candelabra of Tawnos); [Shatterstorm](http://magiccards.info/query?q=Shatterstorm)
* RAV: [Autochthon Wurm](http://magiccards.info/query?q=Autochthon Wurm); [Chord of Calling](http://magiccards.info/query?q=Chord of Calling); [Conclave Equenaut](http://magiccards.info/query?q=Conclave Equenaut); [Conclave Phalanx](http://magiccards.info/query?q=Conclave Phalanx); [Gather Courage](http://magiccards.info/query?q=Gather Courage); [Guardian of Vitu-Ghazi](http://magiccards.info/query?q=Guardian of Vitu-Ghazi); [Overwhelm](http://magiccards.info/query?q=Overwhelm); [Scatter the Seeds](http://magiccards.info/query?q=Scatter the Seeds); [Siege Wurm](http://magiccards.info/query?q=Siege Wurm); [Sundering Vitae](http://magiccards.info/query?q=Sundering Vitae)
* PCY: [Abolish](http://magiccards.info/query?q=Abolish); [Spitting Spider](http://magiccards.info/query?q=Spitting Spider)
* ALA: [Caldera Hellion](http://magiccards.info/query?q=Caldera Hellion); [Mycoloth](http://magiccards.info/query?q=Mycoloth); [Predator Dragon](http://magiccards.info/query?q=Predator Dragon); [Skullmulcher](http://magiccards.info/query?q=Skullmulcher); [Tar Fiend](http://magiccards.info/query?q=Tar Fiend); [Thorn-Thrash Viashino](http://magiccards.info/query?q=Thorn-Thrash Viashino); [Thunder-Thrash Elder](http://magiccards.info/query?q=Thunder-Thrash Elder)
* ZEN: [Archmage Ascension](http://magiccards.info/query?q=Archmage Ascension); [Arrow Volley Trap](http://magiccards.info/query?q=Arrow Volley Trap); [Bala Ged Thief](http://magiccards.info/query?q=Bala Ged Thief); [Baloth Cage Trap](http://magiccards.info/query?q=Baloth Cage Trap); [Bloodchief Ascension](http://magiccards.info/query?q=Bloodchief Ascension); [Eternity Vessel](http://magiccards.info/query?q=Eternity Vessel); [Gomazoa](http://magiccards.info/query?q=Gomazoa); [Hellkite Charger](http://magiccards.info/query?q=Hellkite Charger); [Inferno Trap](http://magiccards.info/query?q=Inferno Trap); [Iona, Shield of Emeria](http://magiccards.info/query?q=Iona, Shield of Emeria); [Kabira Evangel](http://magiccards.info/query?q=Kabira Evangel); [Kalitas, Bloodchief of Ghet](http://magiccards.info/query?q=Kalitas, Bloodchief of Ghet); [Lavaball Trap](http://magiccards.info/query?q=Lavaball Trap); [Lethargy Trap](http://magiccards.info/query?q=Lethargy Trap); [Living Tsunami](http://magiccards.info/query?q=Living Tsunami); [Lorthos, the Tidemaker](http://magiccards.info/query?q=Lorthos, the Tidemaker); [Lullmage Mentor](http://magiccards.info/query?q=Lullmage Mentor); [Luminarch Ascension](http://magiccards.info/query?q=Luminarch Ascension); [Magosi, the Waterveil](http://magiccards.info/query?q=Magosi, the Waterveil); [Needlebite Trap](http://magiccards.info/query?q=Needlebite Trap); [Obsidian Fireheart](http://magiccards.info/query?q=Obsidian Fireheart); [Pitfall Trap](http://magiccards.info/query?q=Pitfall Trap); [Quest for Pure Flame](http://magiccards.info/query?q=Quest for Pure Flame); [Ravenous Trap](http://magiccards.info/query?q=Ravenous Trap); [Relic Crush](http://magiccards.info/query?q=Relic Crush); [Roil Elemental](http://magiccards.info/query?q=Roil Elemental); [Runeflare Trap](http://magiccards.info/query?q=Runeflare Trap); [Shoal Serpent](http://magiccards.info/query?q=Shoal Serpent); [Sphinx of Lost Truths](http://magiccards.info/query?q=Sphinx of Lost Truths); [Tanglesap](http://magiccards.info/query?q=Tanglesap); [Unstable Footing](http://magiccards.info/query?q=Unstable Footing); [Whiplash Trap](http://magiccards.info/query?q=Whiplash Trap); [World Queller](http://magiccards.info/query?q=World Queller)
* WTH: [Doomsday](http://magiccards.info/query?q=Doomsday); [Uktabi Efreet](http://magiccards.info/query?q=Uktabi Efreet)
* DDF: [Abolish](http://magiccards.info/query?q=Abolish); [Catapult Master](http://magiccards.info/query?q=Catapult Master); [Conclave Equenaut](http://magiccards.info/query?q=Conclave Equenaut); [Conclave Phalanx](http://magiccards.info/query?q=Conclave Phalanx); [Saltblast](http://magiccards.info/query?q=Saltblast); [Sunlance](http://magiccards.info/query?q=Sunlance)
* 6ED: [Aladdin's Ring](http://magiccards.info/query?q=Aladdin's Ring); [Cursed Totem](http://magiccards.info/query?q=Cursed Totem); [Disrupting Scepter](http://magiccards.info/query?q=Disrupting Scepter); [Doomsday](http://magiccards.info/query?q=Doomsday); [Enlightened Tutor](http://magiccards.info/query?q=Enlightened Tutor); [Flying Carpet](http://magiccards.info/query?q=Flying Carpet); [Infernal Contract](http://magiccards.info/query?q=Infernal Contract); [Mystical Tutor](http://magiccards.info/query?q=Mystical Tutor); [Patagia Golem](http://magiccards.info/query?q=Patagia Golem); [Regeneration](http://magiccards.info/query?q=Regeneration); [Shatterstorm](http://magiccards.info/query?q=Shatterstorm); [Stream of Life](http://magiccards.info/query?q=Stream of Life); [Wind Spirit](http://magiccards.info/query?q=Wind Spirit); [Worldly Tutor](http://magiccards.info/query?q=Worldly Tutor)
* GPT: [Gruul Nodorog](http://magiccards.info/query?q=Gruul Nodorog)
* DRK: [Maze of Ith](http://magiccards.info/query?q=Maze of Ith); [Skull of Orm](http://magiccards.info/query?q=Skull of Orm)
* MMQ: [Land Grant](http://magiccards.info/query?q=Land Grant); [Two-Headed Dragon](http://magiccards.info/query?q=Two-Headed Dragon); [Vine Trellis](http://magiccards.info/query?q=Vine Trellis)
* CON: [Gluttonous Slime](http://magiccards.info/query?q=Gluttonous Slime); [Hellkite Hatchling](http://magiccards.info/query?q=Hellkite Hatchling); [Voracious Dragon](http://magiccards.info/query?q=Voracious Dragon)
* 5DN: [Baton of Courage](http://magiccards.info/query?q=Baton of Courage); [Clearwater Goblet](http://magiccards.info/query?q=Clearwater Goblet); [Crucible of Worlds](http://magiccards.info/query?q=Crucible of Worlds); [Engineered Explosives](http://magiccards.info/query?q=Engineered Explosives); [Etched Oracle](http://magiccards.info/query?q=Etched Oracle); [Pentad Prism](http://magiccards.info/query?q=Pentad Prism); [Sawtooth Thresher](http://magiccards.info/query?q=Sawtooth Thresher); [Skyreach Manta](http://magiccards.info/query?q=Skyreach Manta); [Suntouched Myr](http://magiccards.info/query?q=Suntouched Myr)
* ODY: [Demoralize](http://magiccards.info/query?q=Demoralize); [Nantuko Disciple](http://magiccards.info/query?q=Nantuko Disciple); [Thought Devourer](http://magiccards.info/query?q=Thought Devourer); [Thought Eater](http://magiccards.info/query?q=Thought Eater); [Thought Nibbler](http://magiccards.info/query?q=Thought Nibbler)
* NMS: [Massacre](http://magiccards.info/query?q=Massacre)
* UDS: [Fodder Cannon](http://magiccards.info/query?q=Fodder Cannon); [Metalworker](http://magiccards.info/query?q=Metalworker); [Plow Under](http://magiccards.info/query?q=Plow Under); [Thran Dynamo](http://magiccards.info/query?q=Thran Dynamo)
* CSP: [Rite of Flame](http://magiccards.info/query?q=Rite of Flame)
* PLS: [Arctic Merfolk](http://magiccards.info/query?q=Arctic Merfolk); [Meddling Mage](http://magiccards.info/query?q=Meddling Mage); [Orim's Chant](http://magiccards.info/query?q=Orim's Chant)
* TSP: [Academy Ruins](http://magiccards.info/query?q=Academy Ruins); [Demonic Collusion](http://magiccards.info/query?q=Demonic Collusion); [Mangara of Corondor](http://magiccards.info/query?q=Mangara of Corondor); [Two-Headed Sliver](http://magiccards.info/query?q=Two-Headed Sliver); [Walk the Aeons](http://magiccards.info/query?q=Walk the Aeons); [Wipe Away](http://magiccards.info/query?q=Wipe Away)
* STH: [Ensnaring Bridge](http://magiccards.info/query?q=Ensnaring Bridge); [Mox Diamond](http://magiccards.info/query?q=Mox Diamond)
* TMP: [Capsize](http://magiccards.info/query?q=Capsize); [Elvish Fury](http://magiccards.info/query?q=Elvish Fury); [Intuition](http://magiccards.info/query?q=Intuition); [Meditate](http://magiccards.info/query?q=Meditate); [Searing Touch](http://magiccards.info/query?q=Searing Touch); [Whispers of the Muse](http://magiccards.info/query?q=Whispers of the Muse)
