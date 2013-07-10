## Release 1.0.3 dev 20130710
**General**
* Match timer works now for the complete match.
* In multiplayer matches, the macth is no longer directly removed if the host leaves the match.
* Matches in the list of finished matches won't be removed automatically if the host leaves Mage.
* New option to quit a complete match (not only concede a game).
* Client is more decoupled from server. Client should start faster now.
* We can update now server with new cards without th need to update the client.
* About 200 M14 cards.
* New sample decks.
* Added the display of the object type to the card tooltip text.
* New tables list shows also the amount of match time selected.
* Added a player state to tournament panel.
* Improved preferences setting for the automatic music during games.

**Abilities**
* Prowl ability - Fixed the bug, that creatures with Changeling did not count for Prowl.

**Cards**
* Advent of the Wurm - Card was shown as RTR card.
* Amrou Seekers - Fixed the not working can't be blocked ability.
* Assemble the Legion - Fixed that the token is only white and not red.
* Avalanche Riders - Fixed missing haste ability.
* Awakener Druid - Fixed that becomes creature effect did not end if Awakener Druid left battlefield.
* Blinding Beam - Fixed second mode where target was missing.
* Faithful Squire - Removed the incorrect EntersTheBattlefieldAbility that gave 2 KI counters.
* Feudkiller's Verdict - Fixed missing Giant subtype of the created token.
* Kithkin Greatheart - Fixed that the second ability (first strike) was not conditional.
* Liliana Vess - Fixed that her put into play effect didn't check for players in range.
* Mana Bloom - Fixed that Mana Bloom couldn't be used after cancel or undo (fixes #255).
* Ready // Willing - Fixed tooltip text.
* Rag Dealer - Fixed target handling for AI.
* Serene Reembrance - Fixed target handling for AI.
* Sower of Temptation - Fixed that control effect did not end if Sower of Temptation left battlefield.
* Spectral Prison - Fixed that it's ability also triggered for abilities and not only spells.
* Sunhome Guildmage - Fixed that the token is only white and not red.
* Venser, the Sojourner - Fixed emblem handling.
* Fixed tooltip text of 4 hatchling creatures.

## Release 1.0.3 dev 20130630
**General**
* Added a close button, tournament header infos, name in window item and movable divider bars to the tournament panel.
* Posting a message to the tournament panel, if a player submits his deck. So you may know if your opponents already submitted their decks.
* Tournament construction time - Fixed that the selected value was not used.

**Abilities**
* Kicker - Fixed a bug that you could cast the kicker card with kicker without paying costs.
* Splice onto arcane - Fixed a bug that splice cards of opponents were counted as own splice cards. Leading to lock down the client.

**Cards**
* Ethersworn Adjudicator - Removed the wrongly granted Legendary supertype.
* Genesis Wave - Fixed a bug.
* Leechridden Swamp - Fixed missing tap source cost.
* Mold Shambler - Made target mandatory. 
* Petal of Insight - Fixed the wrong card handling.
* Prison Term - Fixed tht the enchantment did not move to new creature.
* Rathi Trapper - Fixed missing tap source cost.
* Relic of Progenitus - Fixed missing mana costs of second ability.
* Swamps of Ice Age set - Corrected wrong collector numbers (were shown as Sulforous Springs).
* Thirst for Knowlege - Fixed a bug of the dicard handling.
* Truefire Paladin - Fixed a bug that the first strike did not end at end of turn.
* Walker of the Grove - The triggered ability was a enters battlefield instead of correctly beeing a leaves battlefield triggered ability.

## Release 1.0.3 dev older
### Fixes
**General**
* The windows start .bat files are updated to check also for the default JRE7 directory and to use it if no JRE6 directory exists. 
* Fixed that PC2 mythic expansion symbol was not loaded and shown.
* Added the token image of the Voice of Resourgence token.

**Online play**
* The check if a card is legal to a format works now also for reprinted cards.

**Game**
* Fixed a bug in FFA games if player has lost and had cards in exile zones causing NPE.
* Fixed a bug in FFA games that lead to error when a player lost.
* Fixed a bug that amount of life gain was not always correct for dependant effects.
* Fixed a bug that sometimes cards with transform kept shown on the stack for the rest of the game.
* Fixed a bug that in a matches with more that one game, life and the effect that the top card is revelead was used from the last game at the start of the match revealing the top card from a player in the next match.
* Mulligan messages show now the number of cards the player has after the mulligan.
* If a player has to discard in the cleanup phase, the message shows, how many cards the player has still to discard.
* Avatar image should now always be shown.
* Token copied from permanents (e.g. Giant Adephage) show now the image of the permanent.

**AI**

**Abilities/Effects**
* Convoke - Fixed a bug concerning convoke loosing the x value if using creatures with colored mana that can be used to reduce the colored spell costs.
* Detain - Detain checks now correct, if a creature was e.g. exiled and returned to game to not applie the detain effect anymore. 
* Eqip  - Added reminder text.
* Indestructible - Changed indestructible to an ability according M14 rule change. Also fixed that for indestructible permanents the DESTROY_PERMANENT event was triggered what led to bugs with abilities like Totem Armor.
* Persist - Counters are giving now to the right time so that e.g. Evoke works as intened.
* Split Cards - Name handling of Split cards was improved (now 2 differnt names).
* Sunburst Ability - Fixed wrong reminder text for non creature cards.
* Undying - Counters are giving now to the right time so that e.g. Evoke works as intened.
* UnearthAbility - Fixed that unearthed creatures had no haste.

