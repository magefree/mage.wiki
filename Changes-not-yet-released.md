## Release 1.0.3 dev
### Fixes
**General**
* The windows start .bat files are updated to check also for the default JRE7 directory and to use it if no JRE6 directory exists. 
* Fixed that PC2 mythic expansion symbol was not loaded and shown.
* Added the token image of the Voice of Resourgence token.

**Online play**

**Game**
* Fixed a bug in FFA games if player has lost and had cards in exile zones causing NPE.
* Fixed a bug in FFA games that lead to error when a player lost.
* Fixed a bug that amount of life gain was not always correct for dependant effects.
* Fixed a bug that sometimes cards with transform kept shown on the stack for the rest of the game.
* Fixed a bug that in a matches with more that one game, life and the effect that the top card is revelead was used from the last game at the start of the match revealing the top card from a player in the next match.
* Mulligan messages show now the number of cards the player has after the mulligan.
* If a player has to discard in the cleanup phase, the message shows, how many cards the player has still to discard.
* Avatar image should now always be shown.
**AI**

**Abilities/Effects**
* Convoke - Fixed a bug concerning convoke loosing the x value if using creatures with colored mana that can be used to reduce the colored spell costs.
* Detain - Detain checks now correct, if a creature was e.g. exiled and returned to game to not applie the detain effect anymore. 
* Eqip  - Added reminder text.
* Persist - Counters are giving now to the right time so that e.g. Evoke works as intened.
* Split Cards - Name handling of Split cards was improved (now 2 differnt names).
* Undying - Counters are giving now to the right time so that e.g. Evoke works as intened.

**Cards**
* Alpha Authority - Block restriction works now correct.
* Archaeomancer - Fixed a bug that the game was locked if other players hat Instant/Sorcery cards in graveyard but not the controller.
* Augur of Bolas - Fixed that the cards were not returned to the bottom of the library.
* Breaking // Entering - Fixed wrong casting costs.
* Chandra the Firebrand - Fixed the third ability that only did damage to one target instead of up to six. The Second ability did last over the turns end. 
* Crypt Incursion - Fixed that ot exiled all non creature cards instead of creature cards and giving life to target player instead controller.
* Cloudstone Curio -Fixed bug that it also triggered for opponents permanents entering the battlefield and not bringing back permanents.
* Condescent - Fixed that no spell could be targeted.
* Consume Spirit - Fixed the bugs not giving live to its controller and not forcing to use black mana.
* Copperline George - Fixed wrong tooltip rule text.
* Council of the Absolute- Fixed a bug allowing it to select all card names instead the correct not land and not creature names.
* Debt to the Deathless - Fixed bug that it was only dealing 1 * X damage instead of 2 * X.
* Deputy of Acquittals - Fixed that it could target any creature instead of only controlled creatures.
* Festercreep - Fixed that the counter was added too late and Festercreep died as he enters the battlefield if not boosted by other effects.
* Gnat Miser's - Fixed wrong casting cost from {U} to {B}.
* Hired Torturer - Fixed missing tap source cost.
* Howlpack Alpha - Fixed that it giving its boost also if not the active face.
* Ichor Explosion - The effect locks now in the creatures that are effected when cast.
* Kataki Wars Wage - Fixed tooltip rule text.
* Koth of the Hammer - The emblem is now shown in the command zone.
* Lavinia of the Tenth - The detain effect locks now in the permanents when he enters the battlefield. Later cast permanents are no more effected.
* Lodestone Myr - Fixed allowing only to target creature artifacts instead of all controlled artifacts.
* Martial Glory - Added missing effects.
* Maze's end - Fixed a bug about checking the win condition
* Melek, Izzet Paragon - Fixed bug allowing it to cast sorceries that shouldn't be castable with Melek.
* Mutilate - The effect locks now in the creatures that are effected when cast.
* Myr Galvanizer - Fixed wrong tooltip rule text.
* Necromancer's Covenant -  Fixed that all instead of only creature cards were exiled from the graveyard.
* Patron of Kitsune - Fixed wrong toughness.
* Predator's Rapport - Fixed that it only gains life equal to creature's power instead power plus toughness.
* Propagand - Fixed a bug that it also triggered for own creatures attacking.
* Sage's Row Denizen - Fixed bug triggering for all instead of controlled creatures entering the battlefield.
* Search for Tomorrow - Fixed that the land was brought tapped into play.
* Species Gorger - Fixed bug where the target was not set ro required.
* Sepllskite - Fixed a bug that it didn't work correctly for abilities.
* Thoughtseize - Targets are now mandatory.
* Tribute to Hunger - Fixed that target was not required.
* Urban Burgeoning - Is no longer a triggered effect but a static ability.
* Voice of Resourgence - Fixed bug in the rule text of the token.
* Valakut the Molten Pinnacle - Fixed that it counted all moutains in range instead of only controlled mountains for its ability.
* Warped Physique - Fixed bug that it was giving +x/+x instead of +x/-x.
* Wayfaring Temple - Fixed that P/T was not set correctly.
* Werewolf Ransacker - Fixed wrong tooltip rule text.
* Zhur-Taa Druid -Fixed bug that it was dealing 2 damage to opponents instead of the correct 1 damage.
 

### Enhancements
**General**
* Added the Modern Masters set.

**Online Play**

**Card Editor**

**Game**
Blocking - If a human player does not set a legal block, the blockers are removed and the player can set new blockers (before the game continued with the next step, giving the player no chance to block in another way).

**Newly supported keywords**
* Evoke
* Haunt

**Example Decks**
* More sample decks.

**Keywords**
Detain - The detained permanents have now an added text, that they are detained.

**Cards**
* Sphinx of Uthuun - Uses better select pile dialog now.

**Added cards (234)**
 * FUT: [Daybreak Coronet](http://magiccards.info/query?q=Daybreak Coronet); [Quiet Disrepair](http://magiccards.info/query?q=Quiet Disrepair)
 * LRW: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Briarhorn](http://magiccards.info/query?q=Briarhorn); [Cloudthresher](http://magiccards.info/query?q=Cloudthresher); [Dawnfluke](http://magiccards.info/query?q=Dawnfluke); [Faultgrinder](http://magiccards.info/query?q=Faultgrinder); [Glarewielder](http://magiccards.info/query?q=Glarewielder); [Ingot Chewer](http://magiccards.info/query?q=Ingot Chewer); [Inner-Flame Acolyte](http://magiccards.info/query?q=Inner-Flame Acolyte); [Mournwhelk](http://magiccards.info/query?q=Mournwhelk); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Shriekmaw](http://magiccards.info/query?q=Shriekmaw); [Wispmare](http://magiccards.info/query?q=Wispmare)
 * ONS: [Skirk Prospector](http://magiccards.info/query?q=Skirk Prospector); [Sparksmith](http://magiccards.info/query?q=Sparksmith)
 * JUD: [Krosan Verge](http://magiccards.info/query?q=Krosan Verge); [Nullmage Advocate](http://magiccards.info/query?q=Nullmage Advocate)
 * SOK: [Kami of the Crescent Moon](http://magiccards.info/query?q=Kami of the Crescent Moon)
 * BOK: [Toshiro Umezawa](http://magiccards.info/query?q=Toshiro Umezawa)
 * ARB: [Lord of Extinction](http://magiccards.info/query?q=Lord of Extinction); [Mind Funeral](http://magiccards.info/query?q=Mind Funeral); [Mycoid Shepherd](http://magiccards.info/query?q=Mycoid Shepherd); [Necromancer's Covenant](http://magiccards.info/query?q=Necromancer's Covenant); [Predatory Advantage](http://magiccards.info/query?q=Predatory Advantage)
 * RAV: [Pollenbright Wings](http://magiccards.info/query?q=Pollenbright Wings); [Shadow of Doubt](http://magiccards.info/query?q=Shadow of Doubt); [Terrarion](http://magiccards.info/query?q=Terrarion); [Three Dreams](http://magiccards.info/query?q=Three Dreams)
 * DIS: [Experiment Kraj](http://magiccards.info/query?q=Experiment Kraj); [Odds / Ends](http://magiccards.info/query?q=Odds)
 * ALA: [Minion Reflector](http://magiccards.info/query?q=Minion Reflector); [Sedraxis Specter](http://magiccards.info/query?q=Sedraxis Specter); [Sigil Blessing](http://magiccards.info/query?q=Sigil Blessing); [Stoic Angel](http://magiccards.info/query?q=Stoic Angel); [Thoughtcutter Agent](http://magiccards.info/query?q=Thoughtcutter Agent)
 * MOR: [Cloak and Dagger](http://magiccards.info/query?q=Cloak and Dagger); [Diviner's Wand](http://magiccards.info/query?q=Diviner's Wand); [Meadowboon](http://magiccards.info/query?q=Meadowboon); [Nevermaker](http://magiccards.info/query?q=Nevermaker); [Obsidian Battle-Axe](http://magiccards.info/query?q=Obsidian Battle-Axe); [Offalsnout](http://magiccards.info/query?q=Offalsnout); [Reveillark](http://magiccards.info/query?q=Reveillark); [Slithermuse](http://magiccards.info/query?q=Slithermuse); [Spitebellows](http://magiccards.info/query?q=Spitebellows); [Thornbite Staff](http://magiccards.info/query?q=Thornbite Staff); [Veteran's Armaments](http://magiccards.info/query?q=Veteran's Armaments); [Walker of the Grove](http://magiccards.info/query?q=Walker of the Grove)
 * MMA: [Absorb Vis](http://magiccards.info/query?q=Absorb Vis); [Academy Ruins](http://magiccards.info/query?q=Academy Ruins); [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [AEther Spellbomb](http://magiccards.info/query?q=AEther Spellbomb); [AEther Vial](http://magiccards.info/query?q=AEther Vial); [Arcbound Ravager](http://magiccards.info/query?q=Arcbound Ravager); [Arcbound Stinger](http://magiccards.info/query?q=Arcbound Stinger); [Arcbound Worker](http://magiccards.info/query?q=Arcbound Worker); [Avian Changeling](http://magiccards.info/query?q=Avian Changeling); [Blinkmoth Nexus](http://magiccards.info/query?q=Blinkmoth Nexus); [Blood Moon](http://magiccards.info/query?q=Blood Moon); [Bonesplitter](http://magiccards.info/query?q=Bonesplitter); [Bridge from Below](http://magiccards.info/query?q=Bridge from Below); [Cenn's Enlistment](http://magiccards.info/query?q=Cenn's Enlistment); [Chalice of the Void](http://magiccards.info/query?q=Chalice of the Void); [City of Brass](http://magiccards.info/query?q=City of Brass); [Cloudgoat Ranger](http://magiccards.info/query?q=Cloudgoat Ranger); [Countryside Crusher](http://magiccards.info/query?q=Countryside Crusher); [Court Homunculus](http://magiccards.info/query?q=Court Homunculus); [Cryptic Command](http://magiccards.info/query?q=Cryptic Command); [Dakmor Salvage](http://magiccards.info/query?q=Dakmor Salvage); [Dark Confidant](http://magiccards.info/query?q=Dark Confidant); [Dispeller's Capsule](http://magiccards.info/query?q=Dispeller's Capsule); [Divinity of Pride](http://magiccards.info/query?q=Divinity of Pride); [Drag Down](http://magiccards.info/query?q=Drag Down); [Dragonstorm](http://magiccards.info/query?q=Dragonstorm); [Echoing Truth](http://magiccards.info/query?q=Echoing Truth); [Electrolyze](http://magiccards.info/query?q=Electrolyze); [Elspeth, Knight-Errant](http://magiccards.info/query?q=Elspeth, Knight-Errant); [Empty the Warrens](http://magiccards.info/query?q=Empty the Warrens); [Engineered Explosives](http://magiccards.info/query?q=Engineered Explosives); [Esperzoa](http://magiccards.info/query?q=Esperzoa); [Etched Oracle](http://magiccards.info/query?q=Etched Oracle); [Eternal Witness](http://magiccards.info/query?q=Eternal Witness); [Etherium Sculptor](http://magiccards.info/query?q=Etherium Sculptor); [Ethersworn Canonist](http://magiccards.info/query?q=Ethersworn Canonist); [Executioner's Capsule](http://magiccards.info/query?q=Executioner's Capsule); [Extirpate](http://magiccards.info/query?q=Extirpate); [Facevaulter](http://magiccards.info/query?q=Facevaulter); [Faerie Mechanist](http://magiccards.info/query?q=Faerie Mechanist); [Festering Goblin](http://magiccards.info/query?q=Festering Goblin); [Fiery Fall](http://magiccards.info/query?q=Fiery Fall); [Figure of Destiny](http://magiccards.info/query?q=Figure of Destiny); [Flickerwisp](http://magiccards.info/query?q=Flickerwisp); [Frogmite](http://magiccards.info/query?q=Frogmite); [Gifts Ungiven](http://magiccards.info/query?q=Gifts Ungiven); [Gleam of Resistance](http://magiccards.info/query?q=Gleam of Resistance); [Glen Elendra Archmage](http://magiccards.info/query?q=Glen Elendra Archmage); [Glimmervoid](http://magiccards.info/query?q=Glimmervoid); [Grapeshot](http://magiccards.info/query?q=Grapeshot); [Greater Gargadon](http://magiccards.info/query?q=Greater Gargadon); [Greater Mossdog](http://magiccards.info/query?q=Greater Mossdog); [Hana Kami](http://magiccards.info/query?q=Hana Kami); [Hillcomber Giant](http://magiccards.info/query?q=Hillcomber Giant); [Jugan, the Rising Star](http://magiccards.info/query?q=Jugan, the Rising Star); [Kataki, War's Wage](http://magiccards.info/query?q=Kataki, War's Wage); [Keiga, the Tide Star](http://magiccards.info/query?q=Keiga, the Tide Star); [Kiki-Jiki, Mirror Breaker](http://magiccards.info/query?q=Kiki-Jiki, Mirror Breaker); [Kira, Great Glass-Spinner](http://magiccards.info/query?q=Kira, Great Glass-Spinner); [Kitchen Finks](http://magiccards.info/query?q=Kitchen Finks); [Knight of the Reliquary](http://magiccards.info/query?q=Knight of the Reliquary); [Kokusho, the Evening Star](http://magiccards.info/query?q=Kokusho, the Evening Star); [Krosan Grip](http://magiccards.info/query?q=Krosan Grip); [Lava Spike](http://magiccards.info/query?q=Lava Spike); [Life from the Loam](http://magiccards.info/query?q=Life from the Loam); [Lightning Helix](http://magiccards.info/query?q=Lightning Helix); [Lotus Bloom](http://magiccards.info/query?q=Lotus Bloom); [Mad Auntie](http://magiccards.info/query?q=Mad Auntie); [Maelstrom Pulse](http://magiccards.info/query?q=Maelstrom Pulse); [Manamorphose](http://magiccards.info/query?q=Manamorphose); [Meadowboon](http://magiccards.info/query?q=Meadowboon); [Meloku the Clouded Mirror](http://magiccards.info/query?q=Meloku the Clouded Mirror); [Mind Funeral](http://magiccards.info/query?q=Mind Funeral); [Mogg War Marshal](http://magiccards.info/query?q=Mogg War Marshal); [Moldervine Cloak](http://magiccards.info/query?q=Moldervine Cloak); [Mothdust Changeling](http://magiccards.info/query?q=Mothdust Changeling); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Murderous Redcap](http://magiccards.info/query?q=Murderous Redcap); [Myr Enforcer](http://magiccards.info/query?q=Myr Enforcer); [Narcomoeba](http://magiccards.info/query?q=Narcomoeba); [Otherworldly Journey](http://magiccards.info/query?q=Otherworldly Journey); [Pact of Negation](http://magiccards.info/query?q=Pact of Negation); [Paradise Mantle](http://magiccards.info/query?q=Paradise Mantle); [Path to Exile](http://magiccards.info/query?q=Path to Exile); [Peer Through Depths](http://magiccards.info/query?q=Peer Through Depths); [Penumbra Spider](http://magiccards.info/query?q=Penumbra Spider); [Pestermite](http://magiccards.info/query?q=Pestermite); [Plumeveil](http://magiccards.info/query?q=Plumeveil); [Progenitus](http://magiccards.info/query?q=Progenitus); [Pyrite Spellbomb](http://magiccards.info/query?q=Pyrite Spellbomb); [Raven's Crime](http://magiccards.info/query?q=Raven's Crime); [Reach Through Mists](http://magiccards.info/query?q=Reach Through Mists); [Relic of Progenitus](http://magiccards.info/query?q=Relic of Progenitus); [Reveillark](http://magiccards.info/query?q=Reveillark); [Rift Bolt](http://magiccards.info/query?q=Rift Bolt); [Ryusei, the Falling Star](http://magiccards.info/query?q=Ryusei, the Falling Star); [Sanctum Gargoyle](http://magiccards.info/query?q=Sanctum Gargoyle); [Sandsower](http://magiccards.info/query?q=Sandsower); [Sarkhan Vol](http://magiccards.info/query?q=Sarkhan Vol); [Scion of Oona](http://magiccards.info/query?q=Scion of Oona); [Search for Tomorrow](http://magiccards.info/query?q=Search for Tomorrow); [Shrapnel Blast](http://magiccards.info/query?q=Shrapnel Blast); [Skeletal Vampire](http://magiccards.info/query?q=Skeletal Vampire); [Skyreach Manta](http://magiccards.info/query?q=Skyreach Manta); [Slaughter Pact](http://magiccards.info/query?q=Slaughter Pact); [Spell Snare](http://magiccards.info/query?q=Spell Snare); [Spellstutter Sprite](http://magiccards.info/query?q=Spellstutter Sprite); [Stingscourger](http://magiccards.info/query?q=Stingscourger); [Stinkdrinker Daredevil](http://magiccards.info/query?q=Stinkdrinker Daredevil); [Stinkweed Imp](http://magiccards.info/query?q=Stinkweed Imp); [Street Wraith](http://magiccards.info/query?q=Street Wraith); [Summoner's Pact](http://magiccards.info/query?q=Summoner's Pact); [Sword of Fire and Ice](http://magiccards.info/query?q=Sword of Fire and Ice); [Sword of Light and Shadow](http://magiccards.info/query?q=Sword of Light and Shadow); [Sylvan Bounty](http://magiccards.info/query?q=Sylvan Bounty); [Syphon Life](http://magiccards.info/query?q=Syphon Life); [Tarmogoyf](http://magiccards.info/query?q=Tarmogoyf); [Tar Pitcher](http://magiccards.info/query?q=Tar Pitcher); [Terashi's Grasp](http://magiccards.info/query?q=Terashi's Grasp); [Terramorphic Expanse](http://magiccards.info/query?q=Terramorphic Expanse); [Thallid](http://magiccards.info/query?q=Thallid); [Thirst for Knowledge](http://magiccards.info/query?q=Thirst for Knowledge); [Thundering Giant](http://magiccards.info/query?q=Thundering Giant); [Traumatic Visions](http://magiccards.info/query?q=Traumatic Visions); [Tribal Flames](http://magiccards.info/query?q=Tribal Flames); [Vedalken Dismisser](http://magiccards.info/query?q=Vedalken Dismisser); [Vendilion Clique](http://magiccards.info/query?q=Vendilion Clique); [Veteran Armorer](http://magiccards.info/query?q=Veteran Armorer); [Vivid Crag](http://magiccards.info/query?q=Vivid Crag); [Vivid Creek](http://magiccards.info/query?q=Vivid Creek); [Vivid Grove](http://magiccards.info/query?q=Vivid Grove); [Vivid Marsh](http://magiccards.info/query?q=Vivid Marsh); [Vivid Meadow](http://magiccards.info/query?q=Vivid Meadow); [Walker of the Grove](http://magiccards.info/query?q=Walker of the Grove); [War-Spike Changeling](http://magiccards.info/query?q=War-Spike Changeling); [Yosei, the Morning Star](http://magiccards.info/query?q=Yosei, the Morning Star)
 * GPT: [Absolver Thrull](http://magiccards.info/query?q=Absolver Thrull); [Belfry Spirit](http://magiccards.info/query?q=Belfry Spirit); [Blind Hunter](http://magiccards.info/query?q=Blind Hunter); [Exhumer Thrull](http://magiccards.info/query?q=Exhumer Thrull); [Graven Dominator](http://magiccards.info/query?q=Graven Dominator); [Orzhov Euthanist](http://magiccards.info/query?q=Orzhov Euthanist); [Orzhov Pontiff](http://magiccards.info/query?q=Orzhov Pontiff); [Stitch in Time](http://magiccards.info/query?q=Stitch in Time)
 * CMD: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Basandra, Battle Seraph](http://magiccards.info/query?q=Basandra, Battle Seraph); [Faultgrinder](http://magiccards.info/query?q=Faultgrinder); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Sewer Nemesis](http://magiccards.info/query?q=Sewer Nemesis); [Shriekmaw](http://magiccards.info/query?q=Shriekmaw); [Spitebellows](http://magiccards.info/query?q=Spitebellows)
 * 5ED: [Pyroblast](http://magiccards.info/query?q=Pyroblast)
 * MRD: [Damping Matrix](http://magiccards.info/query?q=Damping Matrix); [Fiery Gambit](http://magiccards.info/query?q=Fiery Gambit); [Isochron Scepter](http://magiccards.info/query?q=Isochron Scepter); [Krark's Thumb](http://magiccards.info/query?q=Krark's Thumb)
 * APC: [Goblin Ringleader](http://magiccards.info/query?q=Goblin Ringleader); [Last Stand](http://magiccards.info/query?q=Last Stand)
 * SHM: [Memory Plunder](http://magiccards.info/query?q=Memory Plunder); [Prismatic Omen](http://magiccards.info/query?q=Prismatic Omen); [Runed Halo](http://magiccards.info/query?q=Runed Halo)
 * 5DN: [Grinding Station](http://magiccards.info/query?q=Grinding Station); [Krark-Clan Ironworks](http://magiccards.info/query?q=Krark-Clan Ironworks)
 * ICE: [Fyndhorn Elves](http://magiccards.info/query?q=Fyndhorn Elves); [Pyroblast](http://magiccards.info/query?q=Pyroblast)
 * ALL: [Pyrokinesis](http://magiccards.info/query?q=Pyrokinesis)
 * UDS: [Storage Matrix](http://magiccards.info/query?q=Storage Matrix)
 * PC2: [Krosan Verge](http://magiccards.info/query?q=Krosan Verge); [Last Stand](http://magiccards.info/query?q=Last Stand); [Maelstrom Wanderer](http://magiccards.info/query?q=Maelstrom Wanderer); [Nullmage Advocate](http://magiccards.info/query?q=Nullmage Advocate); [Pollenbright Wings](http://magiccards.info/query?q=Pollenbright Wings); [Quiet Disrepair](http://magiccards.info/query?q=Quiet Disrepair); [Sai of the Shinobi](http://magiccards.info/query?q=Sai of the Shinobi); [Silent-Blade Oni](http://magiccards.info/query?q=Silent-Blade Oni); [Three Dreams](http://magiccards.info/query?q=Three Dreams); [Vela the Night-Clad](http://magiccards.info/query?q=Vela the Night-Clad)
 * HOP: [Briarhorn](http://magiccards.info/query?q=Briarhorn)
 * 9ED: [Storage Matrix](http://magiccards.info/query?q=Storage Matrix)
 * CSP: [Counterbalance](http://magiccards.info/query?q=Counterbalance)
 * PLC: [Boom // Bust](http://magiccards.info/query?q=Boom);[Dawn Charm](http://magiccards.info/query?q=Dawn Charm); [Magus of the Tabernacle](http://magiccards.info/query?q=Magus of the Tabernacle)
 * TSP: [Living End](http://magiccards.info/query?q=Living End)
 * USG: [Thran Quarry](http://magiccards.info/query?q=Thran Quarry)
 * LGN: [Gempalm Incinerator](http://magiccards.info/query?q=Gempalm Incinerator)