**Cards**
* Alpha Authority - Block restriction works now correct.
* Abrupt Decay - Fixed the not working can't be countered ability (Issue #238). 
* Archaeomancer - Fixed a bug that the game was locked if other players hat Instant/Sorcery cards in graveyard but not the controller.
* Armed // Dangerous - Fixed rule text of Dangerous, Ability lasts until end of combat (not 100% correct).
* Augur of Bolas - Fixed that the cards were not returned to the bottom of the library.
* Bala-Ged Thief - Fixed bug in inform players message text.
* Belligerent Hatchling - Fixed the comes into play effect beeing a replacement instead of a triggered effect.
* Binding Angel - Fixed the bug, that the "skip next combat phase" ability did not work. 
* Breaking // Entering - Fixed wrong casting costs.
* Chandra the Firebrand - Fixed the third ability that only did damage to one target instead of up to six. The Second ability did last over the turns end. 
* Crypt Incursion - Fixed that ot exiled all non creature cards instead of creature cards and giving life to target player instead controller.
* Cloudstone Curio -Fixed bug that it also triggered for opponents permanents entering the battlefield and not bringing back permanents.
* Condescent - Fixed that no spell could be targeted.
* Consume Spirit - Fixed the bugs not giving live to its controller and not forcing to use black mana.
* Conversion Chamber - Fixed the exile artifact handling that's now an effect and the effect can target artifacts in any graveyard.
* Countryside Crusher - Fixed card reveal logic.  
* Copperline George - Fixed wrong tooltip rule text.
* Council of the Absolute- Fixed a bug allowing it to select all card names instead the correct not land and not creature names.
* Debt to the Deathless - Fixed bug that it was only dealing 1 * X damage instead of 2 * X.
* Deputy of Acquittals - Fixed that it could target any creature instead of only controlled creatures.
* Drown In Filth - Targets are mandatory now. 
* Elvish Piper - Removed double selection of target creature card.  
* Explosive Revelation - Targets are mandatory now.
* Festercreep - Fixed that the counter was added too late and Festercreep died as he enters the battlefield if not boosted by other effects.
* Festering Goblin - Its ability to select a creature for the -1/-1 counter is now mandatory.
* Gnat Miser's - Fixed wrong casting cost from {U} to {B}.
* Goblin Assault - The created tokens have now haste. 
* Grisly Spectacle - Fixed a bug that no card milling was done, if the target was not destroyed (e.g. regenerated). 
* Guttersnipe - Fixed a bug that the triggered damage to opponents did not trigger ability of Curiosity if it enchanted Guttersnipe.
* Haazda Snare Squad - Removed the uneccassary use ability check. 
* Hellkite Igniter - The boost ability counts now only the controlled artifacts instead all artifacts.
* Hired Torturer - Fixed missing tap source cost.
* Howlpack Alpha - Fixed that it giving its boost also if not the active face.
* Ichor Explosion - The effect locks now in the creatures that are effected when cast.
* Kataki Wars Wage - Fixed tooltip rule text.
* Koth of the Hammer - The emblem is now shown in the command zone.
* Lavinia of the Tenth - The detain effect locks now in the permanents when he enters the battlefield. Later cast permanents are no more effected.
* Lodestone Myr - Fixed allowing only to target creature artifacts instead of all controlled artifacts.
* Martial Glory - Added missing effects.
* Master Transmuter - Fixed that the artifact from the hand had to be selected during casting instead correctly during resolving of Master Transmuter's activated ability.
* Maze's end - Fixed a bug about checking the win condition
* Melek, Izzet Paragon - Fixed bug allowing it to cast sorceries that shouldn't be castable with Melek.
* Mirran Spy - Added the missing flying ability.
* Mogg War Marshal - Fixed the triggered ability. 
* Noxious Hatchling - Fixed the comes into play effect beeing a replacement instead of a triggered effect.
* Mul Daya Channelers - Fixed a bug that the mana givng ability did not work as mana ability.
* Mutilate - The effect locks now in the creatures that are effected when cast.
* Myr Galvanizer - Fixed wrong tooltip rule text.
* Necromancer's Covenant -  Fixed that all instead of only creature cards were exiled from the graveyard.
* Ogre Menial - Added the missing infect ability.
* Paladin en-Vec - Fixed protection ability. 
* Patron of Kitsune - Fixed wrong toughness.
* Predator's Rapport - Fixed that it only gains life equal to creature's power instead power plus toughness.
* Propagand - Fixed a bug that it also triggered for own creatures attacking.
* Quest for the Gemblades - Triggers now only if creatures of the controller of Gemblade made combat damage to other creatures.
* Renegade Doppelganger - Fixed a bug that the copy effect did not end at end of turn and the copy was permanently renewed.
* Sage's Row Denizen - Fixed bug triggering for all instead of controlled creatures entering the battlefield.
* Sarkhan Vol - Fixed third ability that only created one token instead of five. 
* Seasinger - Fixed a bug that the controlling effect of target creature was reactivated if Seasinger was tapped again, also if not the same creature was targeted again. So Seasinger could control multiple creatures with untapping and using the control ability again.
* Search for Tomorrow - Fixed that the land was brought tapped into play.
* Sigarda, Host of Herons - Fixed that her ability prevented all players to sacrifice permanents.
* Sovereigns of Lost Alara - Fixed a bug that the effect attaching the aura to the attacking creature throws an error. 
* Species Gorger - Fixed bug where the target was not set ro required.
* Spellskite - Fixed a bug that it didn't work correctly for abilities.
* SpireTracer - Fixed a bug of the blocking ability (creature must be either flying or reach, not both sumiltaneously).
* Stitcher's Apprentice - Fixed the missing tap itself costs. 
* Sturdy Hatchling - Fixed the comes into play effect beeing a replacement instead of a triggered effect.
* Thoughtseize - Targets are now mandatory.
* Tribute to Hunger - Fixed that target was not required.
* Urban Burgeoning - Is no longer a triggered effect but a static ability.
* Voice of Resourgence - Fixed bug in the rule text of the token.
* Voracious Hatchling - Fixed the comes into play effect beeing a replacement instead of a triggered effect.
* Valakut the Molten Pinnacle - Fixed that it counted all moutains in range instead of only controlled mountains for its ability.
* Warped Physique - Fixed bug that it was giving +x/+x instead of +x/-x.
* Wayfaring Temple - Fixed that P/T was not set correctly.
* Werewolf Ransacker - Fixed wrong tooltip rule text.
* Zhur-Taa Druid -Fixed bug that it was dealing 2 damage to opponents instead of the correct 1 damage.
 

### Enhancements
**General**
* Added the complete Modern Masters set.
* Background pictures for play table and battlefield are selectable in the preferences.

**Card Editor**

**Online Play**
* Match Time - Now it's optional possible to set a maximum match time. Left time for each player is shown on the avatar image. If the time runs out for a player, he loses the game.
* Construction time - It's possible now to change the available construction time for drafts and sealed tournaments.
* It's possible now to set a number of free mulligans for a match or a tournament. 
* Number of wins can now also be set for tournaments. 
* Current score of running matches is shown in the table list
* Time running down (deck building, sideboarding) is shown now in minutes and seconds.
* The list of completed matches and tournaments shows now also columns with start and end time.
* The list of open tables shows now the codes of boosters selected for sealed or draft tournaments in the deck type column.
* Some simple logic to suggest lands to add in the add land dialog.
* A sound is now played, if a human player joins a table opened by you.
* Mage can now play music during matches, if the defined musicfolder contains music files (e.g. mp3s). Put the audio files under plugins\sounds\music, random song will be played sequentially if game is active.

**Game**
* Blocking - If a human player does not set a legal block, the blockers are removed and the player can set new blockers (before the game continued with the next step, giving the player no chance to block in another way).
* Added a small icon for token permanents and the text "Token" is shown under the set icon in the tooltip text. 

**Newly supported keywords**
* Delve
* Entwine
* Evoke
* Haunt
* Prowl
* Splice onto Arcane

**Imporoved Keyword abilities**
* Detain - The detained permanents have now an added text, that they are detained.
* Infect - Added reminder text.
* Retrace - Added reminder text.
* Sunburst - Added reminder text.
* Transmute - Added reminder text.

**Example Decks**
* More sample decks.

**Cards**
* Sphinx of Uthuun - Uses better select pile dialog now.

* Added cards (462):
 * JUD: [Krosan Verge](http://magiccards.info/query?q=Krosan Verge); [Nullmage Advocate](http://magiccards.info/query?q=Nullmage Advocate)
 * EVE: [Cold-Eyed Selkie](http://magiccards.info/query?q=Cold-Eyed Selkie); [Worm Harvest](http://magiccards.info/query?q=Worm Harvest)
 * 10E: [Squee, Goblin Nabob](http://magiccards.info/query?q=Squee, Goblin Nabob)
 * MOR: [Auntie's Snitch](http://magiccards.info/query?q=Auntie's Snitch); [Cloak and Dagger](http://magiccards.info/query?q=Cloak and Dagger); [Diviner's Wand](http://magiccards.info/query?q=Diviner's Wand); [Earwig Squad](http://magiccards.info/query?q=Earwig Squad); [Feudkiller's Verdict](http://magiccards.info/query?q=Feudkiller's Verdict); [Latchkey Faerie](http://magiccards.info/query?q=Latchkey Faerie); [Meadowboon](http://magiccards.info/query?q=Meadowboon); [Nevermaker](http://magiccards.info/query?q=Nevermaker); [Noggin Whack](http://magiccards.info/query?q=Noggin Whack); [Obsidian Battle-Axe](http://magiccards.info/query?q=Obsidian Battle-Axe); [Offalsnout](http://magiccards.info/query?q=Offalsnout); [Reach of Branches](http://magiccards.info/query?q=Reach of Branches); [Reveillark](http://magiccards.info/query?q=Reveillark); [Shared Animosity](http://magiccards.info/query?q=Shared Animosity); [Slithermuse](http://magiccards.info/query?q=Slithermuse); [Spitebellows](http://magiccards.info/query?q=Spitebellows); [Stonehewer Giant](http://magiccards.info/query?q=Stonehewer Giant); [Thornbite Staff](http://magiccards.info/query?q=Thornbite Staff); [Veteran's Armaments](http://magiccards.info/query?q=Veteran's Armaments); [Walker of the Grove](http://magiccards.info/query?q=Walker of the Grove); [Warren Weirding](http://magiccards.info/query?q=Warren Weirding)
 * CMD: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Austere Command](http://magiccards.info/query?q=Austere Command); [Basandra, Battle Seraph](http://magiccards.info/query?q=Basandra, Battle Seraph); [Faultgrinder](http://magiccards.info/query?q=Faultgrinder); [Flusterstorm](http://magiccards.info/query?q=Flusterstorm); [Kodama's Reach](http://magiccards.info/query?q=Kodama's Reach); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Perilous Research](http://magiccards.info/query?q=Perilous Research); [Sewer Nemesis](http://magiccards.info/query?q=Sewer Nemesis); [Shriekmaw](http://magiccards.info/query?q=Shriekmaw); [Spitebellows](http://magiccards.info/query?q=Spitebellows)
 * 5ED: [Pyroblast](http://magiccards.info/query?q=Pyroblast)
 * MRD: [Blinding Beam](http://magiccards.info/query?q=Blinding Beam); [Damping Matrix](http://magiccards.info/query?q=Damping Matrix); [Fiery Gambit](http://magiccards.info/query?q=Fiery Gambit); [Isochron Scepter](http://magiccards.info/query?q=Isochron Scepter); [Krark's Thumb](http://magiccards.info/query?q=Krark's Thumb); [Myr Retriever](http://magiccards.info/query?q=Myr Retriever); [Tooth and Nail](http://magiccards.info/query?q=Tooth and Nail)
 * APC: [Goblin Ringleader](http://magiccards.info/query?q=Goblin Ringleader); [Last Stand](http://magiccards.info/query?q=Last Stand)
 * 7ED: [Early Harvest](http://magiccards.info/query?q=Early Harvest)
 * ICE: [Fyndhorn Elves](http://magiccards.info/query?q=Fyndhorn Elves); [Pyroblast](http://magiccards.info/query?q=Pyroblast)
 * ALL: [Pyrokinesis](http://magiccards.info/query?q=Pyrokinesis)
 * 8ED: [Fertile Ground](http://magiccards.info/query?q=Fertile Ground)
 * PC2: [Krosan Verge](http://magiccards.info/query?q=Krosan Verge); [Last Stand](http://magiccards.info/query?q=Last Stand); [Maelstrom Wanderer](http://magiccards.info/query?q=Maelstrom Wanderer); [Nullmage Advocate](http://magiccards.info/query?q=Nullmage Advocate); [Pollenbright Wings](http://magiccards.info/query?q=Pollenbright Wings); [Quiet Disrepair](http://magiccards.info/query?q=Quiet Disrepair); [Sai of the Shinobi](http://magiccards.info/query?q=Sai of the Shinobi); [Silent-Blade Oni](http://magiccards.info/query?q=Silent-Blade Oni); [Three Dreams](http://magiccards.info/query?q=Three Dreams); [Vela the Night-Clad](http://magiccards.info/query?q=Vela the Night-Clad)
 * HOP: [Briarhorn](http://magiccards.info/query?q=Briarhorn); [Fertile Ground](http://magiccards.info/query?q=Fertile Ground)
 * 9ED: [Early Harvest](http://magiccards.info/query?q=Early Harvest); [Storage Matrix](http://magiccards.info/query?q=Storage Matrix)
 * DST: [Darksteel Reactor](http://magiccards.info/query?q=Darksteel Reactor); [Death Cloud](http://magiccards.info/query?q=Death Cloud); [Echoing Courage](http://magiccards.info/query?q=Echoing Courage); [Stir the Pride](http://magiccards.info/query?q=Stir the Pride); [Test of Faith](http://magiccards.info/query?q=Test of Faith)
 * PLC: [Boom // Bust](http://magiccards.info/query?q=Boom);[Blightspeaker](http://magiccards.info/query?q=Blightspeaker); [Brute Force](http://magiccards.info/query?q=Brute Force); [Citanul Woodreaders](http://magiccards.info/query?q=Citanul Woodreaders); [Dawn Charm](http://magiccards.info/query?q=Dawn Charm); [Erratic Mutation](http://magiccards.info/query?q=Erratic Mutation); [Fury Charm](http://magiccards.info/query?q=Fury Charm); [Giant Dustwasp](http://magiccards.info/query?q=Giant Dustwasp); [Hammerheim Deadeye](http://magiccards.info/query?q=Hammerheim Deadeye); [Magus of the Tabernacle](http://magiccards.info/query?q=Magus of the Tabernacle); [Pallid Mycoderm](http://magiccards.info/query?q=Pallid Mycoderm); [Rathi Trapper](http://magiccards.info/query?q=Rathi Trapper); [Saltfield Recluse](http://magiccards.info/query?q=Saltfield Recluse)
 * INV: [Fertile Ground](http://magiccards.info/query?q=Fertile Ground); [Verdeloth the Ancient](http://magiccards.info/query?q=Verdeloth the Ancient)
 * USG: [Fertile Ground](http://magiccards.info/query?q=Fertile Ground); [Thran Quarry](http://magiccards.info/query?q=Thran Quarry)
 * LGN: [Gempalm Incinerator](http://magiccards.info/query?q=Gempalm Incinerator)
 * MIR: [Early Harvest](http://magiccards.info/query?q=Early Harvest)
 * FUT: [Bound in Silence](http://magiccards.info/query?q=Bound in Silence); [Daybreak Coronet](http://magiccards.info/query?q=Daybreak Coronet); [Death Rattle](http://magiccards.info/query?q=Death Rattle); [Deepcavern Imp](http://magiccards.info/query?q=Deepcavern Imp); [Epochrasite](http://magiccards.info/query?q=Epochrasite); [Grinning Ignus](http://magiccards.info/query?q=Grinning Ignus); [Imperiosaur](http://magiccards.info/query?q=Imperiosaur); [Jhoira of the Ghitu](http://magiccards.info/query?q=Jhoira of the Ghitu); [Logic Knot](http://magiccards.info/query?q=Logic Knot); [Molten Disaster](http://magiccards.info/query?q=Molten Disaster); [Pyromancer's Swath](http://magiccards.info/query?q=Pyromancer's Swath); [Quiet Disrepair](http://magiccards.info/query?q=Quiet Disrepair); [Rift Elemental](http://magiccards.info/query?q=Rift Elemental); [Riftsweeper](http://magiccards.info/query?q=Riftsweeper); [Sporoloth Ancient](http://magiccards.info/query?q=Sporoloth Ancient); [Take Possession](http://magiccards.info/query?q=Take Possession); [Tombstalker](http://magiccards.info/query?q=Tombstalker)
 * LRW: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Austere Command](http://magiccards.info/query?q=Austere Command); [Blind-Spot Giant](http://magiccards.info/query?q=Blind-Spot Giant); [Briarhorn](http://magiccards.info/query?q=Briarhorn); [Cloudthresher](http://magiccards.info/query?q=Cloudthresher); [Crush Underfoot](http://magiccards.info/query?q=Crush Underfoot); [Dawnfluke](http://magiccards.info/query?q=Dawnfluke); [Dreamspoiler Witches](http://magiccards.info/query?q=Dreamspoiler Witches); [Faultgrinder](http://magiccards.info/query?q=Faultgrinder); [Fertile Ground](http://magiccards.info/query?q=Fertile Ground); [Glarewielder](http://magiccards.info/query?q=Glarewielder); [Incremental Growth](http://magiccards.info/query?q=Incremental Growth); [Ingot Chewer](http://magiccards.info/query?q=Ingot Chewer); [Inner-Flame Acolyte](http://magiccards.info/query?q=Inner-Flame Acolyte); [Kithkin Greatheart](http://magiccards.info/query?q=Kithkin Greatheart); [Marsh Flitter](http://magiccards.info/query?q=Marsh Flitter); [Masked Admirers](http://magiccards.info/query?q=Masked Admirers); [Mournwhelk](http://magiccards.info/query?q=Mournwhelk); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Peppersmoke](http://magiccards.info/query?q=Peppersmoke); [Primal Command](http://magiccards.info/query?q=Primal Command); [Runed Stalactite](http://magiccards.info/query?q=Runed Stalactite); [Shriekmaw](http://magiccards.info/query?q=Shriekmaw); [Thieving Sprite](http://magiccards.info/query?q=Thieving Sprite); [Thundercloud Shaman](http://magiccards.info/query?q=Thundercloud Shaman); [Warren Pilferers](http://magiccards.info/query?q=Warren Pilferers); [Wispmare](http://magiccards.info/query?q=Wispmare)
 * ONS: [Skirk Prospector](http://magiccards.info/query?q=Skirk Prospector); [Sparksmith](http://magiccards.info/query?q=Sparksmith)
 * SOK: [Death Denied](http://magiccards.info/query?q=Death Denied); [Kami of the Crescent Moon](http://magiccards.info/query?q=Kami of the Crescent Moon)
 * BOK: [Horobi's Whisper](http://magiccards.info/query?q=Horobi's Whisper); [Torrent of Stone](http://magiccards.info/query?q=Torrent of Stone); [Toshiro Umezawa](http://magiccards.info/query?q=Toshiro Umezawa)
 * CHK: [Dampen Thought](http://magiccards.info/query?q=Dampen Thought); [Desperate Ritual](http://magiccards.info/query?q=Desperate Ritual); [Glacial Ray](http://magiccards.info/query?q=Glacial Ray); [Kodama's Reach](http://magiccards.info/query?q=Kodama's Reach); [Petals of Insight](http://magiccards.info/query?q=Petals of Insight)
 * ARB: [Deathbringer Thoctar](http://magiccards.info/query?q=Deathbringer Thoctar); [Double Negative](http://magiccards.info/query?q=Double Negative); [Dragon Appeasement](http://magiccards.info/query?q=Dragon Appeasement); [Godtracker of Jund](http://magiccards.info/query?q=Godtracker of Jund); [Jund Sojourners](http://magiccards.info/query?q=Jund Sojourners); [Karrthus, Tyrant of Jund](http://magiccards.info/query?q=Karrthus, Tyrant of Jund); [Kathari Bomber](http://magiccards.info/query?q=Kathari Bomber); [Knight of New Alara](http://magiccards.info/query?q=Knight of New Alara); [Leonin Armorguard](http://magiccards.info/query?q=Leonin Armorguard); [Lord of Extinction](http://magiccards.info/query?q=Lord of Extinction); [Mind Funeral](http://magiccards.info/query?q=Mind Funeral); [Mycoid Shepherd](http://magiccards.info/query?q=Mycoid Shepherd); [Necromancer's Covenant](http://magiccards.info/query?q=Necromancer's Covenant); [Predatory Advantage](http://magiccards.info/query?q=Predatory Advantage); [Reborn Hope](http://magiccards.info/query?q=Reborn Hope); [Shield of the Righteous](http://magiccards.info/query?q=Shield of the Righteous); [Thought Hemorrhage](http://magiccards.info/query?q=Thought Hemorrhage); [Vectis Dominator](http://magiccards.info/query?q=Vectis Dominator)
 * RAV: [Doubling Season](http://magiccards.info/query?q=Doubling Season); [Pollenbright Wings](http://magiccards.info/query?q=Pollenbright Wings); [Shadow of Doubt](http://magiccards.info/query?q=Shadow of Doubt); [Terrarion](http://magiccards.info/query?q=Terrarion); [Three Dreams](http://magiccards.info/query?q=Three Dreams)
 * DIS: [Experiment Kraj](http://magiccards.info/query?q=Experiment Kraj); [Grand Arbiter Augustin IV](http://magiccards.info/query?q=Grand Arbiter Augustin IV);[Odds / Ends](http://magiccards.info/query?q=Odds); [Trygon Predator](http://magiccards.info/query?q=Trygon Predator)
 * ALA: [Lich's Mirror](http://magiccards.info/query?q=Lich's Mirror); [Minion Reflector](http://magiccards.info/query?q=Minion Reflector); [Qasali Ambusher](http://magiccards.info/query?q=Qasali Ambusher); [Realm Razer](http://magiccards.info/query?q=Realm Razer); [Sedraxis Specter](http://magiccards.info/query?q=Sedraxis Specter); [Sigil Blessing](http://magiccards.info/query?q=Sigil Blessing); [Stoic Angel](http://magiccards.info/query?q=Stoic Angel); [Thoughtcutter Agent](http://magiccards.info/query?q=Thoughtcutter Agent); [Tidehollow Sculler](http://magiccards.info/query?q=Tidehollow Sculler)
 * DDF: [Blinding Beam](http://magiccards.info/query?q=Blinding Beam)
 * TSB: [Verdeloth the Ancient](http://magiccards.info/query?q=Verdeloth the Ancient)
 * 6ED: [Early Harvest](http://magiccards.info/query?q=Early Harvest)
 * MMA: [Absorb Vis](http://magiccards.info/query?q=Absorb Vis); [Academy Ruins](http://magiccards.info/query?q=Academy Ruins); [Adarkar Valkyrie](http://magiccards.info/query?q=Adarkar Valkyrie); [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [AEther Spellbomb](http://magiccards.info/query?q=AEther Spellbomb); [AEther Vial](http://magiccards.info/query?q=AEther Vial); [Amrou Scout](http://magiccards.info/query?q=Amrou Scout); [Amrou Seekers](http://magiccards.info/query?q=Amrou Seekers); [Angel's Grace](http://magiccards.info/query?q=Angel's Grace); [Arcbound Ravager](http://magiccards.info/query?q=Arcbound Ravager); [Arcbound Stinger](http://magiccards.info/query?q=Arcbound Stinger); [Arcbound Wanderer](http://magiccards.info/query?q=Arcbound Wanderer); [Arcbound Worker](http://magiccards.info/query?q=Arcbound Worker); [Auntie's Snitch](http://magiccards.info/query?q=Auntie's Snitch); [Auriok Salvagers](http://magiccards.info/query?q=Auriok Salvagers); [Avian Changeling](http://magiccards.info/query?q=Avian Changeling); [Blightspeaker](http://magiccards.info/query?q=Blightspeaker); [Blinding Beam](http://magiccards.info/query?q=Blinding Beam); [Blind-Spot Giant](http://magiccards.info/query?q=Blind-Spot Giant); [Blinkmoth Nexus](http://magiccards.info/query?q=Blinkmoth Nexus); [Blood Moon](http://magiccards.info/query?q=Blood Moon); [Bonesplitter](http://magiccards.info/query?q=Bonesplitter); [Bound in Silence](http://magiccards.info/query?q=Bound in Silence); [Bridge from Below](http://magiccards.info/query?q=Bridge from Below); [Brute Force](http://magiccards.info/query?q=Brute Force); [Careful Consideration](http://magiccards.info/query?q=Careful Consideration); [Cenn's Enlistment](http://magiccards.info/query?q=Cenn's Enlistment); [Chalice of the Void](http://magiccards.info/query?q=Chalice of the Void); [Citanul Woodreaders](http://magiccards.info/query?q=Citanul Woodreaders); [City of Brass](http://magiccards.info/query?q=City of Brass); [Cloudgoat Ranger](http://magiccards.info/query?q=Cloudgoat Ranger); [Cold-Eyed Selkie](http://magiccards.info/query?q=Cold-Eyed Selkie); [Countryside Crusher](http://magiccards.info/query?q=Countryside Crusher); [Court Homunculus](http://magiccards.info/query?q=Court Homunculus); [Crush Underfoot](http://magiccards.info/query?q=Crush Underfoot); [Cryptic Command](http://magiccards.info/query?q=Cryptic Command); [Dakmor Salvage](http://magiccards.info/query?q=Dakmor Salvage); [Dampen Thought](http://magiccards.info/query?q=Dampen Thought); [Dark Confidant](http://magiccards.info/query?q=Dark Confidant); [Death Cloud](http://magiccards.info/query?q=Death Cloud); [Death Denied](http://magiccards.info/query?q=Death Denied); [Death Rattle](http://magiccards.info/query?q=Death Rattle); [Deepcavern Imp](http://magiccards.info/query?q=Deepcavern Imp); [Demigod of Revenge](http://magiccards.info/query?q=Demigod of Revenge); [Desperate Ritual](http://magiccards.info/query?q=Desperate Ritual); [Dispeller's Capsule](http://magiccards.info/query?q=Dispeller's Capsule); [Divinity of Pride](http://magiccards.info/query?q=Divinity of Pride); [Doubling Season](http://magiccards.info/query?q=Doubling Season); [Drag Down](http://magiccards.info/query?q=Drag Down); [Dragonstorm](http://magiccards.info/query?q=Dragonstorm); [Dreamspoiler Witches](http://magiccards.info/query?q=Dreamspoiler Witches); [Durkwood Baloth](http://magiccards.info/query?q=Durkwood Baloth); [Earwig Squad](http://magiccards.info/query?q=Earwig Squad); [Echoing Courage](http://magiccards.info/query?q=Echoing Courage); [Echoing Truth](http://magiccards.info/query?q=Echoing Truth); [Electrolyze](http://magiccards.info/query?q=Electrolyze); [Elspeth, Knight-Errant](http://magiccards.info/query?q=Elspeth, Knight-Errant); [Empty the Warrens](http://magiccards.info/query?q=Empty the Warrens); [Engineered Explosives](http://magiccards.info/query?q=Engineered Explosives); [Epochrasite](http://magiccards.info/query?q=Epochrasite); [Errant Ephemeron](http://magiccards.info/query?q=Errant Ephemeron); [Erratic Mutation](http://magiccards.info/query?q=Erratic Mutation); [Esperzoa](http://magiccards.info/query?q=Esperzoa); [Etched Oracle](http://magiccards.info/query?q=Etched Oracle); [Eternal Witness](http://magiccards.info/query?q=Eternal Witness); [Etherium Sculptor](http://magiccards.info/query?q=Etherium Sculptor); [Ethersworn Canonist](http://magiccards.info/query?q=Ethersworn Canonist); [Executioner's Capsule](http://magiccards.info/query?q=Executioner's Capsule); [Extirpate](http://magiccards.info/query?q=Extirpate); [Facevaulter](http://magiccards.info/query?q=Facevaulter); [Faerie Macabre](http://magiccards.info/query?q=Faerie Macabre); [Faerie Mechanist](http://magiccards.info/query?q=Faerie Mechanist); [Festering Goblin](http://magiccards.info/query?q=Festering Goblin); [Feudkiller's Verdict](http://magiccards.info/query?q=Feudkiller's Verdict); [Fiery Fall](http://magiccards.info/query?q=Fiery Fall); [Figure of Destiny](http://magiccards.info/query?q=Figure of Destiny); [Flickerwisp](http://magiccards.info/query?q=Flickerwisp); [Frogmite](http://magiccards.info/query?q=Frogmite); [Fury Charm](http://magiccards.info/query?q=Fury Charm); [Giant Dustwasp](http://magiccards.info/query?q=Giant Dustwasp); [Gifts Ungiven](http://magiccards.info/query?q=Gifts Ungiven); [Glacial Ray](http://magiccards.info/query?q=Glacial Ray); [Gleam of Resistance](http://magiccards.info/query?q=Gleam of Resistance); [Glen Elendra Archmage](http://magiccards.info/query?q=Glen Elendra Archmage); [Glimmervoid](http://magiccards.info/query?q=Glimmervoid); [Grand Arbiter Augustin IV](http://magiccards.info/query?q=Grand Arbiter Augustin IV); [Grapeshot](http://magiccards.info/query?q=Grapeshot); [Greater Gargadon](http://magiccards.info/query?q=Greater Gargadon); [Greater Mossdog](http://magiccards.info/query?q=Greater Mossdog); [Grinning Ignus](http://magiccards.info/query?q=Grinning Ignus); [Hammerheim Deadeye](http://magiccards.info/query?q=Hammerheim Deadeye); [Hana Kami](http://magiccards.info/query?q=Hana Kami); [Hillcomber Giant](http://magiccards.info/query?q=Hillcomber Giant); [Horobi's Whisper](http://magiccards.info/query?q=Horobi's Whisper); [Imperiosaur](http://magiccards.info/query?q=Imperiosaur); [Incremental Growth](http://magiccards.info/query?q=Incremental Growth); [Ivory Giant](http://magiccards.info/query?q=Ivory Giant); [Jhoira of the Ghitu](http://magiccards.info/query?q=Jhoira of the Ghitu); [Jugan, the Rising Star](http://magiccards.info/query?q=Jugan, the Rising Star); [Kataki, War's Wage](http://magiccards.info/query?q=Kataki, War's Wage); [Keiga, the Tide Star](http://magiccards.info/query?q=Keiga, the Tide Star); [Kiki-Jiki, Mirror Breaker](http://magiccards.info/query?q=Kiki-Jiki, Mirror Breaker); [Kira, Great Glass-Spinner](http://magiccards.info/query?q=Kira, Great Glass-Spinner); [Kitchen Finks](http://magiccards.info/query?q=Kitchen Finks); [Kithkin Greatheart](http://magiccards.info/query?q=Kithkin Greatheart); [Knight of the Reliquary](http://magiccards.info/query?q=Knight of the Reliquary); [Kodama's Reach](http://magiccards.info/query?q=Kodama's Reach); [Kokusho, the Evening Star](http://magiccards.info/query?q=Kokusho, the Evening Star); [Krosan Grip](http://magiccards.info/query?q=Krosan Grip); [Latchkey Faerie](http://magiccards.info/query?q=Latchkey Faerie); [Lava Spike](http://magiccards.info/query?q=Lava Spike); [Life from the Loam](http://magiccards.info/query?q=Life from the Loam); [Lightning Helix](http://magiccards.info/query?q=Lightning Helix); [Logic Knot](http://magiccards.info/query?q=Logic Knot); [Lotus Bloom](http://magiccards.info/query?q=Lotus Bloom); [Mad Auntie](http://magiccards.info/query?q=Mad Auntie); [Maelstrom Pulse](http://magiccards.info/query?q=Maelstrom Pulse); [Manamorphose](http://magiccards.info/query?q=Manamorphose); [Marsh Flitter](http://magiccards.info/query?q=Marsh Flitter); [Masked Admirers](http://magiccards.info/query?q=Masked Admirers); [Meadowboon](http://magiccards.info/query?q=Meadowboon); [Meloku the Clouded Mirror](http://magiccards.info/query?q=Meloku the Clouded Mirror); [Mind Funeral](http://magiccards.info/query?q=Mind Funeral); [Mogg War Marshal](http://magiccards.info/query?q=Mogg War Marshal); [Moldervine Cloak](http://magiccards.info/query?q=Moldervine Cloak); [Molten Disaster](http://magiccards.info/query?q=Molten Disaster); [Mothdust Changeling](http://magiccards.info/query?q=Mothdust Changeling); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Murderous Redcap](http://magiccards.info/query?q=Murderous Redcap); [Myr Enforcer](http://magiccards.info/query?q=Myr Enforcer); [Myr Retriever](http://magiccards.info/query?q=Myr Retriever); [Nantuko Shaman](http://magiccards.info/query?q=Nantuko Shaman); [Narcomoeba](http://magiccards.info/query?q=Narcomoeba); [Oona, Queen of the Fae](http://magiccards.info/query?q=Oona, Queen of the Fae); [Otherworldly Journey](http://magiccards.info/query?q=Otherworldly Journey); [Pact of Negation](http://magiccards.info/query?q=Pact of Negation); [Pallid Mycoderm](http://magiccards.info/query?q=Pallid Mycoderm); [Paradise Mantle](http://magiccards.info/query?q=Paradise Mantle); [Pardic Dragon](http://magiccards.info/query?q=Pardic Dragon); [Path to Exile](http://magiccards.info/query?q=Path to Exile); [Peer Through Depths](http://magiccards.info/query?q=Peer Through Depths); [Penumbra Spider](http://magiccards.info/query?q=Penumbra Spider); [Peppersmoke](http://magiccards.info/query?q=Peppersmoke); [Perilous Research](http://magiccards.info/query?q=Perilous Research); [Pestermite](http://magiccards.info/query?q=Pestermite); [Petals of Insight](http://magiccards.info/query?q=Petals of Insight); [Phthisis](http://magiccards.info/query?q=Phthisis); [Plumeveil](http://magiccards.info/query?q=Plumeveil); [Progenitus](http://magiccards.info/query?q=Progenitus); [Pyrite Spellbomb](http://magiccards.info/query?q=Pyrite Spellbomb); [Pyromancer's Swath](http://magiccards.info/query?q=Pyromancer's Swath); [Rathi Trapper](http://magiccards.info/query?q=Rathi Trapper); [Raven's Crime](http://magiccards.info/query?q=Raven's Crime); [Reach of Branches](http://magiccards.info/query?q=Reach of Branches); [Reach Through Mists](http://magiccards.info/query?q=Reach Through Mists); [Relic of Progenitus](http://magiccards.info/query?q=Relic of Progenitus); [Reveillark](http://magiccards.info/query?q=Reveillark); [Rift Bolt](http://magiccards.info/query?q=Rift Bolt); [Rift Elemental](http://magiccards.info/query?q=Rift Elemental); [Riftsweeper](http://magiccards.info/query?q=Riftsweeper); [Riftwing Cloudskate](http://magiccards.info/query?q=Riftwing Cloudskate); [Rude Awakening](http://magiccards.info/query?q=Rude Awakening); [Runed Stalactite](http://magiccards.info/query?q=Runed Stalactite); [Ryusei, the Falling Star](http://magiccards.info/query?q=Ryusei, the Falling Star); [Saltfield Recluse](http://magiccards.info/query?q=Saltfield Recluse); [Sanctum Gargoyle](http://magiccards.info/query?q=Sanctum Gargoyle); [Sandsower](http://magiccards.info/query?q=Sandsower); [Sarkhan Vol](http://magiccards.info/query?q=Sarkhan Vol); [Scion of Oona](http://magiccards.info/query?q=Scion of Oona); [Search for Tomorrow](http://magiccards.info/query?q=Search for Tomorrow); [Shrapnel Blast](http://magiccards.info/query?q=Shrapnel Blast); [Skeletal Vampire](http://magiccards.info/query?q=Skeletal Vampire); [Skyreach Manta](http://magiccards.info/query?q=Skyreach Manta); [Slaughter Pact](http://magiccards.info/query?q=Slaughter Pact); [Spell Snare](http://magiccards.info/query?q=Spell Snare); [Spellstutter Sprite](http://magiccards.info/query?q=Spellstutter Sprite); [Sporesower Thallid](http://magiccards.info/query?q=Sporesower Thallid); [Sporoloth Ancient](http://magiccards.info/query?q=Sporoloth Ancient); [Squee, Goblin Nabob](http://magiccards.info/query?q=Squee, Goblin Nabob); [Stingscourger](http://magiccards.info/query?q=Stingscourger); [Stinkdrinker Daredevil](http://magiccards.info/query?q=Stinkdrinker Daredevil); [Stinkweed Imp](http://magiccards.info/query?q=Stinkweed Imp); [Stir the Pride](http://magiccards.info/query?q=Stir the Pride); [Stonehewer Giant](http://magiccards.info/query?q=Stonehewer Giant); [Street Wraith](http://magiccards.info/query?q=Street Wraith); [Sudden Shock](http://magiccards.info/query?q=Sudden Shock); [Summoner's Pact](http://magiccards.info/query?q=Summoner's Pact); [Sword of Fire and Ice](http://magiccards.info/query?q=Sword of Fire and Ice); [Sword of Light and Shadow](http://magiccards.info/query?q=Sword of Light and Shadow); [Sylvan Bounty](http://magiccards.info/query?q=Sylvan Bounty); [Syphon Life](http://magiccards.info/query?q=Syphon Life); [Take Possession](http://magiccards.info/query?q=Take Possession); [Tarmogoyf](http://magiccards.info/query?q=Tarmogoyf); [Tar Pitcher](http://magiccards.info/query?q=Tar Pitcher); [Terashi's Grasp](http://magiccards.info/query?q=Terashi's Grasp); [Terramorphic Expanse](http://magiccards.info/query?q=Terramorphic Expanse); [Test of Faith](http://magiccards.info/query?q=Test of Faith); [Thallid](http://magiccards.info/query?q=Thallid); [Thallid Germinator](http://magiccards.info/query?q=Thallid Germinator); [Thallid Shell-Dweller](http://magiccards.info/query?q=Thallid Shell-Dweller); [Thieving Sprite](http://magiccards.info/query?q=Thieving Sprite); [Thirst for Knowledge](http://magiccards.info/query?q=Thirst for Knowledge); [Thundercloud Shaman](http://magiccards.info/query?q=Thundercloud Shaman); [Thundering Giant](http://magiccards.info/query?q=Thundering Giant); [Tidehollow Sculler](http://magiccards.info/query?q=Tidehollow Sculler); [Tombstalker](http://magiccards.info/query?q=Tombstalker); [Tooth and Nail](http://magiccards.info/query?q=Tooth and Nail); [Torrent of Stone](http://magiccards.info/query?q=Torrent of Stone); [Traumatic Visions](http://magiccards.info/query?q=Traumatic Visions); [Tribal Flames](http://magiccards.info/query?q=Tribal Flames); [Tromp the Domains](http://magiccards.info/query?q=Tromp the Domains); [Trygon Predator](http://magiccards.info/query?q=Trygon Predator); [Vedalken Dismisser](http://magiccards.info/query?q=Vedalken Dismisser); [Vedalken Shackles](http://magiccards.info/query?q=Vedalken Shackles); [Vendilion Clique](http://magiccards.info/query?q=Vendilion Clique); [Verdeloth the Ancient](http://magiccards.info/query?q=Verdeloth the Ancient); [Veteran Armorer](http://magiccards.info/query?q=Veteran Armorer); [Vivid Crag](http://magiccards.info/query?q=Vivid Crag); [Vivid Creek](http://magiccards.info/query?q=Vivid Creek); [Vivid Grove](http://magiccards.info/query?q=Vivid Grove); [Vivid Marsh](http://magiccards.info/query?q=Vivid Marsh); [Vivid Meadow](http://magiccards.info/query?q=Vivid Meadow); [Walker of the Grove](http://magiccards.info/query?q=Walker of the Grove); [Warren Pilferers](http://magiccards.info/query?q=Warren Pilferers); [Warren Weirding](http://magiccards.info/query?q=Warren Weirding); [War-Spike Changeling](http://magiccards.info/query?q=War-Spike Changeling); [Woodfall Primus](http://magiccards.info/query?q=Woodfall Primus); [Worm Harvest](http://magiccards.info/query?q=Worm Harvest); [Yosei, the Morning Star](http://magiccards.info/query?q=Yosei, the Morning Star)
 * GPT: [Absolver Thrull](http://magiccards.info/query?q=Absolver Thrull); [Belfry Spirit](http://magiccards.info/query?q=Belfry Spirit); [Blind Hunter](http://magiccards.info/query?q=Blind Hunter); [Exhumer Thrull](http://magiccards.info/query?q=Exhumer Thrull); [Graven Dominator](http://magiccards.info/query?q=Graven Dominator); [Orzhov Euthanist](http://magiccards.info/query?q=Orzhov Euthanist); [Orzhov Pontiff](http://magiccards.info/query?q=Orzhov Pontiff); [Stitch in Time](http://magiccards.info/query?q=Stitch in Time)
 * MMQ: [Squee, Goblin Nabob](http://magiccards.info/query?q=Squee, Goblin Nabob)
 * CON: [Brackwater Elemental](http://magiccards.info/query?q=Brackwater Elemental)
 * SHM: [Demigod of Revenge](http://magiccards.info/query?q=Demigod of Revenge); [Faerie Macabre](http://magiccards.info/query?q=Faerie Macabre); [Memory Plunder](http://magiccards.info/query?q=Memory Plunder); [Oona, Queen of the Fae](http://magiccards.info/query?q=Oona, Queen of the Fae); [Prismatic Omen](http://magiccards.info/query?q=Prismatic Omen); [Runed Halo](http://magiccards.info/query?q=Runed Halo); [Woodfall Primus](http://magiccards.info/query?q=Woodfall Primus)
 * 5DN: [Arcbound Wanderer](http://magiccards.info/query?q=Arcbound Wanderer); [Auriok Salvagers](http://magiccards.info/query?q=Auriok Salvagers); [Grinding Station](http://magiccards.info/query?q=Grinding Station); [Krark-Clan Ironworks](http://magiccards.info/query?q=Krark-Clan Ironworks); [Rude Awakening](http://magiccards.info/query?q=Rude Awakening); [Vedalken Shackles](http://magiccards.info/query?q=Vedalken Shackles)
 * UDS: [Storage Matrix](http://magiccards.info/query?q=Storage Matrix)
 * CSP: [Adarkar Valkyrie](http://magiccards.info/query?q=Adarkar Valkyrie); [Counterbalance](http://magiccards.info/query?q=Counterbalance); [Perilous Research](http://magiccards.info/query?q=Perilous Research)
 * TSP: [Amrou Scout](http://magiccards.info/query?q=Amrou Scout); [Amrou Seekers](http://magiccards.info/query?q=Amrou Seekers); [Ancestral Vision](http://magiccards.info/query?q=Ancestral Vision); [Angel's Grace](http://magiccards.info/query?q=Angel's Grace); [Careful Consideration](http://magiccards.info/query?q=Careful Consideration); [Durkwood Baloth](http://magiccards.info/query?q=Durkwood Baloth); [Errant Ephemeron](http://magiccards.info/query?q=Errant Ephemeron); [Ivory Giant](http://magiccards.info/query?q=Ivory Giant); [Living End](http://magiccards.info/query?q=Living End); [Nantuko Shaman](http://magiccards.info/query?q=Nantuko Shaman); [Pardic Dragon](http://magiccards.info/query?q=Pardic Dragon); [Phthisis](http://magiccards.info/query?q=Phthisis); [Riftwing Cloudskate](http://magiccards.info/query?q=Riftwing Cloudskate); [Sporesower Thallid](http://magiccards.info/query?q=Sporesower Thallid); [Sudden Shock](http://magiccards.info/query?q=Sudden Shock); [Thallid Germinator](http://magiccards.info/query?q=Thallid Germinator); [Thallid Shell-Dweller](http://magiccards.info/query?q=Thallid Shell-Dweller); [Tromp the Domains](http://magiccards.info/query?q=Tromp the Domains)
 * TMP: [Emmessi Tome](http://magiccards.info/query?q=Emmessi Tome)