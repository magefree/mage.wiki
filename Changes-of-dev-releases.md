Before a release will be released as a stable release, changes are released as dev versions, to test the new features.
### Release 2014-06-28
* Sets -Added Vintage Masters and Conspiracy set. Not all cards are implemented yet!
* Deck editor - The deck and sideboard area can now be scrolled down or to the right making all cards visible.
* Handling of games that are a draw was fixed.
* Client Windows - Name of game in windows sub menu is now build with player names.
* Alternative casting costs - Added a check if costs can't be paid to don't ask player for usagage
* Order of sets for filtering in deck editor was changes.

**Fixes**
* Combat - Creatures forced to attack can no longer be removed from attack by using the undo button (e.g. Bident of Thassa).
* Flashback - Fixed that costs reduction and increasement works correctly for flashbacked spells.
* Table handling - Fixed that it was possible to join a table multiple times with the same user.

* Ancestral Vision - Fixed missing blue card color.
* Azorius Herald fixed that the creature was always sacrificed. 
* Banshee's Balde, Descendant of Kiyomaro, Five-Alarm Fire - Fixed that the combat damage triggered ability triggered multiple times if damage was dealt to multiple creatures instead of correctly only once per damage dealing creature and combat damage step.
* Batwing Brume - Fixed both triggered effects that did not work correctly.
* Court Hussar fixed that the creature was always sacrificed. 
* Gifts Ungiven - Fixed that always have to be selected 4 cards instead up to 4 cards.
* Chorid - Fixed handling of cost to pay.
* Phyrexian Unlife - Fixed that damage from a combat damage step was not handled as if all damage was dealt at once. This could cause a wrong mix of damage and poison conters.
* Rapid Hybridization -Fixed the missing "can't regnerate" option.
* Signal Pest - Fixed that Signal Pests restriction effect did not work always if more than one Signal Pest was in the game.
* Sword of Light and Shadow - Fixed that the gain life effect did not rigger if no creature was in the equipped creature controllers graveyard.
* Tidebinder Mage - Fixed that his ability prevented untapping of the targeted creature also if it's not the turn of the controller of the targeted creature.
* Umezawa's Jitte - Fixed that combat damage triggered ability triggered wrongly multiple times, if damage of equipped create was dealt to different creatures.
* Wickerbough Elder - Fixed first ability that has to be a replacement instead of a triggered effect.

### Fixed in version 2014-06-19
* Fixed a incompatibility between client and server that let the game hang if certain cards were played (e.g. Thoughtseize).

* Ichorid - Fixed that the effect could not be canceled if other black creature was in the graveyard.
* Kodama's Reach, Cultivate - Fixed possible NPE (null pointer exception) error.
* Sporoloth Ancient - Fixed that the ability was wrongly gained to all controlled permanents instead of only controlled creatures.

### Fixed in version 2014-06-15v3 - Released 2014-06-18
**Bugs that were caused by the general change of target handling:**
* Fixed bug of Whims of the Fates, Liliana of the Veil, Fact or Fiction, Sphinx of Uthuun, Jace, Architect of Thought, Brilliant Ultimatum and Steam Augury that the player had to move all cards into one pile because the selection for the first pile could not be stopped until all cards are selected.
* Commander - Fixed commander mulligan select card to exile can't stop bug.
* Scroll Rack - Fixed Cancel select cards did not work.
* Vendilion Clique - Allow to select no card so target player does not discard nor draw a card.

**General fixes:**
* Hideaway - Fixed a bug that the last returned card was put to the top instead of 
the bottom of the library.
* Commander - Fixed that commander could not be cast from command zone by using flash.

**Fixes for cards:**
* Hellkite Hatchling - Fixed wrong P/T of 4/4 to 2/2.
* Kuldotha Flamefiend - Fixed that sacrificing artifact did not work correctly.
* Mana Bloom - Fixed a bug that returning it to hand did not work correctly.
* Paleoloth - Fixed that it did also trigger for creatures entering the battlefield that were not controlled.
* Pharika, God of Affliction -  Added missing exile target card in graveyard effect.
* Spellskite - Fixed that target was wrongly also changed to Spellskite if Spellskite is no valid target for the origin spell (e.g. used for Ranger's Guile of opponent player).
* Stoneforge Mystic - Fixed that for the second effect the artifact had wrongly be selected already during activation instead of resolution.

### Release 2014-06-15
* Living Weapon - Fixed effect handling so that the Germ token no longer dies before the equipment from living weapon is attached.
* Tribal - Fixed that Tribal was implemented as super type instead correctly as card type.
* Battlefield layout - Position of enchanted land is fixed again.
* Fixed more possible endless loops of while iterations not ending if a asked player left game.
* Made targets mandatory (>1700 cards).
* Cascasde - Fixed that exiled cards were not put back to library.
* Triggered abilities - Fixed a bug that triggered abilities triggered not at the correct time but too late.
* Undo of mana abilities - Fixed a problem that caused that undo was not done properly (e.g. filterlands (Flooded Grove), Nykthos, Shrine to Nyx, Grinning Ignus, Oppressive Rays, Propaganda).
* Spells can now always be canceled during target selection.
* Added Morph Ability.

* Ajani, Mentor of Heroes - Fixed a bug that with his second ability only creatures could be 
targeted.
* Batterskull - Fixed that last ability brought back Batterskull to hand only if it's still on the battlefield during the resolution of the effect.
* Congregation at Dawn - Fixed a bug that the game is locked while resolution of the put cards back effect.
* Elephant Grass - Fixed bug that the attacker was wrongly forced to pay cost also if he attacked a planeswalker.
* Ghostly Prison - Fixed bug that the attacker was wrongly forced to pay cost also if he attacked a planeswalker.
* Goblin Arsonist - Fixed that target was wrongly selected during resolution.
* Ground Seal - Fixed a problem, that cards that need to target cards in graveyard caused a game lock, if Ground Seal was on the battlefield.
* Hellrider - Fixed that the triggered damage is dealt to defending player also if a planeswalker was attacked.
* Hive Mind - Fixed that always got players other than controller got the copies instead correctly players other than controller of the casted spell.
* Lightning Greaves - Fixed that equiped creature did not get shroud ability.
* Mage Slayer - Fixed that the triggered damage is dealt to defending player also if a planeswalker was attacked.
* Myr Battlesphere - Fixed that the triggered damage is dealt to defending player also if a planeswalker was attacked.
* Propaganda - Fixed bug that the attacker was wrongly forced to pay cost also if he attacked a planeswalker.
* Raid Bombardment - Fixed that the triggered damage is dealt to defending player also if a planeswalker was attacked.
* Reanimate - Fixed a problem that abilities of cards brought to battlefield from opponents graveyards did act as if controller would be the owner of the card.
* Skullsnatcher - Fixed a bug that only one card could be exiled (was located in ExileTargetEffect only supporting one target, so other cards could be affected as well).
* Sword of Fire and Ice - Made target of triggered ability mandatory.
* Unstoppable Ash - Fixed that the boost effect did not work.
* Windborn Muse - Fixed bug that the attacker was wrongly forced to pay cost also if he attacked a planeswalker.

*Added cards (76)*
 * 2ED: [Mind Twist](http://magiccards.info/query?q=Mind Twist)
 * 3ED: [Mind Twist](http://magiccards.info/query?q=Mind Twist)
 * 4ED: [Fellwar Stone](http://magiccards.info/query?q=Fellwar Stone); [Mind Twist](http://magiccards.info/query?q=Mind Twist)
 * 5DN: [Guardian Idol](http://magiccards.info/query?q=Guardian Idol); [Mycosynth Golem](http://magiccards.info/query?q=Mycosynth Golem)
 * 5ED: [Fellwar Stone](http://magiccards.info/query?q=Fellwar Stone)
 * 9ED: [Fellwar Stone](http://magiccards.info/query?q=Fellwar Stone)
 * CMD: [Akroma, Angel of Fury](http://magiccards.info/query?q=Akroma, Angel of Fury); [Chorus of the Conclave](http://magiccards.info/query?q=Chorus of the Conclave); [Fellwar Stone](http://magiccards.info/query?q=Fellwar Stone); [Goblin Cadets](http://magiccards.info/query?q=Goblin Cadets)
 * CSP: [Coldsteel Heart](http://magiccards.info/query?q=Coldsteel Heart); [Mouth of Ronom](http://magiccards.info/query?q=Mouth of Ronom)
 * DDG: [Silver Knight](http://magiccards.info/query?q=Silver Knight)
 * DDM: [Future Sight](http://magiccards.info/query?q=Future Sight)
 * DRK: [Fellwar Stone](http://magiccards.info/query?q=Fellwar Stone)
 * DST: [Pristine Angel](http://magiccards.info/query?q=Pristine Angel); [Reap and Sow](http://magiccards.info/query?q=Reap and Sow)
 * EXO: [Oath of Druids](http://magiccards.info/query?q=Oath of Druids); [Ravenous Baboons](http://magiccards.info/query?q=Ravenous Baboons)
 * INV: [Restock](http://magiccards.info/query?q=Restock); [Yawgmoth's Agenda](http://magiccards.info/query?q=Yawgmoth's Agenda)
 * JUD: [Genesis](http://magiccards.info/query?q=Genesis); [Mirari's Wake](http://magiccards.info/query?q=Mirari's Wake)
 * LEA: [Mind Twist](http://magiccards.info/query?q=Mind Twist)
 * LEB: [Mind Twist](http://magiccards.info/query?q=Mind Twist)
 * LGN: [Krosan Cloudscraper](http://magiccards.info/query?q=Krosan Cloudscraper); [Nantuko Vigilante](http://magiccards.info/query?q=Nantuko Vigilante); [Wirewood Hivemaster](http://magiccards.info/query?q=Wirewood Hivemaster)
 * LRW: [Crib Swap](http://magiccards.info/query?q=Crib Swap); [Oona's Prowler](http://magiccards.info/query?q=Oona's Prowler)
 * MMQ: [High Market](http://magiccards.info/query?q=High Market)
 * NMS: [Parallax Tide](http://magiccards.info/query?q=Parallax Tide); [Skyshroud Claim](http://magiccards.info/query?q=Skyshroud Claim); [Skyshroud Poacher](http://magiccards.info/query?q=Skyshroud Poacher)
 * ODY: [Barbarian Ring](http://magiccards.info/query?q=Barbarian Ring); [Cabal Pit](http://magiccards.info/query?q=Cabal Pit); [Centaur Garden](http://magiccards.info/query?q=Centaur Garden); [Cephalid Coliseum](http://magiccards.info/query?q=Cephalid Coliseum); [Nomad Stadium](http://magiccards.info/query?q=Nomad Stadium)
 * ONS: [Birchlore Rangers](http://magiccards.info/query?q=Birchlore Rangers); [Exalted Angel](http://magiccards.info/query?q=Exalted Angel); [Future Sight](http://magiccards.info/query?q=Future Sight); [Headhunter](http://magiccards.info/query?q=Headhunter); [Silent Specter](http://magiccards.info/query?q=Silent Specter); [Voidmage Prodigy](http://magiccards.info/query?q=Voidmage Prodigy)
 * PLC: [Akroma, Angel of Fury](http://magiccards.info/query?q=Akroma, Angel of Fury)
 * PO2: [Temporal Manipulation](http://magiccards.info/query?q=Temporal Manipulation)
 * POR: [Devastation](http://magiccards.info/query?q=Devastation); [Personal Tutor](http://magiccards.info/query?q=Personal Tutor)
 * PTK: [Burning of Xinye](http://magiccards.info/query?q=Burning of Xinye); [Capture of Jingzhou](http://magiccards.info/query?q=Capture of Jingzhou); [Three Visits](http://magiccards.info/query?q=Three Visits)
 * RAV: [Chorus of the Conclave](http://magiccards.info/query?q=Chorus of the Conclave); [Compulsive Research](http://magiccards.info/query?q=Compulsive Research); [Sunforger](http://magiccards.info/query?q=Sunforger)
 * SCG: [Silver Knight](http://magiccards.info/query?q=Silver Knight)
 * SHM: [Blowfly Infestation](http://magiccards.info/query?q=Blowfly Infestation); [Boggart Arsonists](http://magiccards.info/query?q=Boggart Arsonists); [Crabapple Cohort](http://magiccards.info/query?q=Crabapple Cohort); [Devoted Druid](http://magiccards.info/query?q=Devoted Druid); [Mudbrawler Cohort](http://magiccards.info/query?q=Mudbrawler Cohort); [Smolder Initiate](http://magiccards.info/query?q=Smolder Initiate); [Umbral Mantle](http://magiccards.info/query?q=Umbral Mantle)
 * TOR: [Mesmeric Fiend](http://magiccards.info/query?q=Mesmeric Fiend)
 * TSB: [Krosan Cloudscraper](http://magiccards.info/query?q=Krosan Cloudscraper); [Voidmage Prodigy](http://magiccards.info/query?q=Voidmage Prodigy)
 * TSP: [Fortune Thief](http://magiccards.info/query?q=Fortune Thief); [Plague Sliver](http://magiccards.info/query?q=Plague Sliver); [Prismatic Lens](http://magiccards.info/query?q=Prismatic Lens); [Thelonite Hermit](http://magiccards.info/query?q=Thelonite Hermit)
 * UDS: [Heart Warden](http://magiccards.info/query?q=Heart Warden); [Masticore](http://magiccards.info/query?q=Masticore)
 * USG: [Goblin Cadets](http://magiccards.info/query?q=Goblin Cadets); [Yawgmoth's Will](http://magiccards.info/query?q=Yawgmoth's Will)

### Release 2014-05-30v2 (2014-06-01)
* Fixed tooltip text of Resistance Fighter, Crimson Hellkite and Maze of Ith.

* D'Avenant Archer, Daraja Griffin - Fixed wrong card numbers for 6th edition.
* Iroas, God of Victory - Added missing "Enchantment" cardtype, removed wrong supertype "Enhantment".
* Lord of Atlantis - Fixed that the islandwalk was only given to controlled creatures.
* Primal Clay - Added text to choice window.
* Stromgald Cabal - Fixed that he could counter blue spells instead of correctly white spells.
* Tarmogoyf - Fixed a bug that instead of different card types the number of all cards were counted.
* Zombie Master - Fixed wrong mana costs of gained regenerate ability. Fixed tooltip text.

### Release 1.3.0 dev2014-05-30 
* P/T defining static abilities - Fixed for the still not fixed cards (e.g. Traproot Kamit) hat the P/T is also set for the card if it's not a permanent.
* Filter Lands - Fixed 6 filter lands (e.g. Flooded Grove ) that used always only colorless mana if possible when used during spell casting. Now the ability chooser is shown to select the desired mana combination ability.
* Fixed that if a creature get attached to an object (e.g. because equipment becomes a creature), it gets unattached.
* Fixed a bug that effects where applied to early and often (e.g. dying creature during combat damage step raised Nighthowler's toughness, so he survived lethal damage).
* Fix for mulligan process to be according to the rules (rule 103.4).
* AI Player - Fixed a bug that AI did not care about existing filter criterias for choosing cards from own hand.
* Hideaway - Fixed that the hidden card stayed wrongly in face down state as it was played.
* Fixed some game locking loops if a player concedes while resolving an effect (e.g. Scry, Discard). Some changes to game log for info about moving cards to library.
* Flashback - Fixed that cost midification effects was applied twice.
* Table / Games list - Selecting watch game for an already watched game brings the panel of the watched game to front.
* Face down cards use now the cardback image. 
* Tournament handling - Fixed player handling for swiss tournament. No more quit sound or wrong state if player already finished the tournament correctly.
* Theros block format - Fixed wrong set code for Journey into Nyx.
* Client - fixed wrong borders on some of the client menu bar items at the top of the window.

*Cards fixed*
* Arrow Volley Trap - Fixed missing word in tooltip text.
* Bloodcrazed Hoplite - Fixed his second ability that did not work.
* Borrowing 100,000 Arrows - Fixed an exception bug if card drawing effect was applied.
* Daring Thief - Fixed a bug that caused a java exception.
* Flamespeaker's Will - Fixed that the Flamespeaker's Will was not sacrificed and that the decision was not made during resolution.
* Gomazoa - Fixed that library of Gomazoa's owner was not shuffled. 
* Hidden Strings - Simpified Tap/Untap effect only asking for the possible effect.
* Jace, the Mind Sculptor - Added log info messages about cards moved between zones.
* Jor Kadeen, the Prevailer - Fixed that his boost ability did not work for Jor Kadeen itself.
* Kabira Evangel - Fixed that triggered ability also triggered from Allies not controlled by the controller of Kabira Evangel.
* Progenitor Mimic - Fixed a bug that the every turn created token did not trigger "enters the battlefield" tiggers that checked for specific attributes. Added Test for that.
* Rise of Eagles - Added missing enchantment card type to the created bird tokens.
* Sage of Hours - Fixed a bug that the number of extra turns was not calulated correctly.
* Tezzeret, Agent of Bolas - Fixed that the second ability did overwrite all already existing abilities of the target artifact.

*Added cards (375)*
 * 10E: [Agonizing Memories](http://magiccards.info/query?q=Agonizing Memories); [Relentless Assault](http://magiccards.info/query?q=Relentless Assault)
 * 2ED: [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Meekstone](http://magiccards.info/query?q=Meekstone); [Soul Net](http://magiccards.info/query?q=Soul Net)
 * 3ED: [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Meekstone](http://magiccards.info/query?q=Meekstone); [Soul Net](http://magiccards.info/query?q=Soul Net)
 * 4ED: [Amulet of Kroog](http://magiccards.info/query?q=Amulet of Kroog); [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Grapeshot Catapult](http://magiccards.info/query?q=Grapeshot Catapult); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Meekstone](http://magiccards.info/query?q=Meekstone); [Soul Net](http://magiccards.info/query?q=Soul Net); [Winds of Change](http://magiccards.info/query?q=Winds of Change)
 * 5DN: [Mephidross Vampire](http://magiccards.info/query?q=Mephidross Vampire)
 * 5ED: [Amulet of Kroog](http://magiccards.info/query?q=Amulet of Kroog); [Derelor](http://magiccards.info/query?q=Derelor); [Dwarven Ruins](http://magiccards.info/query?q=Dwarven Ruins); [Ebon Stronghold](http://magiccards.info/query?q=Ebon Stronghold); [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Grapeshot Catapult](http://magiccards.info/query?q=Grapeshot Catapult); [Havenwood Battleground](http://magiccards.info/query?q=Havenwood Battleground); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Juxtapose](http://magiccards.info/query?q=Juxtapose); [Meekstone](http://magiccards.info/query?q=Meekstone); [Pentagram of the Ages](http://magiccards.info/query?q=Pentagram of the Ages); [Ruins of Trokair](http://magiccards.info/query?q=Ruins of Trokair); [Skull Catapult](http://magiccards.info/query?q=Skull Catapult); [Soul Net](http://magiccards.info/query?q=Soul Net); [Svyelunite Temple](http://magiccards.info/query?q=Svyelunite Temple); [Torture](http://magiccards.info/query?q=Torture); [Winds of Change](http://magiccards.info/query?q=Winds of Change); [Zur's Weirding](http://magiccards.info/query?q=Zur's Weirding)
 * 6ED: [Agonizing Memories](http://magiccards.info/query?q=Agonizing Memories); [Amber Prison](http://magiccards.info/query?q=Amber Prison); [Derelor](http://magiccards.info/query?q=Derelor); [Dragon Mask](http://magiccards.info/query?q=Dragon Mask); [Dream Cache](http://magiccards.info/query?q=Dream Cache); [Dwarven Ruins](http://magiccards.info/query?q=Dwarven Ruins); [Ebon Stronghold](http://magiccards.info/query?q=Ebon Stronghold); [Final Fortune](http://magiccards.info/query?q=Final Fortune); [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Goblin Recruiter](http://magiccards.info/query?q=Goblin Recruiter); [Grinning Totem](http://magiccards.info/query?q=Grinning Totem); [Havenwood Battleground](http://magiccards.info/query?q=Havenwood Battleground); [Illicit Auction](http://magiccards.info/query?q=Illicit Auction); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Juxtapose](http://magiccards.info/query?q=Juxtapose); [Library of Lat-Nam](http://magiccards.info/query?q=Library of Lat-Nam); [Meekstone](http://magiccards.info/query?q=Meekstone); [Moss Diamond](http://magiccards.info/query?q=Moss Diamond); [Mystic Compass](http://magiccards.info/query?q=Mystic Compass); [Pentagram of the Ages](http://magiccards.info/query?q=Pentagram of the Ages); [Relentless Assault](http://magiccards.info/query?q=Relentless Assault); [Resistance Fighter](http://magiccards.info/query?q=Resistance Fighter); [Rowen](http://magiccards.info/query?q=Rowen); [Ruins of Trokair](http://magiccards.info/query?q=Ruins of Trokair); [Skull Catapult](http://magiccards.info/query?q=Skull Catapult); [Sky Diamond](http://magiccards.info/query?q=Sky Diamond); [Snake Basket](http://magiccards.info/query?q=Snake Basket); [Soul Net](http://magiccards.info/query?q=Soul Net); [Storm Cauldron](http://magiccards.info/query?q=Storm Cauldron); [Svyelunite Temple](http://magiccards.info/query?q=Svyelunite Temple); [Tariff](http://magiccards.info/query?q=Tariff); [Wand of Denial](http://magiccards.info/query?q=Wand of Denial); [Zur's Weirding](http://magiccards.info/query?q=Zur's Weirding)
 * 7ED: [Agonizing Memories](http://magiccards.info/query?q=Agonizing Memories); [Final Fortune](http://magiccards.info/query?q=Final Fortune); [Grapeshot Catapult](http://magiccards.info/query?q=Grapeshot Catapult); [Meekstone](http://magiccards.info/query?q=Meekstone); [Moss Diamond](http://magiccards.info/query?q=Moss Diamond); [Relentless Assault](http://magiccards.info/query?q=Relentless Assault); [Rowen](http://magiccards.info/query?q=Rowen); [Sky Diamond](http://magiccards.info/query?q=Sky Diamond); [Soul Net](http://magiccards.info/query?q=Soul Net); [Storm Cauldron](http://magiccards.info/query?q=Storm Cauldron)
 * 8ED: [Bribery](http://magiccards.info/query?q=Bribery); [Relentless Assault](http://magiccards.info/query?q=Relentless Assault); [Zur's Weirding](http://magiccards.info/query?q=Zur's Weirding)
 * 9ED: [Relentless Assault](http://magiccards.info/query?q=Relentless Assault); [Zur's Weirding](http://magiccards.info/query?q=Zur's Weirding)
 * ALL: [Elvish Ranger](http://magiccards.info/query?q=Elvish Ranger); [Library of Lat-Nam](http://magiccards.info/query?q=Library of Lat-Nam); [Mystic Compass](http://magiccards.info/query?q=Mystic Compass); [Storm Cauldron](http://magiccards.info/query?q=Storm Cauldron)
 * ATQ: [Amulet of Kroog](http://magiccards.info/query?q=Amulet of Kroog); [Grapeshot Catapult](http://magiccards.info/query?q=Grapeshot Catapult); [Mightstone](http://magiccards.info/query?q=Mightstone); [Weakstone](http://magiccards.info/query?q=Weakstone)
 * CMD: [Vulturous Zombie](http://magiccards.info/query?q=Vulturous Zombie)
 * DD2: [Gush](http://magiccards.info/query?q=Gush)
 * DDH: [Ageless Entity](http://magiccards.info/query?q=Ageless Entity); [Dimir Cutpurse](http://magiccards.info/query?q=Dimir Cutpurse)
 * DST: [Ageless Entity](http://magiccards.info/query?q=Ageless Entity)
 * FEM: [Derelor](http://magiccards.info/query?q=Derelor); [Dwarven Ruins](http://magiccards.info/query?q=Dwarven Ruins); [Ebon Stronghold](http://magiccards.info/query?q=Ebon Stronghold); [Havenwood Battleground](http://magiccards.info/query?q=Havenwood Battleground); [Ruins of Trokair](http://magiccards.info/query?q=Ruins of Trokair); [Svyelunite Temple](http://magiccards.info/query?q=Svyelunite Temple)
 * FUT: [Llanowar Augur](http://magiccards.info/query?q=Llanowar Augur)
 * HML: [Torture](http://magiccards.info/query?q=Torture)
 * HOP: [Relentless Assault](http://magiccards.info/query?q=Relentless Assault)
 * ICE: [Centaur Archer](http://magiccards.info/query?q=Centaur Archer); [Pentagram of the Ages](http://magiccards.info/query?q=Pentagram of the Ages); [Skull Catapult](http://magiccards.info/query?q=Skull Catapult); [Zur's Weirding](http://magiccards.info/query?q=Zur's Weirding)
 * LEA: [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Meekstone](http://magiccards.info/query?q=Meekstone); [Soul Net](http://magiccards.info/query?q=Soul Net)
 * LEB: [Glasses of Urza](http://magiccards.info/query?q=Glasses of Urza); [Jade Monolith](http://magiccards.info/query?q=Jade Monolith); [Meekstone](http://magiccards.info/query?q=Meekstone); [Soul Net](http://magiccards.info/query?q=Soul Net)
 * LEG: [Juxtapose](http://magiccards.info/query?q=Juxtapose); [Winds of Change](http://magiccards.info/query?q=Winds of Change)
 * LRW: [Burrenton Forge-Tender](http://magiccards.info/query?q=Burrenton Forge-Tender)
 * MIR: [Amber Prison](http://magiccards.info/query?q=Amber Prison); [Dream Cache](http://magiccards.info/query?q=Dream Cache); [Final Fortune](http://magiccards.info/query?q=Final Fortune); [Grinning Totem](http://magiccards.info/query?q=Grinning Totem); [Illicit Auction](http://magiccards.info/query?q=Illicit Auction); [Moss Diamond](http://magiccards.info/query?q=Moss Diamond); [Sky Diamond](http://magiccards.info/query?q=Sky Diamond)
 * MMQ: [Bribery](http://magiccards.info/query?q=Bribery); [Gush](http://magiccards.info/query?q=Gush); [Hickory Woodlot](http://magiccards.info/query?q=Hickory Woodlot); [Peat Bog](http://magiccards.info/query?q=Peat Bog); [Remote Farm](http://magiccards.info/query?q=Remote Farm); [Sandstone Needle](http://magiccards.info/query?q=Sandstone Needle); [Saprazzan Skerry](http://magiccards.info/query?q=Saprazzan Skerry)
 * MOR: [Unstoppable Ash](http://magiccards.info/query?q=Unstoppable Ash)
 * ODY: [Mystic Enforcer](http://magiccards.info/query?q=Mystic Enforcer); [Rabid Elephant](http://magiccards.info/query?q=Rabid Elephant); [Skyshooter](http://magiccards.info/query?q=Skyshooter); [Springing Tiger](http://magiccards.info/query?q=Springing Tiger); [Terravore](http://magiccards.info/query?q=Terravore)
 * ONS: [Gigapede](http://magiccards.info/query?q=Gigapede)
 * POR: [Anaconda](http://magiccards.info/query?q=Anaconda); [Ancestral Memories](http://magiccards.info/query?q=Ancestral Memories); [Angelic Blessing](http://magiccards.info/query?q=Angelic Blessing); [Archangel](http://magiccards.info/query?q=Archangel); [Ardent Militia](http://magiccards.info/query?q=Ardent Militia); [Armageddon](http://magiccards.info/query?q=Armageddon); [Armored Pegasus](http://magiccards.info/query?q=Armored Pegasus); [Arrogant Vampire](http://magiccards.info/query?q=Arrogant Vampire); [Balance of Power](http://magiccards.info/query?q=Balance of Power); [Blaze](http://magiccards.info/query?q=Blaze); [Blessed Reversal](http://magiccards.info/query?q=Blessed Reversal); [Bog Imp](http://magiccards.info/query?q=Bog Imp); [Bog Raiders](http://magiccards.info/query?q=Bog Raiders); [Bog Wraith](http://magiccards.info/query?q=Bog Wraith); [Border Guard](http://magiccards.info/query?q=Border Guard); [Bull Hippo](http://magiccards.info/query?q=Bull Hippo); [Coral Eel](http://magiccards.info/query?q=Coral Eel); [Desert Drake](http://magiccards.info/query?q=Desert Drake); [Devoted Hero](http://magiccards.info/query?q=Devoted Hero); [Djinn of the Lamp](http://magiccards.info/query?q=Djinn of the Lamp); [Dry Spell](http://magiccards.info/query?q=Dry Spell); [Earthquake](http://magiccards.info/query?q=Earthquake); [Elite Cat Warrior](http://magiccards.info/query?q=Elite Cat Warrior); [Elven Cache](http://magiccards.info/query?q=Elven Cache); [Elvish Ranger](http://magiccards.info/query?q=Elvish Ranger); [Endless Cockroaches](http://magiccards.info/query?q=Endless Cockroaches); [Feral Shadow](http://magiccards.info/query?q=Feral Shadow); [Flashfires](http://magiccards.info/query?q=Flashfires); [Foot Soldiers](http://magiccards.info/query?q=Foot Soldiers); [Giant Octopus](http://magiccards.info/query?q=Giant Octopus); [Giant Spider](http://magiccards.info/query?q=Giant Spider); [Goblin Bully](http://magiccards.info/query?q=Goblin Bully); [Gorilla Warrior](http://magiccards.info/query?q=Gorilla Warrior); [Gravedigger](http://magiccards.info/query?q=Gravedigger); [Grizzly Bears](http://magiccards.info/query?q=Grizzly Bears); [Highland Giant](http://magiccards.info/query?q=Highland Giant); [Hill Giant](http://magiccards.info/query?q=Hill Giant); [Horned Turtle](http://magiccards.info/query?q=Horned Turtle); [Hulking Cyclops](http://magiccards.info/query?q=Hulking Cyclops); [Hurricane](http://magiccards.info/query?q=Hurricane); [Keen-Eyed Archers](http://magiccards.info/query?q=Keen-Eyed Archers); [Knight Errant](http://magiccards.info/query?q=Knight Errant); [Lava Axe](http://magiccards.info/query?q=Lava Axe); [Lizard Warrior](http://magiccards.info/query?q=Lizard Warrior); [Man-o'-War](http://magiccards.info/query?q=Man-o'-War); [Merfolk of the Pearl Trident](http://magiccards.info/query?q=Merfolk of the Pearl Trident); [Mind Rot](http://magiccards.info/query?q=Mind Rot); [Minotaur Warrior](http://magiccards.info/query?q=Minotaur Warrior); [Monstrous Growth](http://magiccards.info/query?q=Monstrous Growth); [Moon Sprite](http://magiccards.info/query?q=Moon Sprite); [Mountain Goat](http://magiccards.info/query?q=Mountain Goat); [Muck Rats](http://magiccards.info/query?q=Muck Rats); [Natural Order](http://magiccards.info/query?q=Natural Order); [Natural Spring](http://magiccards.info/query?q=Natural Spring); [Nature's Lore](http://magiccards.info/query?q=Nature's Lore); [Needle Storm](http://magiccards.info/query?q=Needle Storm); [Panther Warriors](http://magiccards.info/query?q=Panther Warriors); [Phantom Warrior](http://magiccards.info/query?q=Phantom Warrior); [Primeval Force](http://magiccards.info/query?q=Primeval Force); [Prosperity](http://magiccards.info/query?q=Prosperity); [Pyroclasm](http://magiccards.info/query?q=Pyroclasm); [Python](http://magiccards.info/query?q=Python); [Raging Cougar](http://magiccards.info/query?q=Raging Cougar); [Raging Goblin](http://magiccards.info/query?q=Raging Goblin); [Raging Minotaur](http://magiccards.info/query?q=Raging Minotaur); [Rain of Salt](http://magiccards.info/query?q=Rain of Salt); [Rain of Tears](http://magiccards.info/query?q=Rain of Tears); [Raise Dead](http://magiccards.info/query?q=Raise Dead); [Redwood Treefolk](http://magiccards.info/query?q=Redwood Treefolk); [Regal Unicorn](http://magiccards.info/query?q=Regal Unicorn); [Rowan Treefolk](http://magiccards.info/query?q=Rowan Treefolk); [Sacred Nectar](http://magiccards.info/query?q=Sacred Nectar); [Seasoned Marshal](http://magiccards.info/query?q=Seasoned Marshal); [Serpent Warrior](http://magiccards.info/query?q=Serpent Warrior); [Skeletal Crocodile](http://magiccards.info/query?q=Skeletal Crocodile); [Skeletal Snake](http://magiccards.info/query?q=Skeletal Snake); [Snapping Drake](http://magiccards.info/query?q=Snapping Drake); [Spined Wurm](http://magiccards.info/query?q=Spined Wurm); [Spitting Earth](http://magiccards.info/query?q=Spitting Earth); [Spotted Griffin](http://magiccards.info/query?q=Spotted Griffin); [Stalking Tiger](http://magiccards.info/query?q=Stalking Tiger); [Starlit Angel](http://magiccards.info/query?q=Starlit Angel); [Stone Rain](http://magiccards.info/query?q=Stone Rain); [Storm Crow](http://magiccards.info/query?q=Storm Crow); [Summer Bloom](http://magiccards.info/query?q=Summer Bloom); [Sylvan Tutor](http://magiccards.info/query?q=Sylvan Tutor); [Tidal Surge](http://magiccards.info/query?q=Tidal Surge); [Time Ebb](http://magiccards.info/query?q=Time Ebb); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds); [Venerable Monk](http://magiccards.info/query?q=Venerable Monk); [Vengeance](http://magiccards.info/query?q=Vengeance); [Volcanic Dragon](http://magiccards.info/query?q=Volcanic Dragon); [Volcanic Hammer](http://magiccards.info/query?q=Volcanic Hammer); [Wall of Granite](http://magiccards.info/query?q=Wall of Granite); [Wall of Swords](http://magiccards.info/query?q=Wall of Swords); [Whiptail Wurm](http://magiccards.info/query?q=Whiptail Wurm); [Willow Dryad](http://magiccards.info/query?q=Willow Dryad); [Wind Drake](http://magiccards.info/query?q=Wind Drake); [Winds of Change](http://magiccards.info/query?q=Winds of Change); [Winter's Grasp](http://magiccards.info/query?q=Winter's Grasp); [Wood Elves](http://magiccards.info/query?q=Wood Elves); [Wrath of God](http://magiccards.info/query?q=Wrath of God)
 * PO2: [Air Elemental](http://magiccards.info/query?q=Air Elemental); [Alaborn Grenadier](http://magiccards.info/query?q=Alaborn Grenadier); [Alaborn Musketeer](http://magiccards.info/query?q=Alaborn Musketeer); [Alaborn Trooper](http://magiccards.info/query?q=Alaborn Trooper); [Angelic Blessing](http://magiccards.info/query?q=Angelic Blessing); [Angelic Wall](http://magiccards.info/query?q=Angelic Wall); [Angel of Mercy](http://magiccards.info/query?q=Angel of Mercy); [Archangel](http://magiccards.info/query?q=Archangel); [Armageddon](http://magiccards.info/query?q=Armageddon); [Armored Griffin](http://magiccards.info/query?q=Armored Griffin); [Barbtooth Wurm](http://magiccards.info/query?q=Barbtooth Wurm); [Bear Cub](http://magiccards.info/query?q=Bear Cub); [Blaze](http://magiccards.info/query?q=Blaze); [Brimstone Dragon](http://magiccards.info/query?q=Brimstone Dragon); [Coercion](http://magiccards.info/query?q=Coercion); [Cruel Edict](http://magiccards.info/query?q=Cruel Edict); [Dakmor Bat](http://magiccards.info/query?q=Dakmor Bat); [Dakmor Scorpion](http://magiccards.info/query?q=Dakmor Scorpion); [Earthquake](http://magiccards.info/query?q=Earthquake); [Goblin Cavaliers](http://magiccards.info/query?q=Goblin Cavaliers); [Goblin Glider](http://magiccards.info/query?q=Goblin Glider); [Goblin Lore](http://magiccards.info/query?q=Goblin Lore); [Goblin Matron](http://magiccards.info/query?q=Goblin Matron); [Goblin Mountaineer](http://magiccards.info/query?q=Goblin Mountaineer); [Goblin Piker](http://magiccards.info/query?q=Goblin Piker); [Goblin Raider](http://magiccards.info/query?q=Goblin Raider); [Goblin War Strike](http://magiccards.info/query?q=Goblin War Strike); [Golden Bear](http://magiccards.info/query?q=Golden Bear); [Hidden Horror](http://magiccards.info/query?q=Hidden Horror); [Hurricane](http://magiccards.info/query?q=Hurricane); [Lava Axe](http://magiccards.info/query?q=Lava Axe); [Lone Wolf](http://magiccards.info/query?q=Lone Wolf); [Lynx](http://magiccards.info/query?q=Lynx); [Mind Rot](http://magiccards.info/query?q=Mind Rot); [Moaning Spirit](http://magiccards.info/query?q=Moaning Spirit); [Monstrous Growth](http://magiccards.info/query?q=Monstrous Growth); [Muck Rats](http://magiccards.info/query?q=Muck Rats); [Natural Spring](http://magiccards.info/query?q=Natural Spring); [Nature's Lore](http://magiccards.info/query?q=Nature's Lore); [Norwood Archers](http://magiccards.info/query?q=Norwood Archers); [Norwood Ranger](http://magiccards.info/query?q=Norwood Ranger); [Obsidian Giant](http://magiccards.info/query?q=Obsidian Giant); [Ogre Berserker](http://magiccards.info/query?q=Ogre Berserker); [Ogre Taskmaster](http://magiccards.info/query?q=Ogre Taskmaster); [Ogre Warrior](http://magiccards.info/query?q=Ogre Warrior); [Plated Wurm](http://magiccards.info/query?q=Plated Wurm); [Raging Goblin](http://magiccards.info/query?q=Raging Goblin); [Raiding Nightstalker](http://magiccards.info/query?q=Raiding Nightstalker); [Raise Dead](http://magiccards.info/query?q=Raise Dead); [Ravenous Rats](http://magiccards.info/query?q=Ravenous Rats); [Righteous Charge](http://magiccards.info/query?q=Righteous Charge); [River Bear](http://magiccards.info/query?q=River Bear); [Sleight of Hand](http://magiccards.info/query?q=Sleight of Hand); [Spitting Earth](http://magiccards.info/query?q=Spitting Earth); [Stone Rain](http://magiccards.info/query?q=Stone Rain); [Swarm of Rats](http://magiccards.info/query?q=Swarm of Rats); [Talas Air Ship](http://magiccards.info/query?q=Talas Air Ship); [Talas Merchant](http://magiccards.info/query?q=Talas Merchant); [Talas Scout](http://magiccards.info/query?q=Talas Scout); [Temple Acolyte](http://magiccards.info/query?q=Temple Acolyte); [Tidal Surge](http://magiccards.info/query?q=Tidal Surge); [Time Ebb](http://magiccards.info/query?q=Time Ebb); [Tree Monkey](http://magiccards.info/query?q=Tree Monkey); [Tremor](http://magiccards.info/query?q=Tremor); [Trokin High Guard](http://magiccards.info/query?q=Trokin High Guard); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds); [Vampiric Spirit](http://magiccards.info/query?q=Vampiric Spirit); [Vengeance](http://magiccards.info/query?q=Vengeance); [Volcanic Hammer](http://magiccards.info/query?q=Volcanic Hammer); [Volunteer Militia](http://magiccards.info/query?q=Volunteer Militia); [Wildfire](http://magiccards.info/query?q=Wildfire); [Wild Griffin](http://magiccards.info/query?q=Wild Griffin); [Wild Ox](http://magiccards.info/query?q=Wild Ox)
 * PLS: [Cavern Harpy](http://magiccards.info/query?q=Cavern Harpy)
 * PTK: [Relentless Assault](http://magiccards.info/query?q=Relentless Assault)
 * RAV: [Dimir Cutpurse](http://magiccards.info/query?q=Dimir Cutpurse); [Vulturous Zombie](http://magiccards.info/query?q=Vulturous Zombie)
 * SCG: [Sulfuric Vortex](http://magiccards.info/query?q=Sulfuric Vortex)
 * SHM: [Deep-Slumber Titan](http://magiccards.info/query?q=Deep-Slumber Titan); [Godhead of Awe](http://magiccards.info/query?q=Godhead of Awe); [Polluted Bonds](http://magiccards.info/query?q=Polluted Bonds); [Puppeteer Clique](http://magiccards.info/query?q=Puppeteer Clique); [Torture](http://magiccards.info/query?q=Torture)
 * TMP: [Dream Cache](http://magiccards.info/query?q=Dream Cache)
 * TSB: [Grinning Totem](http://magiccards.info/query?q=Grinning Totem); [Mystic Enforcer](http://magiccards.info/query?q=Mystic Enforcer)
 * TSP: [Kaervek the Merciless](http://magiccards.info/query?q=Kaervek the Merciless)
 * VIS: [Dragon Mask](http://magiccards.info/query?q=Dragon Mask); [Goblin Recruiter](http://magiccards.info/query?q=Goblin Recruiter); [Relentless Assault](http://magiccards.info/query?q=Relentless Assault); [Resistance Fighter](http://magiccards.info/query?q=Resistance Fighter); [Rowen](http://magiccards.info/query?q=Rowen); [Snake Basket](http://magiccards.info/query?q=Snake Basket); [Wand of Denial](http://magiccards.info/query?q=Wand of Denial)
 * WTH: [Agonizing Memories](http://magiccards.info/query?q=Agonizing Memories); [Tariff](http://magiccards.info/query?q=Tariff)


### Release 1.3.0 dev2014-05-10v2 (2014/05/18)
* P/T defining static abilities - Fixed that the P/T is also set for the card if it's not a permanent (e.g. fixes that targeting a Nighmare with Margue Burst did always no damage).

* Eidolon of Rhetoric - Fixed not working cast restriction.
* Iroas, God of Victory - Fixed a bug that all damage to controlled creatures was prevented instead only to attacking creatures you control.
* Grand Abolisher - Fixed missing tooltip text.
* Venser, Shaper Savant - Fixed a bug that only creatures instead of all permanents could be targeted.

* Added cards (148):
 * 10E: [Overgrowth](http://magiccards.info/query?q=Overgrowth); [Time Stretch](http://magiccards.info/query?q=Time Stretch)
 * 2ED: [Mana Short](http://magiccards.info/query?q=Mana Short); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * 3ED: [Mana Short](http://magiccards.info/query?q=Mana Short); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * 4ED: [Gaseous Form](http://magiccards.info/query?q=Gaseous Form); [Mana Short](http://magiccards.info/query?q=Mana Short); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Rag Man](http://magiccards.info/query?q=Rag Man); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * 5DN: [Dawn's Reflection](http://magiccards.info/query?q=Dawn's Reflection)
 * 5ED: [Forget](http://magiccards.info/query?q=Forget); [Gaseous Form](http://magiccards.info/query?q=Gaseous Form); [Hecatomb](http://magiccards.info/query?q=Hecatomb); [Mind Warp](http://magiccards.info/query?q=Mind Warp); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Rag Man](http://magiccards.info/query?q=Rag Man); [Recall](http://magiccards.info/query?q=Recall); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * 6ED: [Abduction](http://magiccards.info/query?q=Abduction); [Crystal Vein](http://magiccards.info/query?q=Crystal Vein); [Desertion](http://magiccards.info/query?q=Desertion); [Flash](http://magiccards.info/query?q=Flash); [Forbidden Crypt](http://magiccards.info/query?q=Forbidden Crypt); [Forget](http://magiccards.info/query?q=Forget); [Gaseous Form](http://magiccards.info/query?q=Gaseous Form); [Hecatomb](http://magiccards.info/query?q=Hecatomb); [Mana Short](http://magiccards.info/query?q=Mana Short); [Mind Warp](http://magiccards.info/query?q=Mind Warp); [Painful Memories](http://magiccards.info/query?q=Painful Memories); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Rag Man](http://magiccards.info/query?q=Rag Man); [Recall](http://magiccards.info/query?q=Recall); [Relearn](http://magiccards.info/query?q=Relearn); [Remedy](http://magiccards.info/query?q=Remedy); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage); [Soldevi Sage](http://magiccards.info/query?q=Soldevi Sage)
 * 7ED: [Mana Short](http://magiccards.info/query?q=Mana Short); [Rag Man](http://magiccards.info/query?q=Rag Man); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * 9ED: [Overgrowth](http://magiccards.info/query?q=Overgrowth); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage); [Utopia Tree](http://magiccards.info/query?q=Utopia Tree)
 * ALL: [Soldevi Sage](http://magiccards.info/query?q=Soldevi Sage)
 * ARN: [Old Man of the Sea](http://magiccards.info/query?q=Old Man of the Sea)
 * CMD: [Court Hussar](http://magiccards.info/query?q=Court Hussar); [Dreadship Reef](http://magiccards.info/query?q=Dreadship Reef); [Fungal Reaches](http://magiccards.info/query?q=Fungal Reaches)
 * DDG: [Grasslands](http://magiccards.info/query?q=Grasslands)
 * DDH: [Undermine](http://magiccards.info/query?q=Undermine)
 * DDI: [Flood Plain](http://magiccards.info/query?q=Flood Plain)
 * DIS: [Court Hussar](http://magiccards.info/query?q=Court Hussar)
 * DRK: [Rag Man](http://magiccards.info/query?q=Rag Man)
 * DST: [Flamebreak](http://magiccards.info/query?q=Flamebreak)
 * GPT: [Tin Street Hooligan](http://magiccards.info/query?q=Tin Street Hooligan)
 * HML: [Forget](http://magiccards.info/query?q=Forget)
 * ICE: [Hecatomb](http://magiccards.info/query?q=Hecatomb); [Mind Warp](http://magiccards.info/query?q=Mind Warp); [Power Sink](http://magiccards.info/query?q=Power Sink)
 * INV: [Archaeological Dig](http://magiccards.info/query?q=Archaeological Dig); [Bloodstone Cameo](http://magiccards.info/query?q=Bloodstone Cameo); [Bog Initiate](http://magiccards.info/query?q=Bog Initiate); [Crosis's Attendant](http://magiccards.info/query?q=Crosis's Attendant); [Darigaaz's Attendant](http://magiccards.info/query?q=Darigaaz's Attendant); [Drake-Skull Cameo](http://magiccards.info/query?q=Drake-Skull Cameo); [Dromar's Attendant](http://magiccards.info/query?q=Dromar's Attendant); [Lotus Guardian](http://magiccards.info/query?q=Lotus Guardian); [Nomadic Elf](http://magiccards.info/query?q=Nomadic Elf); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Phyrexian Altar](http://magiccards.info/query?q=Phyrexian Altar); [Phyrexian Lens](http://magiccards.info/query?q=Phyrexian Lens); [Quirion Sentinel](http://magiccards.info/query?q=Quirion Sentinel); [Rith's Attendant](http://magiccards.info/query?q=Rith's Attendant); [Seashell Cameo](http://magiccards.info/query?q=Seashell Cameo); [Tigereye Cameo](http://magiccards.info/query?q=Tigereye Cameo); [Treva's Attendant](http://magiccards.info/query?q=Treva's Attendant); [Troll-Horn Cameo](http://magiccards.info/query?q=Troll-Horn Cameo); [Undermine](http://magiccards.info/query?q=Undermine); [Utopia Tree](http://magiccards.info/query?q=Utopia Tree)
 * JUD: [Hapless Researcher](http://magiccards.info/query?q=Hapless Researcher)
 * LEA: [Mana Short](http://magiccards.info/query?q=Mana Short); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * LEB: [Mana Short](http://magiccards.info/query?q=Mana Short); [Phantasmal Terrain](http://magiccards.info/query?q=Phantasmal Terrain); [Power Sink](http://magiccards.info/query?q=Power Sink); [Reverse Damage](http://magiccards.info/query?q=Reverse Damage)
 * LEG: [Gaseous Form](http://magiccards.info/query?q=Gaseous Form); [Moat](http://magiccards.info/query?q=Moat); [Recall](http://magiccards.info/query?q=Recall)
 * MIR: [Bad River](http://magiccards.info/query?q=Bad River); [Crystal Vein](http://magiccards.info/query?q=Crystal Vein); [Flash](http://magiccards.info/query?q=Flash); [Flood Plain](http://magiccards.info/query?q=Flood Plain); [Forbidden Crypt](http://magiccards.info/query?q=Forbidden Crypt); [Grasslands](http://magiccards.info/query?q=Grasslands); [Mountain Valley](http://magiccards.info/query?q=Mountain Valley); [Painful Memories](http://magiccards.info/query?q=Painful Memories); [Power Sink](http://magiccards.info/query?q=Power Sink); [Rocky Tar Pit](http://magiccards.info/query?q=Rocky Tar Pit); [Teferi's Isle](http://magiccards.info/query?q=Teferi's Isle)
 * MOR: [Murmuring Bosk](http://magiccards.info/query?q=Murmuring Bosk); [Thieves' Fortune](http://magiccards.info/query?q=Thieves' Fortune)
 * NMS: [Accumulated Knowledge](http://magiccards.info/query?q=Accumulated Knowledge); [Flame Rift](http://magiccards.info/query?q=Flame Rift)
 * ODY: [Bog Wreckage](http://magiccards.info/query?q=Bog Wreckage); [Crystal Quarry](http://magiccards.info/query?q=Crystal Quarry); [Darkwater Catacombs](http://magiccards.info/query?q=Darkwater Catacombs); [Deserted Temple](http://magiccards.info/query?q=Deserted Temple); [Mossfire Valley](http://magiccards.info/query?q=Mossfire Valley); [Ravaged Highlands](http://magiccards.info/query?q=Ravaged Highlands); [Seafloor Debris](http://magiccards.info/query?q=Seafloor Debris); [Shadowblood Ridge](http://magiccards.info/query?q=Shadowblood Ridge); [Skycloud Expanse](http://magiccards.info/query?q=Skycloud Expanse); [Sungrass Prairie](http://magiccards.info/query?q=Sungrass Prairie); [Timberland Ruins](http://magiccards.info/query?q=Timberland Ruins); [Time Stretch](http://magiccards.info/query?q=Time Stretch); [Werebear](http://magiccards.info/query?q=Werebear); [Zoologist](http://magiccards.info/query?q=Zoologist)
 * PTK: [Ravages of War](http://magiccards.info/query?q=Ravages of War)
 * RAV: [Bottled Cloister](http://magiccards.info/query?q=Bottled Cloister); [Congregation at Dawn](http://magiccards.info/query?q=Congregation at Dawn)
 * STH: [Overgrowth](http://magiccards.info/query?q=Overgrowth)
 * TMP: [Gaseous Form](http://magiccards.info/query?q=Gaseous Form); [Power Sink](http://magiccards.info/query?q=Power Sink)
 * TSP: [Calciform Pools](http://magiccards.info/query?q=Calciform Pools); [Dreadship Reef](http://magiccards.info/query?q=Dreadship Reef); [Fungal Reaches](http://magiccards.info/query?q=Fungal Reaches); [Sage of Epityr](http://magiccards.info/query?q=Sage of Epityr); [Teferi, Mage of Zhalfir](http://magiccards.info/query?q=Teferi, Mage of Zhalfir)
 * USG: [Power Sink](http://magiccards.info/query?q=Power Sink); [Smokestack](http://magiccards.info/query?q=Smokestack)
 * VIS: [Desertion](http://magiccards.info/query?q=Desertion); [Impulse](http://magiccards.info/query?q=Impulse); [Remedy](http://magiccards.info/query?q=Remedy); [Shrieking Drake](http://magiccards.info/query?q=Shrieking Drake)
 * WTH: [Abduction](http://magiccards.info/query?q=Abduction); [Pendrell Mists](http://magiccards.info/query?q=Pendrell Mists); [Relearn](http://magiccards.info/query?q=Relearn)


### Release 1.3.0 dev2014-05-10
* Deck editor - Improved handling of card removing/adding between deck, sideboard and card selector. During deck building (not in tournament) you can now set the number of cards directly in the quantity column.
* Evoke - Fixed that the check if creature came into play with evoke was always true if it came again to play later when it was evoked before.
* Fix to handle returning effects correct if multiple objects return at the same time (e.g. two creatures with evolve return from exile because two Banisher Priests die by damage to all creatures effect).

* Aegis of the Gods - Fixed toughness from 2 to 1.
* Genju of the Fields fixed that the given triggered ability was wrongly only given one time instead as often the activated ability was used. 
* Goblin Welder - Fixed that the artifact came into play for the owner of the artifact instead of the controller of Goblin Welder.
* Imperial Recruiter - Fixed that the searched cards were put wrongly to battlefield instead to hand.
* Kiki-Jiki, Mirror Breaker - Fixed missing legendary restriction for copy target.
* Orcish Lumberjack - Fixed that the costs are not to sacrifice itself but a forest.
* Raging Ravine fixed that the given triggered ability was wrongly only given one time instead as often the activated ability was used. * Silence the Believers - Fixed game exception.
* Silence the Believers - Fix game exception caused by use.
* Swarmborn Giant - Fixed a bug that locked the game if controller was dealt damage.
* Triton Tactics - Fixed that the delayed effect is only applied in the current turn if possible not also in the next turn, if Triton Tactis was played after combat phase.
* Vampiric Tutor - Fixed that library was not shuffeled after the search.

# Release 1.3.0 dev2014-05-03
* AI player - Fixed a problem that AI uses Sphinx of Jwar Isle ability in an endless loop.
* FlashbackAbility - Fixed that for flashbacked spells additional optional costs did not work (e.g. Buyback, Replicate, Kicker). Fixes also Problems that cost increase effects did not work if spell could be cast with no mana costs (e.g. Trinisphere and card cast with suspend).
* Tournaments -Fixed that a tournament was locked, if a player does not submit a deck in time. An automatically generated deck will be submitted now containing all cards and appropriate amount of land.
* Tournaments - The remaining construction time and duration of the curretn round is now shown on the tournament panel.
* Match Handling - A match now ends without creating more games, if a player runs out of time or looses because of beeing idle for too long.
* Fixed a bug (I believe so) that sometime if a player conceded a game his opponent lost the game and the conceding player won the game.

* Ad Nauseam - Fixed log output of revealed and moved cards.
* Athreos, God of Passage - Fixed that the triggered effect did not work correctly.
* Consign to Dust - Fixed that only creature enchantments could be selected as target.
* Entomb - Fixed that the search was restricted to creatures instead for any card.
* Felhide Petrifier - Added missing Deathtouch ability.
* Laboratory Maniac - Fixed that it makes you also win now (if you draw from empty library) if you don't lose the game for having 0 or less life and have 0 or less life.
* Mortal Obstinacy - Mortal Obstinacy was not sacrificed as the triggered effect was used. Decision to sacrifice Mortal Obstinacy takes place now during resolution instead of while ability goes to stack.
* Oppressive Rays - Fixed that it did not work for blocking of enchanted creature.
* Quarry Colossus - Fixed that card was not moved to the correct position inlibrary.
* Ragemonger - Fixed that cost reduction did not work for hybrid mana.
* Stormchaser Chimera - Fixed that the boost from the activated ability did not work.
* Unexpectedly Absent - Fixed that card was not moved to the correct position inlibrary.
* War-Wing Siren - Add missing Flying ability.

* Added cards (37):
 * ALL: [Kaysa](http://magiccards.info/query?q=Kaysa); [Lord of Tresserhorn](http://magiccards.info/query?q=Lord of Tresserhorn)
 * CSP: [Fury of the Horde](http://magiccards.info/query?q=Fury of the Horde); [Lightning Storm](http://magiccards.info/query?q=Lightning Storm); [Ohran Viper](http://magiccards.info/query?q=Ohran Viper)
 * DDM: [Ohran Viper](http://magiccards.info/query?q=Ohran Viper)
 * GPT: [Gigadrowse](http://magiccards.info/query?q=Gigadrowse); [Leap of Flame](http://magiccards.info/query?q=Leap of Flame); [Pyromatics](http://magiccards.info/query?q=Pyromatics); [Shattering Spree](http://magiccards.info/query?q=Shattering Spree); [Siege of Towers](http://magiccards.info/query?q=Siege of Towers); [Train of Thought](http://magiccards.info/query?q=Train of Thought); [Vacuumelt](http://magiccards.info/query?q=Vacuumelt)
 * INV: [Tsabo Tavoc](http://magiccards.info/query?q=Tsabo Tavoc)
 * JUD: [Flash of Insight](http://magiccards.info/query?q=Flash of Insight)
 * LEG: [Nicol Bolas](http://magiccards.info/query?q=Nicol Bolas); [Reset](http://magiccards.info/query?q=Reset); [Xira Arien](http://magiccards.info/query?q=Xira Arien)
 * LRW: [Ashling the Pilgrim](http://magiccards.info/query?q=Ashling the Pilgrim)
 * MOR: [Ink Dissolver](http://magiccards.info/query?q=Ink Dissolver); [Kithkin Zephyrnaut](http://magiccards.info/query?q=Kithkin Zephyrnaut); [Leaf-Crowned Elder](http://magiccards.info/query?q=Leaf-Crowned Elder); [Mudbutton Clanger](http://magiccards.info/query?q=Mudbutton Clanger); [Nightshade Schemers](http://magiccards.info/query?q=Nightshade Schemers); [Pyroclast Consul](http://magiccards.info/query?q=Pyroclast Consul); [Rage Forger](http://magiccards.info/query?q=Rage Forger); [Sensation Gorger](http://magiccards.info/query?q=Sensation Gorger); [Squeaking Pie Grubfellows](http://magiccards.info/query?q=Squeaking Pie Grubfellows); [Wandering Graybeard](http://magiccards.info/query?q=Wandering Graybeard); [Waterspout Weavers](http://magiccards.info/query?q=Waterspout Weavers); [Winnower Patrol](http://magiccards.info/query?q=Winnower Patrol); [Wolf-Skull Shaman](http://magiccards.info/query?q=Wolf-Skull Shaman)
 * PTK: [Sun Quan, Lord of Wu](http://magiccards.info/query?q=Sun Quan, Lord of Wu)
 * SHM: [Vexing Shusher](http://magiccards.info/query?q=Vexing Shusher)
 * SOK: [Sakura-Tribe Scout](http://magiccards.info/query?q=Sakura-Tribe Scout)
 * TSB: [Nicol Bolas](http://magiccards.info/query?q=Nicol Bolas)
 * TSP: [Conflagrate](http://magiccards.info/query?q=Conflagrate)

### Release 1.3.0 dev2014-04-25
* JOU images can now be downloaded from the image sides.
* Added new image download side with HQ images.
* Workaround for the player handling bug (connection lost xx:xx).

* Dawn to Dusk - Fixed that wrongly only opponent enchantments could be destroyed. Added "from graveyard" to tooltip text of first mode.
* Training Grounds - Fixed bug that locked the game if activated ability of own creature had no mana costs.

### Release 1.3.0 dev2014-03-15
#### RELEASED - MAGE Dev 2014-03-15v13 (2014-04-21)
* Fixed some wrong card numbers of JOU cards. Causing booster creation to add too much rares.
* Consign to Dust - Fixed that no targets could be selected.
* Desecration Plague - Fixed that the spell could wrongly only target enchantment creatures.
* Leonin Iconoclast - Fixed wrong rarity.
* Oppressive Rays - Fixed that the attacking costs haven't to be payed from the owner of the enchanted creature.
* Phalanx Formation - Fixed wrong rarity.
* War-Wing Siren - Fixed wrong casting costs and ability.

#### RELEASED - MAGE Dev 2014-03-15v12 (2014-04-20)
* Fixed wrong card nmbers of some cards (Dicate of Erebos, Kiora's Dismissal, Squelching Leeches, War-Wing Siren.
* Bestow  ability - Fixed that bestow could wrongly be cast with instant timing.
* Akroan Mastiff - Added missing tap cost for its ability.
* Armament of Nyx - Fixed not working damage prevention effect.
* Athreos, God of Passage - Fixed that creature went back to hand if life cost was paid instead as if was not paid.
* Counterflux - Fixed not working "Can't be countered ability".
* Leonin Iconoclast - Fixed spelling error in its name.
* Pin to Earth - Fixed wrong P/T modification values from -0/-6 to -6/-0.
* Slaughter Games - Fixed not working "Can't be countered ability".
* Sundering Titan - Fixed that lands target were wrongly restricted to supertype "Basic".
* Surpreme Verdict - Fixed not working "Can't be countered ability".

#### RELEASED - MAGE Dev 2014-03-15v11 (2014-04-18)
* Added all missing Journey into Nyx cards.

#### FIXES RELEASED - MAGE Dev 2014-03-15v9 (2014-04-18)
* Added 81/165 Journey into Nyx cards.
* Some fixes to game logging.
* Table and finished Match list are sorted more logical now.

* Auriok Champion - Fixed protection ability not working correctly.
* Epic Experiment - Fixed a bug that the Epic Experiment only worked correctly the first time used on server.
* Mystic Crusader - Fixed protection ability not working correctly.
* Spellheart Chimera - Fixed that power / toughness calulation was only made while on battlefield instead correctly in every zone.


#### FIXES RELEASED - MAGE Dev 2014-03-15v9 (2014-04-14)
* Added 57/165 Journey into Nyx cards.
* Countersqall - Fixed that spell controller did not lose the 2 life (fixes #410).
* Extirpate - Fixed bug of moving cards to exile. Now all cards are shown in the exile window.
* JOU Booster temporary are generated with 6 rare 6 uncommon 3 common cards to make it easier to test the already implemented cards with sealed or draft games (because very less commons are previewed yet).
* Some changes to user handling and its logging to narrow down cause of that nasty bug, that breaks sometimes user handling on server.

#### FIXES RELEASED - MAGE Dev 2014-03-15v8 (2014-04-13)
* Added 46/165 Journey into Nyx cards.
* Bestow - Fixed a bug that casting a bestow creature as enchantment aura triggered enters the battlefield events as creatures (e.g. triggering evolve).
* Echo ability - Fixed that echo had not to be paid if permanent came into play by other abilities (e.g. Living End).
* Suspend - Fixed that cards with suspend but without costs (e.g. Living End) could be cast for no costs (without Suspend).
* Faeries count - Fixed some abilities that did not count non creature Faeries permanents (e.g. Spellslutter Sprite).
* Tournament play - Player state set to "Eliminated" as soon as he lost a match in an elimination tournament. Points for a Bye for player are shown immediately. Players finishing the last round are set to Finishedinstead of wating for next round.
* Tournament play - Fixed that player match time was not reset at the beginning of a new tournament round.
* Tournament play - Fixed that AI players were unintended removed from combat at the start of a new tournament round.

* Desecration Demon - Made AI not using the sacrifice ability any more.
* Festercreep - Fixed bug that it dies the moment it was put onto battlefield.
* Kavu Predator - Fixed that the triggered add counter ability did not work.
* Neightveil Spector - Fixed a bug that casting with the Spector exiled Enchantment Auras were not handled correctly.
* Silent Sentinel - Fixed that enchantment returned wrongly tapped onto the battlefield.
* Tezzeret the Seeker - Fixed a bug that the X ability could only search for artifacts with exactly X converted mana costs instead of X or less.
* Toxic Deluge - Fixed that the x costs were not calculated corectly.
* Wrench Mind - Fixed a bug that locked the UI while discarding.


#### FIXES RELEASED - MAGE Dev 2014-03-15v7 (2014-04-05)
* Added simple preference setting to download the card images in the preferred language from magiccards.info.
* Discard - Fixed a bug that forced player to discard the complete hand instead of the defined amount if discarded card was exiled instead of put into graveyard (e.g. Leyline of the Void and Blightning ).
* Split Second - Fixed a bug that if more than one split second card was in the game, the zone of the owning card ould not be retrieved correctly.
* Sacrifice cost - Fixed a bug that made wrongly sacrificing invalid, because sacrificed permanent did not go to graveyard (e.g. Rest in Peace in play).
* Fixed a bug that prevented most continuous effects from recognizing if a permanent made zone changes and so the permanent was considered as a valid target even if the permanent changed zones (e.g. was Cloudshifted).

* Gemstone Mine - Fixed that the sacrifice affect was a triggered ability instead of correctly an effect of the mana ability.
* Golgari Thug - Fixed that card in graveyard was not a mandatory target.
* Runed Halo - Fixed a bug that controlling player had protection from every name.
* Searchlight Geist - Fixed that deathtouch did not end on turns end.

#### FIXES RELEASED - MAGE Dev 2014-03-15v6 (2014-04-01)
* Attacking Planeswalker - Fixed a bug that it was not able to attack a planeswalker that had hexproof.
* Reconnect time (running down from 3 minutes) is now shown for disconneted players on player list and tournament panel. 
* You can now reconnect (during the 3 minutes) to a tournament also if meanwhile a new game (after sideboarding ended) or a new round was started. 
* Conceding the complete match in a tournament can no longer result in a draw, if you won games before. 
* Quitting a tournament does now always end all active games of that quitting player.
* Fixed that after reconnecting to draft /sealed tournament the construct panel was beside game panel wrongly opened again.
* Zombie 2/2 token images - Fixed that token images were not always shown.

* Cabal Coffers - Fixd that the activated ability was no mana ability.
* Vedalken Shackles - Added missing {2} mana cost to activate.
 
#### FIXES RELEASED - MAGE Dev 2014-03-15v5 (2014-03-28)
* Bushido - Fixed a bug that for bushido X (Fumiko, the Lowblood) , the value was not locked in as bushido ability resolved (still a problem with X and Takeno, Samurai Gernal left).
* Fixed a problem that abilities of cards could not be cast /played / activated if they had no mana costs (e.g. Cabal Therapy and Crucible of Worlds).
* Editor / Add Lands - Fixed that land from sets could be selected (e.g. if you played MMA Sealed /Draft), that doesn't have all type of basic lands (e.g. Duel Sets). So sometimes it was not possible to add any type of basic land to the deck for sealed / draft match.
* Fixed a bug of CanBlockOnlyFlyingAbility that prevented other creatures with flying on the battlefield to block (Gloomwidow, Scrapskin Drake, Stormbound Geist, Skywinder Drake, Cloud Elemental, Cloud Sprite, Vaporkin, Welkin Tern).
* Select card window (client) - Fixed a bug that the window (also if reqiured) was closed, if you clicked on the frame of the window (e.g. to resize). Now the window is not closed in this case and can also be resized. However if the target is not set to required, the window is not modal and clicking anywhere beside the window, will still close the window without having made a selection.
* Enlarged View (Client) - Mousewheel down shows now the original image of the source card if used for an ability on stack or select window (Mouswheel up uses like before the text overlay with the ability text).
* Flashback ability - Fixed that flashback abilities with non mana costs (e.g. Cabal Therapy) added the costs wrongly again as additional costs to the tooltip text of the card.

* Ashiok, Nightmare Weaver - Fixed a bug that the first ability did not work after a change recently made.
* Goblin Raider -Removed the Goblin Raider from 9th Edition set becuase it was only released in 9th Edition box set, which is not implemented yet in MAGE* Knight of New Alara - Fixed that Knight got wrongly boost from it's own ability.
* Hallowed Burial - Fixed possible NPE.
* Leyline of the Void - Fixed a bug that also cards could be exiled that go to controllers graveyard.
* Warren Weirding - Fixed that created tokens got haste ability wrongly permanent instead only util end of turn.

#### FIXES RELEASED - MAGE Dev 2014-03-15v4 (2014-03-26)
* Multiplayer "Free for all" games - Fixed a bug that controller of a spell was sometimes affected by effects that should only be applied to opponents (e.g. Mogis, God of Slaughter's triggered ability).
* Variable loyality payment - Fixed a bug that the -X payment of loyality counters was added insted subtracted. Prevented the possibility to announce x loyality counter payment, if already one planeswalker ability was used this turn.
* Player Hexproof - Fixed that the Player Hexproof prevented that the player could be attacked.
* Prowl Ability - Fixed a bug in tooltip txt generation.
* Cycling effects - Added missing reveal effect, added missing reminder text.
* Vivid Lorwyn lands - Fixed enters battlefield ability tooltip text.
* Player types - If you connect to another MAGE server, the available player types are updated now correctly. Removed some redundant update of server information in client.

* Counterbalance - Fixed that the counter effect did not correctly work.
* Goblin Welder - Fixed that second target of Goblin Welder was not handled by AI player.
* Malfegor - Fixed the enters the battlefield triggered ability that did not work correctly.
* Stormtide Leviathan - Fixed that the Islands could not produce U mana. Fixed bug in the attack restriction effect.

#### FIXES RELEASED - MAGE Dev 2014-03-15v3 (2014-03-22)
* Combat blocking - Fixed that blocking of multiple attackers by one creature did not work (e.g. for Guardian of the Gateless).
* Block triggered ability - fixed that creatures or enchantments with triggered abilities that should trigger only once as they or the enchanted creature blocks (also multiple creatures e.g. Guardian of the Gateless) really only trigger once. They triggered wrongly per blocked creature before.
* Fixed possible null pointer exception for EntersBattlefieldAllTriggeredAbility.


* Druids' Repository - Fixed that Druids' Repository was wrongly tapped, if the mana ability was activated.
* Electropotence -  Fixed that it did not trigger for tokens and mana payment is now correctly during resolution.
* Eviscerator - Fixed not working lose life effect. 
* Filthy Cur - Fixed not working lose life effect.
* Master of Cruelties - Fixed that it worked correctly if put attacking onto battlefield by effect (e.g.  Kaalia of the Vast ) during combat. 
* Not of This World - Fixed wrong target describtion. 
* Spell Pierce - Fixed bug that caused "java.lang.ClassCastException: mage.filter.predicate.ObjectPlayer cannot be cast to mage.filter.predicate.ObjectSourcePlayer" error.
* Vampiric Spirit - Fixed not working lose life effect.


#### FIXES RELEASED - MAGE Dev 2014-03-15v2
* Fixed the "can only block flying creatures effect" (e.g. Vaporkin ). It was implemented as replacement effect instead of restriction effect which leads to dead locks in combat if it was forced to block a non flyer.
* Fixed that modes of modal spells resolved also if all targeted modes of a spell had no more legal targets and there were targeted modes (e.g. Cryptic Command). Should also fix same problem for parts of a fused spell.
* Triggered abilities are now posted to the game log with target information and by the time they go to the stack instead of the time they resolve. So targets in graveyard can be read in the log if not recognizable by graphical targets(e.g. Snapcaster Mage ).

* Budoka Gardener - Fixed that ability was targeted but shouldn't. Used new flip effect working correctly with copy effects.
* Serpent Warrior - Fixed that the lose life effect did no work.
* Thoughtseize - Fixed that game lock could happen if target player had no non land cards on hand. 

#### Dev 2014-03-15v1
### Enhancements
* Tooltip window - Window is not forced to close as game state is updated.
* More changes to the game log.
* Split cards are now shown rotated by 90° in the enlarged image view (mousewheel up/dwon).
* Added Born of the Gods URL's for download token images.
* Draft - Added "Quit Tournament" button to draft panel.
* Added more sample decks. 
* Added Elves vs. Goblins, Jace vs. Chandra, Divine vs. Demonic and Garruk vs. Liliana as sets and the already implemented cards for this sets.

### Fixes
* Fixed a bug that during sideboarding the display of the card the mouse hoovered on did stop to show in the big card panel.
* Changes to image handling of copied permanents (image is more often shown now, still some sitautions left the image is not shown).
* Battlefield layout - Permanents getting creatures and vice versa move now always immediately to the correct area / row on the battlefield
* Fixed alternate casting costs of shoal spells (e.g. Blazing Shoal).
* ReturnFromGraveyardToBattlefieldTargetEffect fixed that the target creature came back always under the owner control instead of under control of the controller of the effect (fixed cards: Fated Return, Rise from the Grave, Nighteyes The Desecrator, Debtors' Knell, Grim Return, Ashen Powder, Beacon of Unrest, Reanimate).
* Hideaway - Fixed wrong timing restrictions of playing the with hideaway exiled card.
* Fixed that ThoughtAs effects could be used by any player instead of only the controller of the effect. (Fixes e.g. that Misthollow Griffin could be cast by any player from exile).
* Reworked non mana costs with variable amount. The values have now to be announced before targeting. Fixed some wrong implementations (Firestorm, Myr Battlesphere, Skeletal Scrying).
* Improved handling of enlarged images. Added new mode (mouse wheel down / ALT-s) to show other side of flipped or transformed cards. Added icon for copied cards and possibility to show enlarged original or copied card.
* Flip continiuous effect has now time stamp of time the card flipped so it works also correctly if a copied card flips.
* AI player - Fixed a bug that sometimes valid targets were not taken into account.
* Added missing token image definition Dragon Egg.
* Linux - Fixed that the battlefield popup menu also works when running on a linux system.
* Hideaway - Fixed wrong timing restrictions of playing the with hideaway exiled card.

#### Fixes for specific cards
* Artisan of Kozilek - Fixed that the ability correctly only triggers if the spell is cast.
* Banisher Priest - Fixed a bug that the leaves battlefield event of Banisher Priest was triggered if the return from the exiled creature had a dies or leaves triggered ability on creatures.
* Bojuka Bog - Made target player selection mandatory.
* Chained to the Rocks - Fixed that target was also exiled if Chained to the Rocks was no longer on the battlefield as the exile effect resolves.
* Banisher Priest, Colossal Whale - Fixed that target was wrongly also exiled if source permanent was no more on the battlefield as the exile effect resolves.
* Cavern of Souls - Fixed a bug that caused that every spell could not be countered that was cast using the first (colorless) mana ability.
* Chained to The Rocks - Fixed a bug that the leaves battlefield event of Chained to The Rocks was triggered if the return from the exiled creature had a permanent leaves battlefield triggered ability.
* Colossal Whale - Fixed a bug that the leaves battlefield event of Colossal Whale was triggered if the return from the exiled creature had a dies or leaves triggered ability on creatures.
* Delver Of Secrets - Fixed that the Reveal and to ask player did not happen during the resolving of the abilitys effect.
* Feral Animist - Added this missing card from Dragon's Maze.
* Fire Whip - fixed wrong tap symbol.
* Grand Coliseum - Added missing any mana ability to the land.
* Kormus Bell - Fixed that the effect was wrongly applied to all lands instead of to only swamps.
* Mindslaver - Fixed a bug that instead the cards from opponents hand only your own cards were shown as you switch the displayed hand.
* Murkfiend Liege , Prophet of Kruphix, Quest for Renewal - Changed the untap effects from a triggered ability to a continious rule changing effect not going to stack.
* Not of This World - Fixed cost reduction, tooltip wording and the missing possibility to target also abilities.
* Necrotic Plague - Fixed that the second ability was a ability of the enchanted creature instead of the enchantment. Fixed that the new target creature was choosen during resolution instead of already set on stack.
* Polis Crusher - Fixed that it was possible for enchantment spells to target Polish Crusher. 
* Polis Crusher - Fixed that the targeted enchantment of it's second ability was chosen too late (during resolution now while effect is on the stack).
* Red Elemental Blast - Fixed that it did not work for blue targets.
* Reflecting Pool - Fixed possible NPE.
* Restoration Angel - Made target creature selection mandatory.
* Stoic Rebuttal - Fixed cost reduction, that did not work in a proper way.
* Urborg Syphon-Mage - Fixed that the activated ability could not be activated on battlefield.
* Whip of Erebos - Fixed a bug that if returned creature already left battlefield, the card was still moved to common exile zone (causing e.g. problems with Obzedat, Ghost council).
* Yomiji, Who Bars the Way - Fixed a NPE bug of the triggered ability.

**Added cards (473)**
 * 10E: [Stampeding Wildebeests](http://magiccards.info/query?q=Stampeding Wildebeests); [Vampire Bats](http://magiccards.info/query?q=Vampire Bats)
 * 4ED: [Sylvan Library](http://magiccards.info/query?q=Sylvan Library); [Vampire Bats](http://magiccards.info/query?q=Vampire Bats)
 * 5DN: [Energy Chamber](http://magiccards.info/query?q=Energy Chamber); [Synod Centurion](http://magiccards.info/query?q=Synod Centurion)
 * 5ED: [Nature's Lore](http://magiccards.info/query?q=Nature's Lore); [Sylvan Library](http://magiccards.info/query?q=Sylvan Library); [Vampire Bats](http://magiccards.info/query?q=Vampire Bats)
 * 9ED: [Slate of Ancestry](http://magiccards.info/query?q=Slate of Ancestry)
 * APC: [Consume Strength](http://magiccards.info/query?q=Consume Strength); [Sylvan Messenger](http://magiccards.info/query?q=Sylvan Messenger); [Fire // Ice](http://magiccards.info/query?q=Fire Ice); [Illusion // Reality](http://magiccards.info/query?q=Consume Strength); [Life // Death](http://magiccards.info/query?q=Illusion Reality); [Night // Day](http://magiccards.info/query?q=Night Day); [Order // Chaos](http://magiccards.info/query?q=Order Chaos); 
 * BOK: [Fumiko the Lowblood](http://magiccards.info/query?q=Fumiko the Lowblood); [Goblin Cohort](http://magiccards.info/query?q=Goblin Cohort)
 * CMD: [Insurrection](http://magiccards.info/query?q=Insurrection); [Invigorate](http://magiccards.info/query?q=Invigorate); [Magmatic Force](http://magiccards.info/query?q=Magmatic Force); [Malfegor](http://magiccards.info/query?q=Malfegor); [Sigil Captain](http://magiccards.info/query?q=Sigil Captain); [Syphon Mind](http://magiccards.info/query?q=Syphon Mind)
 * CSP: [Allosaurus Rider](http://magiccards.info/query?q=Allosaurus Rider); [Zur the Enchanter](http://magiccards.info/query?q=Zur the Enchanter)
 * DD2: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Air Elemental](http://magiccards.info/query?q=Air Elemental); [Ancestral Vision](http://magiccards.info/query?q=Ancestral Vision); [Bottle Gnomes](http://magiccards.info/query?q=Bottle Gnomes); [Chandra Nalaar](http://magiccards.info/query?q=Chandra Nalaar); [Chartooth Cougar](http://magiccards.info/query?q=Chartooth Cougar); [Condescend](http://magiccards.info/query?q=Condescend); [Counterspell](http://magiccards.info/query?q=Counterspell); [Daze](http://magiccards.info/query?q=Daze); [Errant Ephemeron](http://magiccards.info/query?q=Errant Ephemeron); [Fact or Fiction](http://magiccards.info/query?q=Fact or Fiction); [Fireball](http://magiccards.info/query?q=Fireball); [Fireblast](http://magiccards.info/query?q=Fireblast); [Firebolt](http://magiccards.info/query?q=Firebolt); [Fireslinger](http://magiccards.info/query?q=Fireslinger); [Flame Javelin](http://magiccards.info/query?q=Flame Javelin); [Flamekin Brawler](http://magiccards.info/query?q=Flamekin Brawler); [Flametongue Kavu](http://magiccards.info/query?q=Flametongue Kavu); [Flamewave Invoker](http://magiccards.info/query?q=Flamewave Invoker); [Furnace Whelp](http://magiccards.info/query?q=Furnace Whelp); [Incinerate](http://magiccards.info/query?q=Incinerate); [Ingot Chewer](http://magiccards.info/query?q=Ingot Chewer); [Inner-Flame Acolyte](http://magiccards.info/query?q=Inner-Flame Acolyte); [Jace Beleren](http://magiccards.info/query?q=Jace Beleren); [Magma Jet](http://magiccards.info/query?q=Magma Jet); [Man-o'-War](http://magiccards.info/query?q=Man-o'-War); [Mind Stone](http://magiccards.info/query?q=Mind Stone); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Pyre Charger](http://magiccards.info/query?q=Pyre Charger); [Rakdos Pit Dragon](http://magiccards.info/query?q=Rakdos Pit Dragon); [Repulse](http://magiccards.info/query?q=Repulse); [Riftwing Cloudskate](http://magiccards.info/query?q=Riftwing Cloudskate); [Seal of Fire](http://magiccards.info/query?q=Seal of Fire); [Slith Firewalker](http://magiccards.info/query?q=Slith Firewalker)
 * DDC: [Abyssal Specter](http://magiccards.info/query?q=Abyssal Specter); [Akroma, Angel of Wrath](http://magiccards.info/query?q=Akroma, Angel of Wrath); [Angelic Benediction](http://magiccards.info/query?q=Angelic Benediction); [Angelic Page](http://magiccards.info/query?q=Angelic Page); [Angelic Protector](http://magiccards.info/query?q=Angelic Protector); [Angel of Mercy](http://magiccards.info/query?q=Angel of Mercy); [Angel's Feather](http://magiccards.info/query?q=Angel's Feather); [Angelsong](http://magiccards.info/query?q=Angelsong); [Barren Moor](http://magiccards.info/query?q=Barren Moor); [Barter in Blood](http://magiccards.info/query?q=Barter in Blood); [Breeding Pit](http://magiccards.info/query?q=Breeding Pit); [Consume Spirit](http://magiccards.info/query?q=Consume Spirit); [Corrupt](http://magiccards.info/query?q=Corrupt); [Cruel Edict](http://magiccards.info/query?q=Cruel Edict); [Daggerclaw Imp](http://magiccards.info/query?q=Daggerclaw Imp); [Dark Banishing](http://magiccards.info/query?q=Dark Banishing); [Dark Ritual](http://magiccards.info/query?q=Dark Ritual); [Demonic Tutor](http://magiccards.info/query?q=Demonic Tutor); [Demon's Horn](http://magiccards.info/query?q=Demon's Horn); [Duress](http://magiccards.info/query?q=Duress); [Dusk Imp](http://magiccards.info/query?q=Dusk Imp); [Fallen Angel](http://magiccards.info/query?q=Fallen Angel); [Healing Salve](http://magiccards.info/query?q=Healing Salve); [Icatian Priest](http://magiccards.info/query?q=Icatian Priest); [Kuro, Pitlord](http://magiccards.info/query?q=Kuro, Pitlord); [Luminous Angel](http://magiccards.info/query?q=Luminous Angel); [Marble Diamond](http://magiccards.info/query?q=Marble Diamond); [Oni Possession](http://magiccards.info/query?q=Oni Possession); [Otherworldly Journey](http://magiccards.info/query?q=Otherworldly Journey); [Overeager Apprentice](http://magiccards.info/query?q=Overeager Apprentice); [Pacifism](http://magiccards.info/query?q=Pacifism); [Reya Dawnbringer](http://magiccards.info/query?q=Reya Dawnbringer); [Secluded Steppe](http://magiccards.info/query?q=Secluded Steppe); [Serra Angel](http://magiccards.info/query?q=Serra Angel); [Serra's Embrace](http://magiccards.info/query?q=Serra's Embrace); [Soot Imp](http://magiccards.info/query?q=Soot Imp); [Souldrinker](http://magiccards.info/query?q=Souldrinker); [Stinkweed Imp](http://magiccards.info/query?q=Stinkweed Imp); [Sustainer of the Realm](http://magiccards.info/query?q=Sustainer of the Realm); [Twilight Shepherd](http://magiccards.info/query?q=Twilight Shepherd); [Unholy Strength](http://magiccards.info/query?q=Unholy Strength); [Venerable Monk](http://magiccards.info/query?q=Venerable Monk)
 * DDD: [Albino Troll](http://magiccards.info/query?q=Albino Troll); [Bad Moon](http://magiccards.info/query?q=Bad Moon); [Basking Rootwalla](http://magiccards.info/query?q=Basking Rootwalla); [Beast](http://magiccards.info/query?q=Beast); [Beast Attack](http://magiccards.info/query?q=Beast Attack); [Blastoderm](http://magiccards.info/query?q=Blastoderm); [Corrupt](http://magiccards.info/query?q=Corrupt); [Deathgreeter](http://magiccards.info/query?q=Deathgreeter); [Drudge Skeletons](http://magiccards.info/query?q=Drudge Skeletons); [Elephant](http://magiccards.info/query?q=Elephant); [Elephant Guide](http://magiccards.info/query?q=Elephant Guide); [Enslave](http://magiccards.info/query?q=Enslave); [Faerie Macabre](http://magiccards.info/query?q=Faerie Macabre); [Fleshbag Marauder](http://magiccards.info/query?q=Fleshbag Marauder); [Garruk Wildspeaker](http://magiccards.info/query?q=Garruk Wildspeaker); [Genju of the Cedars](http://magiccards.info/query?q=Genju of the Cedars); [Genju of the Fens](http://magiccards.info/query?q=Genju of the Fens); [Ghost-Lit Stalker](http://magiccards.info/query?q=Ghost-Lit Stalker); [Giant Growth](http://magiccards.info/query?q=Giant Growth); [Harmonize](http://magiccards.info/query?q=Harmonize); [Hideous End](http://magiccards.info/query?q=Hideous End); [Howling Banshee](http://magiccards.info/query?q=Howling Banshee); [Ichor Slick](http://magiccards.info/query?q=Ichor Slick); [Indrik Stomphowler](http://magiccards.info/query?q=Indrik Stomphowler); [Invigorate](http://magiccards.info/query?q=Invigorate); [Keening Banshee](http://magiccards.info/query?q=Keening Banshee); [Krosan Tusker](http://magiccards.info/query?q=Krosan Tusker); [Lignify](http://magiccards.info/query?q=Lignify); [Liliana Vess](http://magiccards.info/query?q=Liliana Vess); [Mutilate](http://magiccards.info/query?q=Mutilate); [Nature's Lore](http://magiccards.info/query?q=Nature's Lore); [Overrun](http://magiccards.info/query?q=Overrun); [Phyrexian Rager](http://magiccards.info/query?q=Phyrexian Rager); [Plated Slagwurm](http://magiccards.info/query?q=Plated Slagwurm); [Polluted Mire](http://magiccards.info/query?q=Polluted Mire); [Rancor](http://magiccards.info/query?q=Rancor); [Ravenous Baloth](http://magiccards.info/query?q=Ravenous Baloth); [Ravenous Rats](http://magiccards.info/query?q=Ravenous Rats); [Rise from the Grave](http://magiccards.info/query?q=Rise from the Grave); [Rude Awakening](http://magiccards.info/query?q=Rude Awakening); [Serrated Arrows](http://magiccards.info/query?q=Serrated Arrows); [Sign in Blood](http://magiccards.info/query?q=Sign in Blood); [Skeletal Vampire](http://magiccards.info/query?q=Skeletal Vampire); [Slippery Karst](http://magiccards.info/query?q=Slippery Karst); [Snuff Out](http://magiccards.info/query?q=Snuff Out); [Stampeding Wildebeests](http://magiccards.info/query?q=Stampeding Wildebeests); [Tendrils of Corruption](http://magiccards.info/query?q=Tendrils of Corruption); [Treetop Village](http://magiccards.info/query?q=Treetop Village); [Twisted Abomination](http://magiccards.info/query?q=Twisted Abomination); [Urborg Syphon-Mage](http://magiccards.info/query?q=Urborg Syphon-Mage); [Vampire Bats](http://magiccards.info/query?q=Vampire Bats); [Vicious Hunger](http://magiccards.info/query?q=Vicious Hunger); [Vine Trellis](http://magiccards.info/query?q=Vine Trellis); [Wall of Bone](http://magiccards.info/query?q=Wall of Bone); [Wild Mongrel](http://magiccards.info/query?q=Wild Mongrel); [Windstorm](http://magiccards.info/query?q=Windstorm); [Wirewood Savage](http://magiccards.info/query?q=Wirewood Savage)
 * DDF: [Angel of Salvation](http://magiccards.info/query?q=Angel of Salvation); [Arcbound Worker](http://magiccards.info/query?q=Arcbound Worker); [Assembly-Worker](http://magiccards.info/query?q=Assembly-Worker); [Clockwork Hydra](http://magiccards.info/query?q=Clockwork Hydra); [Energy Chamber](http://magiccards.info/query?q=Energy Chamber); [Faerie Mechanist](http://magiccards.info/query?q=Faerie Mechanist); [Foil](http://magiccards.info/query?q=Foil); [Razor Barrier](http://magiccards.info/query?q=Razor Barrier); [Rustic Clachan](http://magiccards.info/query?q=Rustic Clachan); [Serrated Biskelion](http://magiccards.info/query?q=Serrated Biskelion); [Stormfront Riders](http://magiccards.info/query?q=Stormfront Riders); [Swell of Courage](http://magiccards.info/query?q=Swell of Courage); [Synod Centurion](http://magiccards.info/query?q=Synod Centurion)
 * DDL: Basic lands
 * DGM: [Feral Animist](http://magiccards.info/query?q=Feral Animist)
 * EVG: [Akki Coalflinger](http://magiccards.info/query?q=Akki Coalflinger); [Allosaurus Rider](http://magiccards.info/query?q=Allosaurus Rider); [Ambush Commander](http://magiccards.info/query?q=Ambush Commander); [Boggart Shenanigans](http://magiccards.info/query?q=Boggart Shenanigans); [Clickslither](http://magiccards.info/query?q=Clickslither); [Elvish Eulogist](http://magiccards.info/query?q=Elvish Eulogist); [Elvish Harbinger](http://magiccards.info/query?q=Elvish Harbinger); [Elvish Promenade](http://magiccards.info/query?q=Elvish Promenade); [Elvish Warrior](http://magiccards.info/query?q=Elvish Warrior); [Emberwilde Augur](http://magiccards.info/query?q=Emberwilde Augur); [Flamewave Invoker](http://magiccards.info/query?q=Flamewave Invoker); [Forgotten Cave](http://magiccards.info/query?q=Forgotten Cave); [Gempalm Incinerator](http://magiccards.info/query?q=Gempalm Incinerator); [Gempalm Strider](http://magiccards.info/query?q=Gempalm Strider); [Giant Growth](http://magiccards.info/query?q=Giant Growth); [Goblin Burrows](http://magiccards.info/query?q=Goblin Burrows); [Goblin Cohort](http://magiccards.info/query?q=Goblin Cohort); [Goblin Matron](http://magiccards.info/query?q=Goblin Matron); [Goblin Ringleader](http://magiccards.info/query?q=Goblin Ringleader); [Goblin Sledder](http://magiccards.info/query?q=Goblin Sledder); [Goblin Warchief](http://magiccards.info/query?q=Goblin Warchief); [Harmonize](http://magiccards.info/query?q=Harmonize); [Heedless One](http://magiccards.info/query?q=Heedless One); [Ib Halfheart, Goblin Tactician](http://magiccards.info/query?q=Ib Halfheart, Goblin Tactician); [Imperious Perfect](http://magiccards.info/query?q=Imperious Perfect); [Llanowar Elves](http://magiccards.info/query?q=Llanowar Elves); [Lys Alana Huntmaster](http://magiccards.info/query?q=Lys Alana Huntmaster); [Mogg Fanatic](http://magiccards.info/query?q=Mogg Fanatic); [Mogg War Marshal](http://magiccards.info/query?q=Mogg War Marshal); [Moonglove Extract](http://magiccards.info/query?q=Moonglove Extract); [Mudbutton Torchrunner](http://magiccards.info/query?q=Mudbutton Torchrunner); [Raging Goblin](http://magiccards.info/query?q=Raging Goblin); [Reckless One](http://magiccards.info/query?q=Reckless One); [Siege-Gang Commander](http://magiccards.info/query?q=Siege-Gang Commander); [Skirk Drill Sergeant](http://magiccards.info/query?q=Skirk Drill Sergeant); [Skirk Fire Marshal](http://magiccards.info/query?q=Skirk Fire Marshal); [Skirk Prospector](http://magiccards.info/query?q=Skirk Prospector); [Skirk Shaman](http://magiccards.info/query?q=Skirk Shaman); [Slate of Ancestry](http://magiccards.info/query?q=Slate of Ancestry); [Spitting Earth](http://magiccards.info/query?q=Spitting Earth); [Stonewood Invoker](http://magiccards.info/query?q=Stonewood Invoker); [Sylvan Messenger](http://magiccards.info/query?q=Sylvan Messenger); [Tarfire](http://magiccards.info/query?q=Tarfire); [Tar Pitcher](http://magiccards.info/query?q=Tar Pitcher); [Timberwatch Elf](http://magiccards.info/query?q=Timberwatch Elf); [Tranquil Thicket](http://magiccards.info/query?q=Tranquil Thicket); [Voice of the Woods](http://magiccards.info/query?q=Voice of the Woods); [Wellwisher](http://magiccards.info/query?q=Wellwisher); [Wildsize](http://magiccards.info/query?q=Wildsize); [Wirewood Herald](http://magiccards.info/query?q=Wirewood Herald); [Wirewood Lodge](http://magiccards.info/query?q=Wirewood Lodge); [Wirewood Symbiote](http://magiccards.info/query?q=Wirewood Symbiote); [Wood Elves](http://magiccards.info/query?q=Wood Elves); [Wren's Run Vanquisher](http://magiccards.info/query?q=Wren's Run Vanquisher)
 * FUT: [Angel of Salvation](http://magiccards.info/query?q=Angel of Salvation); [Emberwilde Augur](http://magiccards.info/query?q=Emberwilde Augur)
 * GPT: [Debtors' Knell](http://magiccards.info/query?q=Debtors' Knell)
 * HML: [Serrated Arrows](http://magiccards.info/query?q=Serrated Arrows)
 * HOP: Basic lands
 * ICE: [Nature's Lore](http://magiccards.info/query?q=Nature's Lore)
 * INV: [Hypnotic Cloud](http://magiccards.info/query?q=Hypnotic Cloud); [Tsabo's Web](http://magiccards.info/query?q=Tsabo's Web)
 * JUD: [Elephant Guide](http://magiccards.info/query?q=Elephant Guide); [Sylvan Safekeeper](http://magiccards.info/query?q=Sylvan Safekeeper)
 * LEG: [Sylvan Library](http://magiccards.info/query?q=Sylvan Library); [Vampire Bats](http://magiccards.info/query?q=Vampire Bats)
 * LGN: [Clickslither](http://magiccards.info/query?q=Clickslither); [Gempalm Strider](http://magiccards.info/query?q=Gempalm Strider); [Skirk Drill Sergeant](http://magiccards.info/query?q=Skirk Drill Sergeant); [Stonewood Invoker](http://magiccards.info/query?q=Stonewood Invoker); [Timberwatch Elf](http://magiccards.info/query?q=Timberwatch Elf)
 * LRW: [Boggart Shenanigans](http://magiccards.info/query?q=Boggart Shenanigans); [Lignify](http://magiccards.info/query?q=Lignify)
 * MIR: [Phyrexian Dreadnought](http://magiccards.info/query?q=Phyrexian Dreadnought)
 * MMQ: [Invigorate](http://magiccards.info/query?q=Invigorate); [Snuff Out](http://magiccards.info/query?q=Snuff Out); [Unmask](http://magiccards.info/query?q=Unmask)
 * MOR: [Rustic Clachan](http://magiccards.info/query?q=Rustic Clachan); [Swell of Courage](http://magiccards.info/query?q=Swell of Courage)
 * MRD: [Razor Barrier](http://magiccards.info/query?q=Razor Barrier)
 * NMS: [Blastoderm](http://magiccards.info/query?q=Blastoderm); [Reverent Silence](http://magiccards.info/query?q=Reverent Silence); [Skyshroud Cutter](http://magiccards.info/query?q=Skyshroud Cutter)
 * ONS: [Goblin Burrows](http://magiccards.info/query?q=Goblin Burrows); [Goblin Sledder](http://magiccards.info/query?q=Goblin Sledder); [Heedless One](http://magiccards.info/query?q=Heedless One); [Reckless One](http://magiccards.info/query?q=Reckless One); [Skirk Fire Marshal](http://magiccards.info/query?q=Skirk Fire Marshal); [Slate of Ancestry](http://magiccards.info/query?q=Slate of Ancestry); [Voice of the Woods](http://magiccards.info/query?q=Voice of the Woods); [Wellwisher](http://magiccards.info/query?q=Wellwisher); [Wirewood Herald](http://magiccards.info/query?q=Wirewood Herald); [Wirewood Savage](http://magiccards.info/query?q=Wirewood Savage)
 * PC2: Basic lands
 * PCY: [Foil](http://magiccards.info/query?q=Foil)
 * PLC: [Skirk Shaman](http://magiccards.info/query?q=Skirk Shaman); [Stormfront Riders](http://magiccards.info/query?q=Stormfront Riders)
 * PTK: [Alert Shu Infantry](http://magiccards.info/query?q=Alert Shu Infantry); [Ambition's Cost](http://magiccards.info/query?q=Ambition's Cost); [Balance of Power](http://magiccards.info/query?q=Balance of Power); [Barbarian Horde](http://magiccards.info/query?q=Barbarian Horde); [Blaze](http://magiccards.info/query?q=Blaze); [Borrowing 100,000 Arrows](http://magiccards.info/query?q=Borrowing 100,000 Arrows); [Brilliant Plan](http://magiccards.info/query?q=Brilliant Plan); [Coercion](http://magiccards.info/query?q=Coercion); [Famine](http://magiccards.info/query?q=Famine); [Forest Bear](http://magiccards.info/query?q=Forest Bear); [Hua Tuo, Honored Physician](http://magiccards.info/query?q=Hua Tuo, Honored Physician); [Imperial Recruiter](http://magiccards.info/query?q=Imperial Recruiter); [Independent Troops](http://magiccards.info/query?q=Independent Troops); [Kongming, 'Sleeping Dragon'](http://magiccards.info/query?q=Kongming, 'Sleeping Dragon'); [Lone Wolf](http://magiccards.info/query?q=Lone Wolf); [Lu Xun, Scholar General](http://magiccards.info/query?q=Lu Xun, Scholar General); [Meng Huo's Horde](http://magiccards.info/query?q=Meng Huo's Horde); [Mountain Bandit](http://magiccards.info/query?q=Mountain Bandit); [Peach Garden Oath](http://magiccards.info/query?q=Peach Garden Oath); [Renegade Troops](http://magiccards.info/query?q=Renegade Troops); [Shu Elite Infantry](http://magiccards.info/query?q=Shu Elite Infantry); [Shu Foot Soldiers](http://magiccards.info/query?q=Shu Foot Soldiers); [Southern Elephant](http://magiccards.info/query?q=Southern Elephant); [Spoils of Victory](http://magiccards.info/query?q=Spoils of Victory); [Stalking Tiger](http://magiccards.info/query?q=Stalking Tiger); [Stone Rain](http://magiccards.info/query?q=Stone Rain); [Strategic Planning](http://magiccards.info/query?q=Strategic Planning); [Straw Soldiers](http://magiccards.info/query?q=Straw Soldiers); [Taoist Hermit](http://magiccards.info/query?q=Taoist Hermit); [Trained Jackal](http://magiccards.info/query?q=Trained Jackal); [Vengeance](http://magiccards.info/query?q=Vengeance); [Volunteer Militia](http://magiccards.info/query?q=Volunteer Militia); [Wei Infantry](http://magiccards.info/query?q=Wei Infantry); [Wu Infantry](http://magiccards.info/query?q=Wu Infantry); [Zodiac Dog](http://magiccards.info/query?q=Zodiac Dog); [Zodiac Goat](http://magiccards.info/query?q=Zodiac Goat); [Zodiac Horse](http://magiccards.info/query?q=Zodiac Horse); [Zodiac Monkey](http://magiccards.info/query?q=Zodiac Monkey); [Zodiac Ox](http://magiccards.info/query?q=Zodiac Ox); [Zodiac Pig](http://magiccards.info/query?q=Zodiac Pig); [Zodiac Rabbit](http://magiccards.info/query?q=Zodiac Rabbit); [Zodiac Rat](http://magiccards.info/query?q=Zodiac Rat); [Zodiac Rooster](http://magiccards.info/query?q=Zodiac Rooster); [Zodiac Snake](http://magiccards.info/query?q=Zodiac Snake); [Zodiac Tiger](http://magiccards.info/query?q=Zodiac Tiger)
 * SCG: [Ambush Commander](http://magiccards.info/query?q=Ambush Commander)
 * SHM: [Painter's Servant](http://magiccards.info/query?q=Painter's Servant)
 * TMP: [Grindstone](http://magiccards.info/query?q=Grindstone); [Reanimate](http://magiccards.info/query?q=Reanimate)
 * TSB: [Serrated Arrows](http://magiccards.info/query?q=Serrated Arrows)
 * TSP: [Assembly-Worker](http://magiccards.info/query?q=Assembly-Worker); [Clockwork Hydra](http://magiccards.info/query?q=Clockwork Hydra); [Ib Halfheart, Goblin Tactician](http://magiccards.info/query?q=Ib Halfheart, Goblin Tactician); [Jaya Ballard, Task Mage](http://magiccards.info/query?q=Jaya Ballard, Task Mage)
 * VIS: [Stampeding Wildebeests](http://magiccards.info/query?q=Stampeding Wildebeests)
 * WTH: [Null Rod](http://magiccards.info/query?q=Null Rod); [Peacekeeper](http://magiccards.info/query?q=Peacekeeper); [Serrated Biskelion](http://magiccards.info/query?q=Serrated Biskelion)

## Release 1.3.0 dev2014-02-15

This release needs Java 7 to work. Java 6 is no longer supported.

### Enhancements
* New preferences option - To enable game and other sound clips separately.
* New preferences option - To force the ability picker appear for 0 casting costs spells or non mana abilities of permananets that only have tap source costs.
* Waiting for players dialog has a more useful default size.
* Added gain life info to game log. 


### Fixes
* If multiple permanents come to battlefield at the same time, they are aware now of each other. (e.g. useful for enters the battlefield effect of Valakut, the Molten Pinnacle).
 * Fixed a bug that abilities of sacrificed permanents did trigger if the spell they where sacrificed for triggered their triggered ability. (e.g. a Valakut sacrificed for a Scapeshift did still trigger if enough mountains where on the battlefield).
* Fixed some problems with spell target(s) changing effects (e.g. Pyromancer Ascension) concerning spells with multiple modes (e.g. Cryptic Command), amount (e.g. Electrolyze) and single target change.
* Fixed some library search effects that didn't showed the library sorted by name and didn't take search limitations into account (Aven Mindcensor).
* Scry - Fixed that if you play with the top card of library revealed you didn't reveal the next card during scry effect.
* Fixed a bug of defenders that have "can attack as though it didn't have defender" abilities. If the abilitiy was triggered it was applied to all defenders.
* The block check no longer creates a lock if a creature is forced to block a attacking creature that can only be blocked by at least two creatures (It's not handled yet automatically that if you can block with two, you are forced to) .  
* Game log - The announced value for X costs is now posted to the log at a later point in time to avoid posting canceled announcements.
* The user status info is changed. There is now also shown, if a user is currently sideboarding.
* Fixed some token names for images to download.
* Fixed some bugs of cards with destroy effects where the second effect was not applied if the target was not destroyed (e.g. because of indestructibility) but should be applied.
* Fixed a bug that occured if a copied spell was countered and should be moved to another zone as graveyard.

**Cards**
* Acolyte's Reward - Fixed a bug that always were prevented all damage instead only devotion to white amount.
* Curse of Echoes - Fixed a bug, that Curse of Echoes only worked for the first spell the opponent casted
* Felhide Spiritbinder - Fixed a bug that the copied token did not have a supertype (e.g. Legendary).
* Garruk, Caller of Beasts - Fixed that target for second ability was chosen before resolution.
* Kiora, the Crashing Wave - Fixed possible java error of the prevention effect (NPE).
* Marshal's Anthem - Fixed that the creatured were returned to hand instead of correctly to the battlefield.
* Psychic Intrusion - Fixed a bug that the opponent was asked to exile a card fromgraveyard instead of the controller.
* Satyr Firedancer - Fixed that target creature of Satyr Firedancer's triggered ability was selected wrongly at resolution instead as the ability triggered.
* Siren of the Silent Song - Fixed a bug that the controller also wrongly put a card into the graveyard from library.
* Sundering Titan - Fixed that its triggered ability did not trigger as the Titan left the battlefield.
* Xenagos, God of Revels - Fixed that it gave the toughness to the toughness instead of the power.

**Added cards (31)**
 * 10E: [Shunt](http://magiccards.info/query?q=Shunt)
 * 5ED: [Deflection](http://magiccards.info/query?q=Deflection)
 * 6ED: [Deflection](http://magiccards.info/query?q=Deflection)
 * 7ED: [Deflection](http://magiccards.info/query?q=Deflection)
 * 8ED: [Choke](http://magiccards.info/query?q=Choke); [Deflection](http://magiccards.info/query?q=Deflection)
 * ATQ: [Transmute Artifact](http://magiccards.info/query?q=Transmute Artifact)
 * CMD: [Szadek, Lord of Secrets](http://magiccards.info/query?q=Szadek, Lord of Secrets); [Vow of Duty](http://magiccards.info/query?q=Vow of Duty); [Vow of Flight](http://magiccards.info/query?q=Vow of Flight); [Vow of Lightning](http://magiccards.info/query?q=Vow of Lightning); [Vow of Malice](http://magiccards.info/query?q=Vow of Malice); [Vow of Wildness](http://magiccards.info/query?q=Vow of Wildness)
 * DIS: [Momir Vig, Simic Visionary](http://magiccards.info/query?q=Momir Vig, Simic Visionary); [Proclamation of Rebirth](http://magiccards.info/query?q=Proclamation of Rebirth)
 * DST: [Genesis Chamber](http://magiccards.info/query?q=Genesis Chamber); [Shunt](http://magiccards.info/query?q=Shunt)
 * EVE: [Canker Abomination](http://magiccards.info/query?q=Canker Abomination)
 * ICE: [Deflection](http://magiccards.info/query?q=Deflection)
 * LRW: [Dauntless Dourbark](http://magiccards.info/query?q=Dauntless Dourbark); [Nath of the Gilt-Leaf](http://magiccards.info/query?q=Nath of the Gilt-Leaf)
 * PLC: [Imp's Mischief](http://magiccards.info/query?q=Imp's Mischief)
 * RAV: [Sisters of Stone Death](http://magiccards.info/query?q=Sisters of Stone Death); [Szadek, Lord of Secrets](http://magiccards.info/query?q=Szadek, Lord of Secrets)
 * SOK: [Endless Swarm](http://magiccards.info/query?q=Endless Swarm); [Enduring Ideal](http://magiccards.info/query?q=Enduring Ideal); [Eternal Dominion](http://magiccards.info/query?q=Eternal Dominion); [Neverending Torment](http://magiccards.info/query?q=Neverending Torment); [Undying Flames](http://magiccards.info/query?q=Undying Flames)
 * TMP: [Choke](http://magiccards.info/query?q=Choke)
 * TOR: [Ichorid](http://magiccards.info/query?q=Ichorid)

## Release 1.3.0 dev2014-02-03

### Fixes
* Memory Leaks - The memory handling of the client is improved (not finished completely yet but out of memory errors should happen much less frequently or you have to play much longer to let it happen). 
* Chat time - Fixed a bug that the chat time was not updated.
* BestowAbility - Fixed that bestow creature cast fizzled instead to enter battlefield as creature enchantment if target left battlefield before resolve of the bestow ability.
* startServer.sh/startClient.sh are now executable on Linux.
* Changed location of memory arguments in startscripts to work correctly with Oracle/Sun JDK 1.7 version, the memory arguments should be located early in the command line. Should fix errors like: "Exception in thread "main"
Exception: java.lang.OutOfMemoryError thrown from the UncaughtExceptionHandler in thread "main""
* Restoring last sortBy setting in deck editor should work better now.
* AnnihilatorAbility - Fixed possible Java error (NPE).
* Born of the Gods images can now be downloaded normally.

**Cards from Born of the Gods**
* Acolyte's Reward - Fixed that the prevented damage was not dealt to second target.
* Fall of the Hammer - Fixed that both targets got the damage instead correctly only the second.
* Fearsome Temper - Fixed wrong block restriction effect.
* Gild - Added missing choice to the gold token that causes error on use of mana ability.
* Griffin Dreamfinder - Corrected toolt ip text for target.
* Hunter's Prowess - Fixed that damage info was not set for effect leading to NPE.
* Hunter's Prowess - Added missing trample ability.
* Karametra, God of Harvests - Fixed that the land comes into play tapped.
* Nullify - Fixed that Nullify could only counter enchantments instead of creatures.
* Hunter's Prowess - Fixed that no target creature could be selected.
* Mortal's Resolve - Fixed missing target definition.
* Nessian Wilds Ravager - Fight effect did not work properly.
* Ragemonger - Fixed a bug that the casting cost reduction did not work correctly.
* Searing Blood - Fixed missing target definition.
* Servant of Tymaret - Added missing regenerate ability.
* Tromokratis does force defender to block with all or none creatures (it's still probably possible to create locks if you force defenders to block certain creatures).
* Whims of the Fates - Implemented the card logic.

**Other Cards**
* Breaching Hippocamp - Fixed that the target has to be "another" creature.
* Pack Rat - Fixed bug that copy effect did not work if source was removed from battlefield meanwhile.

## Release 1.3.0 dev2014-01-25

### Fixes
* Bestow - Fixed that creature with bestow went to graveyard if enchanted target got protection from a color of the bestow permanent (fixed already on public server).
* Commander - Fixed a bug that if a player lost due to 21 commander damage the message was repeated every time state base effect were checked during the rest of the game of the remaining players (fixed already on public server).

**Cards**
* Curse of Shallow Graves - Fixed that tokens did not enter the battlefield tapped.
* Curse of Shallow Graves - Changed outcome for better AI behaviour.
* Dungeon Geists - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Full Moon's Rise - Fixed that Werewolf creatures you control didn't have trample.
* Helm of Obedience - Added missing sacrifice source and put into play creature effect.
* Joraga Treespeaker - Fixed a bug, that elves did not get the mana ability from Level 5 of the Joraga Treespeaker (caused by wrong handling of continuous effects that added abilities that added abilities).
* Karn Liberated -  Fixed that targets of first and second ability were not mandatory.
* Oloro, Ageless Ascetic - Fixed a bug that second ability did not trigger properly.
* Polukranos, World Eater - Fixed a bug, that the damage made by the targeted creatures did not set the source correctly. So e.g. deathtouch was not applied to Polukranos.
* Shipbreaker Kraken - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Spinal Embrace - Fixed wrong casting costs.
* Thopter Assembly - Fixed the not working triggered ability.
* Tidebinder Mage - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Curse of Shallow Graves - Fixed that tokens did not enter the battlefield tapped.
* Curse of Shallow Graves - Changed outcome for better AI behaviour.
* Dungeon Geists - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Full Moon's Rise - Fixed that Werewolf creatures you control didn't have trample.
* Helm of Obedience - Added missing sacrifice source and put into play creature effect.
* Joraga Treespeaker - Fixed a bug, that elves did not get the mana ability from Level 5 of the Joraga Treespeaker (caused by wrong handling of continuous effects that added abilities that added abilities).
* Karn Liberated -  Fixed that targets of first and second ability were not mandatory.
* Oloro, Ageless Ascetic - Fixed a bug that second ability did not trigger properly.
* Polukranos, World Eater - Fixed a bug, that the damage made by the targeted creatures did not set the source correctly. So e.g. deathtouch was not applied to Polukranos.
* Shipbreaker Kraken - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Spinal Embrace - Fixed wrong casting costs.
* Thopter Assembly - Fixed the not working triggered ability.
* Tidebinder Mage - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.

### Enhancements
* Added the new expansion "Born of the Gods" to the list of sets.
* Added the cards of BNG 162/165. Three cards are not implemented yet.
* Limited Tournaments - Cube format was added (3 prefefined cubes are added). It's not yet possible to use a deck as cube, if you start the tournament, you can only use the cubes installed on the server.
* Added a swiss like format to tournaments, so players are not eliminated after they loss a match. They play against other opponents with about equivalent amount of points.
* Draft - Card images of the dards to select from are displayed now with variable size. 
* Main player lobby - Has a new column to show a short note that the user can set.
* Chat - Added commands to set the user not and to whisper to other users.
* Chat - Some color changes.
* Deckeditor - Moving cards from one zone to another doesn't change the sorting anymore. The sorting is saved to but there are still some minor issued about restoring the saved sort order (fixed in next update).

**Added cards (503)**
 * 10E: [Aven Windreader](http://magiccards.info/query?q=Aven Windreader); [Deluge](http://magiccards.info/query?q=Deluge); [Elven Riders](http://magiccards.info/query?q=Elven Riders); [Furnace of Rath](http://magiccards.info/query?q=Furnace of Rath); [Hurricane](http://magiccards.info/query?q=Hurricane); [Persuasion](http://magiccards.info/query?q=Persuasion); [Stalking Tiger](http://magiccards.info/query?q=Stalking Tiger)
 * 2ED: [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Hurricane](http://magiccards.info/query?q=Hurricane); [Living Lands](http://magiccards.info/query?q=Living Lands)
 * 3ED: [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Dragon Engine](http://magiccards.info/query?q=Dragon Engine); [Hurricane](http://magiccards.info/query?q=Hurricane); [Living Lands](http://magiccards.info/query?q=Living Lands)
 * 4ED: [Abomination](http://magiccards.info/query?q=Abomination); [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Dragon Engine](http://magiccards.info/query?q=Dragon Engine); [Elven Riders](http://magiccards.info/query?q=Elven Riders); [Hurricane](http://magiccards.info/query?q=Hurricane); [Living Lands](http://magiccards.info/query?q=Living Lands); [Nevinyrral's Disk](http://magiccards.info/query?q=Nevinyrral's Disk); [Pradesh Gypsies](http://magiccards.info/query?q=Pradesh Gypsies); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics); [Radjan Spirit](http://magiccards.info/query?q=Radjan Spirit); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds)
 * 5ED: [Ashnod's Altar](http://magiccards.info/query?q=Ashnod's Altar); [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Dragon Engine](http://magiccards.info/query?q=Dragon Engine); [Elder Druid](http://magiccards.info/query?q=Elder Druid); [Elven Riders](http://magiccards.info/query?q=Elven Riders); [Force Spike](http://magiccards.info/query?q=Force Spike); [Goblin Digging Team](http://magiccards.info/query?q=Goblin Digging Team); [Goblin Warrens](http://magiccards.info/query?q=Goblin Warrens); [Hurricane](http://magiccards.info/query?q=Hurricane); [Jalum Tome](http://magiccards.info/query?q=Jalum Tome); [Jokulhaups](http://magiccards.info/query?q=Jokulhaups); [Living Lands](http://magiccards.info/query?q=Living Lands); [Pradesh Gypsies](http://magiccards.info/query?q=Pradesh Gypsies); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics); [Radjan Spirit](http://magiccards.info/query?q=Radjan Spirit); [Seasinger](http://magiccards.info/query?q=Seasinger); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds); [Wyluli Wolf](http://magiccards.info/query?q=Wyluli Wolf)
 * 6ED: [Ashnod's Altar](http://magiccards.info/query?q=Ashnod's Altar); [Charcoal Diamond](http://magiccards.info/query?q=Charcoal Diamond); [Dense Foliage](http://magiccards.info/query?q=Dense Foliage); [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Dragon Engine](http://magiccards.info/query?q=Dragon Engine); [Elder Druid](http://magiccards.info/query?q=Elder Druid); [Elven Riders](http://magiccards.info/query?q=Elven Riders); [Fallow Earth](http://magiccards.info/query?q=Fallow Earth); [Familiar Ground](http://magiccards.info/query?q=Familiar Ground); [Fatal Blow](http://magiccards.info/query?q=Fatal Blow); [Fire Diamond](http://magiccards.info/query?q=Fire Diamond); [Fyndhorn Brownie](http://magiccards.info/query?q=Fyndhorn Brownie); [Goblin Digging Team](http://magiccards.info/query?q=Goblin Digging Team); [Goblin Warrens](http://magiccards.info/query?q=Goblin Warrens); [Gorilla Chieftain](http://magiccards.info/query?q=Gorilla Chieftain); [Hammer of Bogardan](http://magiccards.info/query?q=Hammer of Bogardan); [Hurricane](http://magiccards.info/query?q=Hurricane); [Jalum Tome](http://magiccards.info/query?q=Jalum Tome); [Jokulhaups](http://magiccards.info/query?q=Jokulhaups); [Lead Golem](http://magiccards.info/query?q=Lead Golem); [Living Lands](http://magiccards.info/query?q=Living Lands); [Mana Prism](http://magiccards.info/query?q=Mana Prism); [Marble Diamond](http://magiccards.info/query?q=Marble Diamond); [Nature's Resurgence](http://magiccards.info/query?q=Nature's Resurgence); [Pillage](http://magiccards.info/query?q=Pillage); [Pradesh Gypsies](http://magiccards.info/query?q=Pradesh Gypsies); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics); [Radjan Spirit](http://magiccards.info/query?q=Radjan Spirit); [Reckless Embermage](http://magiccards.info/query?q=Reckless Embermage); [Spitting Drake](http://magiccards.info/query?q=Spitting Drake); [Stalking Tiger](http://magiccards.info/query?q=Stalking Tiger); [Tranquil Grove](http://magiccards.info/query?q=Tranquil Grove); [Tremor](http://magiccards.info/query?q=Tremor); [Uktabi Wildcats](http://magiccards.info/query?q=Uktabi Wildcats); [Unseen Walker](http://magiccards.info/query?q=Unseen Walker); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds); [Vertigo](http://magiccards.info/query?q=Vertigo); [Vitalize](http://magiccards.info/query?q=Vitalize); [Waiting in the Weeds](http://magiccards.info/query?q=Waiting in the Weeds); [Wyluli Wolf](http://magiccards.info/query?q=Wyluli Wolf)
 * 7ED: [Charcoal Diamond](http://magiccards.info/query?q=Charcoal Diamond); [Crypt Rats](http://magiccards.info/query?q=Crypt Rats); [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Elder Druid](http://magiccards.info/query?q=Elder Druid); [Familiar Ground](http://magiccards.info/query?q=Familiar Ground); [Fire Diamond](http://magiccards.info/query?q=Fire Diamond); [Force Spike](http://magiccards.info/query?q=Force Spike); [Goblin Digging Team](http://magiccards.info/query?q=Goblin Digging Team); [Gorilla Chieftain](http://magiccards.info/query?q=Gorilla Chieftain); [Hurricane](http://magiccards.info/query?q=Hurricane); [Jalum Tome](http://magiccards.info/query?q=Jalum Tome); [Marble Diamond](http://magiccards.info/query?q=Marble Diamond); [Nature's Resurgence](http://magiccards.info/query?q=Nature's Resurgence); [Opposition](http://magiccards.info/query?q=Opposition); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics); [Reckless Embermage](http://magiccards.info/query?q=Reckless Embermage); [Tremor](http://magiccards.info/query?q=Tremor); [Uktabi Wildcats](http://magiccards.info/query?q=Uktabi Wildcats); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds)
 * 8ED: [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Eager Cadet](http://magiccards.info/query?q=Eager Cadet); [Enormous Baloth](http://magiccards.info/query?q=Enormous Baloth); [Furnace of Rath](http://magiccards.info/query?q=Furnace of Rath); [Giant Octopus](http://magiccards.info/query?q=Giant Octopus); [Hammer of Bogardan](http://magiccards.info/query?q=Hammer of Bogardan); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics); [Tremor](http://magiccards.info/query?q=Tremor); [Vengeance](http://magiccards.info/query?q=Vengeance); [Viashino Sandstalker](http://magiccards.info/query?q=Viashino Sandstalker); [Vizzerdrix](http://magiccards.info/query?q=Vizzerdrix)
 * 9ED: [Aven Windreader](http://magiccards.info/query?q=Aven Windreader); [Coral Eel](http://magiccards.info/query?q=Coral Eel); [Eager Cadet](http://magiccards.info/query?q=Eager Cadet); [Elvish Bard](http://magiccards.info/query?q=Elvish Bard); [Enormous Baloth](http://magiccards.info/query?q=Enormous Baloth); [Furnace of Rath](http://magiccards.info/query?q=Furnace of Rath); [Giant Octopus](http://magiccards.info/query?q=Giant Octopus); [Goblin Raider](http://magiccards.info/query?q=Goblin Raider); [Index](http://magiccards.info/query?q=Index); [Spined Wurm](http://magiccards.info/query?q=Spined Wurm); [Vengeance](http://magiccards.info/query?q=Vengeance); [Vizzerdrix](http://magiccards.info/query?q=Vizzerdrix)
 * ALL: [Deadly Insect](http://magiccards.info/query?q=Deadly Insect); [Elvish Bard](http://magiccards.info/query?q=Elvish Bard); [Gorilla Chieftain](http://magiccards.info/query?q=Gorilla Chieftain); [Storm Crow](http://magiccards.info/query?q=Storm Crow)
 * ARN: [Wyluli Wolf](http://magiccards.info/query?q=Wyluli Wolf)
 * ATQ: [Ashnod's Altar](http://magiccards.info/query?q=Ashnod's Altar); [Dragon Engine](http://magiccards.info/query?q=Dragon Engine); [Jalum Tome](http://magiccards.info/query?q=Jalum Tome)
 * BNG: [Acolyte's Reward](http://magiccards.info/query?q=Acolyte's Reward); [Aerie Worshippers](http://magiccards.info/query?q=Aerie Worshippers); [Akroan Conscriptor](http://magiccards.info/query?q=Akroan Conscriptor); [Akroan Phalanx](http://magiccards.info/query?q=Akroan Phalanx); [Akroan Skyguard](http://magiccards.info/query?q=Akroan Skyguard); [Arbiter of the Ideal](http://magiccards.info/query?q=Arbiter of the Ideal); [Archetype of Aggression](http://magiccards.info/query?q=Archetype of Aggression); [Archetype of Courage](http://magiccards.info/query?q=Archetype of Courage); [Archetype of Endurance](http://magiccards.info/query?q=Archetype of Endurance); [Archetype of Finality](http://magiccards.info/query?q=Archetype of Finality); [Archetype of Imagination](http://magiccards.info/query?q=Archetype of Imagination); [Ashiok's Adept](http://magiccards.info/query?q=Ashiok's Adept); [Aspect of Hydra](http://magiccards.info/query?q=Aspect of Hydra); [Asphyxiate](http://magiccards.info/query?q=Asphyxiate); [Astral Cornucopia](http://magiccards.info/query?q=Astral Cornucopia); [Bile Blight](http://magiccards.info/query?q=Bile Blight); [Black Oak of Odunos](http://magiccards.info/query?q=Black Oak of Odunos); [Bolt of Keranos](http://magiccards.info/query?q=Bolt of Keranos); [Brimaz, King of Oreskos](http://magiccards.info/query?q=Brimaz, King of Oreskos); [Champion of Stray Souls](http://magiccards.info/query?q=Champion of Stray Souls); [Charging Badger](http://magiccards.info/query?q=Charging Badger); [Chorus of the Tides](http://magiccards.info/query?q=Chorus of the Tides); [Chromanticore](http://magiccards.info/query?q=Chromanticore); [Claim of Erebos](http://magiccards.info/query?q=Claim of Erebos); [Courser of Kruphix](http://magiccards.info/query?q=Courser of Kruphix); [Crypsis](http://magiccards.info/query?q=Crypsis); [Culling Mark](http://magiccards.info/query?q=Culling Mark); [Cyclops of One-Eyed Pass](http://magiccards.info/query?q=Cyclops of One-Eyed Pass); [Dawn to Dusk](http://magiccards.info/query?q=Dawn to Dusk); [Deepwater Hypnotist](http://magiccards.info/query?q=Deepwater Hypnotist); [Divination](http://magiccards.info/query?q=Divination); [Drown in Sorrow](http://magiccards.info/query?q=Drown in Sorrow); [Eater of Hope](http://magiccards.info/query?q=Eater of Hope); [Eidolon of Countless Battles](http://magiccards.info/query?q=Eidolon of Countless Battles); [Elite Skirmisher](http://magiccards.info/query?q=Elite Skirmisher); [Ephara, God of the Polis](http://magiccards.info/query?q=Ephara, God of the Polis); [Ephara's Enlightenment](http://magiccards.info/query?q=Ephara's Enlightenment); [Ephara's Radiance](http://magiccards.info/query?q=Ephara's Radiance); [Epiphany Storm](http://magiccards.info/query?q=Epiphany Storm); [Eternity Snare](http://magiccards.info/query?q=Eternity Snare); [Evanescent Intellect](http://magiccards.info/query?q=Evanescent Intellect); [Everflame Eidolon](http://magiccards.info/query?q=Everflame Eidolon); [Excoriate](http://magiccards.info/query?q=Excoriate); [Eye Gouge](http://magiccards.info/query?q=Eye Gouge); [Fall of the Hammer](http://magiccards.info/query?q=Fall of the Hammer); [Fanatic of Xenagos](http://magiccards.info/query?q=Fanatic of Xenagos); [Fated Conflagration](http://magiccards.info/query?q=Fated Conflagration); [Fated Infatuation](http://magiccards.info/query?q=Fated Infatuation); [Fated Intervention](http://magiccards.info/query?q=Fated Intervention); [Fated Retribution](http://magiccards.info/query?q=Fated Retribution); [Fated Return](http://magiccards.info/query?q=Fated Return); [Fate Unraveler](http://magiccards.info/query?q=Fate Unraveler); [Fearsome Temper](http://magiccards.info/query?q=Fearsome Temper); [Felhide Brawler](http://magiccards.info/query?q=Felhide Brawler); [Felhide Spiritbinder](http://magiccards.info/query?q=Felhide Spiritbinder); [Flame-Wreathed Phoenix](http://magiccards.info/query?q=Flame-Wreathed Phoenix); [Flitterstep Eidolon](http://magiccards.info/query?q=Flitterstep Eidolon); [Floodtide Serpent](http://magiccards.info/query?q=Floodtide Serpent); [Forgestoker Dragon](http://magiccards.info/query?q=Forgestoker Dragon); [Forlorn Pseudamma](http://magiccards.info/query?q=Forlorn Pseudamma); [Forsaken Drifters](http://magiccards.info/query?q=Forsaken Drifters); [Ghostblade Eidolon](http://magiccards.info/query?q=Ghostblade Eidolon); [Gild](http://magiccards.info/query?q=Gild); [Glimpse the Sun God](http://magiccards.info/query?q=Glimpse the Sun God); [God-Favored General](http://magiccards.info/query?q=God-Favored General); [Gorgon's Head](http://magiccards.info/query?q=Gorgon's Head); [Graverobber Spider](http://magiccards.info/query?q=Graverobber Spider); [Great Hart](http://magiccards.info/query?q=Great Hart); [Griffin Dreamfinder](http://magiccards.info/query?q=Griffin Dreamfinder); [Grisly Transformation](http://magiccards.info/query?q=Grisly Transformation); [Herald of Torment](http://magiccards.info/query?q=Herald of Torment); [Heroes' Podium](http://magiccards.info/query?q=Heroes' Podium); [Hero of Iroas](http://magiccards.info/query?q=Hero of Iroas); [Hero of Leina Tower](http://magiccards.info/query?q=Hero of Leina Tower); [Hold at Bay](http://magiccards.info/query?q=Hold at Bay); [Hunter's Prowess](http://magiccards.info/query?q=Hunter's Prowess); [Impetuous Sunchaser](http://magiccards.info/query?q=Impetuous Sunchaser); [Karametra, God of Harvests](http://magiccards.info/query?q=Karametra, God of Harvests); [Karametra's Favor](http://magiccards.info/query?q=Karametra's Favor); [Kiora's Follower](http://magiccards.info/query?q=Kiora's Follower); [Kiora, the Crashing Wave](http://magiccards.info/query?q=Kiora, the Crashing Wave); [Kragma Butcher](http://magiccards.info/query?q=Kragma Butcher); [Kraken of the Straits](http://magiccards.info/query?q=Kraken of the Straits); [Lightning Volley](http://magiccards.info/query?q=Lightning Volley); [Loyal Pegasus](http://magiccards.info/query?q=Loyal Pegasus); [Marshmist Titan](http://magiccards.info/query?q=Marshmist Titan); [Meletis Astronomer](http://magiccards.info/query?q=Meletis Astronomer); [Mindreaver](http://magiccards.info/query?q=Mindreaver); [Mischief and Mayhem](http://magiccards.info/query?q=Mischief and Mayhem); [Mogis, God of Slaughter](http://magiccards.info/query?q=Mogis, God of Slaughter); [Mortal's Ardor](http://magiccards.info/query?q=Mortal's Ardor); [Mortal's Resolve](http://magiccards.info/query?q=Mortal's Resolve); [Necrobite](http://magiccards.info/query?q=Necrobite); [Nessian Demolok](http://magiccards.info/query?q=Nessian Demolok); [Nessian Wilds Ravager](http://magiccards.info/query?q=Nessian Wilds Ravager); [Noble Quarry](http://magiccards.info/query?q=Noble Quarry); [Nullify](http://magiccards.info/query?q=Nullify); [Nyxborn Eidolon](http://magiccards.info/query?q=Nyxborn Eidolon); [Nyxborn Rollicker](http://magiccards.info/query?q=Nyxborn Rollicker); [Nyxborn Shieldmate](http://magiccards.info/query?q=Nyxborn Shieldmate); [Nyxborn Triton](http://magiccards.info/query?q=Nyxborn Triton); [Nyxborn Wolf](http://magiccards.info/query?q=Nyxborn Wolf); [Odunos River Trawler](http://magiccards.info/query?q=Odunos River Trawler); [Oracle of Bones](http://magiccards.info/query?q=Oracle of Bones); [Oracle's Insight](http://magiccards.info/query?q=Oracle's Insight); [Oreskos Sun Guide](http://magiccards.info/query?q=Oreskos Sun Guide); [Ornitharch](http://magiccards.info/query?q=Ornitharch); [Pain Seer](http://magiccards.info/query?q=Pain Seer); [Peregrination](http://magiccards.info/query?q=Peregrination); [Pharagax Giant](http://magiccards.info/query?q=Pharagax Giant); [Phenax, God of Deception](http://magiccards.info/query?q=Phenax, God of Deception); [Pheres-Band Raiders](http://magiccards.info/query?q=Pheres-Band Raiders); [Pheres-Band Tromper](http://magiccards.info/query?q=Pheres-Band Tromper); [Pillar of War](http://magiccards.info/query?q=Pillar of War); [Pinnacle of Rage](http://magiccards.info/query?q=Pinnacle of Rage); [Plea for Guidance](http://magiccards.info/query?q=Plea for Guidance); [Ragemonger](http://magiccards.info/query?q=Ragemonger); [Raised by Wolves](http://magiccards.info/query?q=Raised by Wolves); [Reap What Is Sown](http://magiccards.info/query?q=Reap What Is Sown); [Reckless Reveler](http://magiccards.info/query?q=Reckless Reveler); [Retraction Helix](http://magiccards.info/query?q=Retraction Helix); [Revoke Existence](http://magiccards.info/query?q=Revoke Existence); [Rise to the Challenge](http://magiccards.info/query?q=Rise to the Challenge); [Sanguimancy](http://magiccards.info/query?q=Sanguimancy); [Satyr Firedancer](http://magiccards.info/query?q=Satyr Firedancer); [Satyr Nyx-Smith](http://magiccards.info/query?q=Satyr Nyx-Smith); [Satyr Wayfinder](http://magiccards.info/query?q=Satyr Wayfinder); [Scourge of Skola Vale](http://magiccards.info/query?q=Scourge of Skola Vale); [Scouring Sands](http://magiccards.info/query?q=Scouring Sands); [Searing Blood](http://magiccards.info/query?q=Searing Blood); [Servant of Tymaret](http://magiccards.info/query?q=Servant of Tymaret); [Setessan Oathsworn](http://magiccards.info/query?q=Setessan Oathsworn); [Setessan Starbreaker](http://magiccards.info/query?q=Setessan Starbreaker); [Shrike Harpy](http://magiccards.info/query?q=Shrike Harpy); [Silent Sentinel](http://magiccards.info/query?q=Silent Sentinel); [Siren of the Fanged Coast](http://magiccards.info/query?q=Siren of the Fanged Coast); [Siren of the Silent Song](http://magiccards.info/query?q=Siren of the Silent Song); [Siren Song Lyre](http://magiccards.info/query?q=Siren Song Lyre); [Skyreaping](http://magiccards.info/query?q=Skyreaping); [Snake of the Golden Grove](http://magiccards.info/query?q=Snake of the Golden Grove); [Sphinx's Disciple](http://magiccards.info/query?q=Sphinx's Disciple); [Spirit of the Labyrinth](http://magiccards.info/query?q=Spirit of the Labyrinth); [Spiteful Returned](http://magiccards.info/query?q=Spiteful Returned); [Springleaf Drum](http://magiccards.info/query?q=Springleaf Drum); [Stormcaller of Keranos](http://magiccards.info/query?q=Stormcaller of Keranos); [Stratus Walk](http://magiccards.info/query?q=Stratus Walk); [Sudden Storm](http://magiccards.info/query?q=Sudden Storm); [Sunbond](http://magiccards.info/query?q=Sunbond); [Swordwise Centaur](http://magiccards.info/query?q=Swordwise Centaur); [Temple of Enlightenment](http://magiccards.info/query?q=Temple of Enlightenment); [Temple of Malice](http://magiccards.info/query?q=Temple of Malice); [Temple of Plenty](http://magiccards.info/query?q=Temple of Plenty); [Thassa's Rebuff](http://magiccards.info/query?q=Thassa's Rebuff); [Thunder Brute](http://magiccards.info/query?q=Thunder Brute); [Thunderous Might](http://magiccards.info/query?q=Thunderous Might); [Unravel the AEther](http://magiccards.info/query?q=Unravel the AEther); [Vanguard of Brimaz](http://magiccards.info/query?q=Vanguard of Brimaz); [Vortex Elemental](http://magiccards.info/query?q=Vortex Elemental); [Warchanter of Mogis](http://magiccards.info/query?q=Warchanter of Mogis); [Weight of the Underworld](http://magiccards.info/query?q=Weight of the Underworld); [Whelming Wave](http://magiccards.info/query?q=Whelming Wave); [Xenagos, God of Revels](http://magiccards.info/query?q=Xenagos, God of Revels)
 * C13: [Hada Spy Patrol](http://magiccards.info/query?q=Hada Spy Patrol); [Kazandu Tuskcaller](http://magiccards.info/query?q=Kazandu Tuskcaller)
 * DRK: [Goblin Digging Team](http://magiccards.info/query?q=Goblin Digging Team)
 * EXO: [Cartographer](http://magiccards.info/query?q=Cartographer)
 * FEM: [Goblin Warrens](http://magiccards.info/query?q=Goblin Warrens)
 * FUT: [Phosphorescent Feast](http://magiccards.info/query?q=Phosphorescent Feast); [Shimian Specter](http://magiccards.info/query?q=Shimian Specter)
 * HOP: [Ivy Elemental](http://magiccards.info/query?q=Ivy Elemental); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics)
 * ICE: [Elder Druid](http://magiccards.info/query?q=Elder Druid); [Fyndhorn Brownie](http://magiccards.info/query?q=Fyndhorn Brownie); [Hurricane](http://magiccards.info/query?q=Hurricane); [Jokulhaups](http://magiccards.info/query?q=Jokulhaups); [Vertigo](http://magiccards.info/query?q=Vertigo)
 * INV: [Lobotomy](http://magiccards.info/query?q=Lobotomy); [Tower Drake](http://magiccards.info/query?q=Tower Drake)
 * LEA: [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Hurricane](http://magiccards.info/query?q=Hurricane); [Living Lands](http://magiccards.info/query?q=Living Lands)
 * LEB: [Dingus Egg](http://magiccards.info/query?q=Dingus Egg); [Hurricane](http://magiccards.info/query?q=Hurricane); [Living Lands](http://magiccards.info/query?q=Living Lands)
 * LEG: [Elven Riders](http://magiccards.info/query?q=Elven Riders); [Force Spike](http://magiccards.info/query?q=Force Spike); [Pradesh Gypsies](http://magiccards.info/query?q=Pradesh Gypsies); [Pyrotechnics](http://magiccards.info/query?q=Pyrotechnics); [Radjan Spirit](http://magiccards.info/query?q=Radjan Spirit); [Untamed Wilds](http://magiccards.info/query?q=Untamed Wilds)
 * MIR: [Charcoal Diamond](http://magiccards.info/query?q=Charcoal Diamond); [Fallow Earth](http://magiccards.info/query?q=Fallow Earth); [Fire Diamond](http://magiccards.info/query?q=Fire Diamond); [Lead Golem](http://magiccards.info/query?q=Lead Golem); [Mana Prism](http://magiccards.info/query?q=Mana Prism); [Marble Diamond](http://magiccards.info/query?q=Marble Diamond); [Reckless Embermage](http://magiccards.info/query?q=Reckless Embermage); [Stalking Tiger](http://magiccards.info/query?q=Stalking Tiger); [Uktabi Wildcats](http://magiccards.info/query?q=Uktabi Wildcats); [Unseen Walker](http://magiccards.info/query?q=Unseen Walker); [Waiting in the Weeds](http://magiccards.info/query?q=Waiting in the Weeds)
 * MMQ: [Tremor](http://magiccards.info/query?q=Tremor)
 * ODY: [Aboshan, Cephalid Emperor](http://magiccards.info/query?q=Aboshan, Cephalid Emperor); [Aboshan's Desire](http://magiccards.info/query?q=Aboshan's Desire); [Amugaba](http://magiccards.info/query?q=Amugaba); [Aven Smokeweaver](http://magiccards.info/query?q=Aven Smokeweaver); [Aven Windreader](http://magiccards.info/query?q=Aven Windreader); [Balshan Beguiler](http://magiccards.info/query?q=Balshan Beguiler); [Balshan Griffin](http://magiccards.info/query?q=Balshan Griffin); [Beast Attack](http://magiccards.info/query?q=Beast Attack); [Cartographer](http://magiccards.info/query?q=Cartographer); [Cephalid Looter](http://magiccards.info/query?q=Cephalid Looter); [Cephalid Retainer](http://magiccards.info/query?q=Cephalid Retainer); [Cephalid Scout](http://magiccards.info/query?q=Cephalid Scout); [Chamber of Manipulation](http://magiccards.info/query?q=Chamber of Manipulation); [Chatter of the Squirrel](http://magiccards.info/query?q=Chatter of the Squirrel); [Chlorophant](http://magiccards.info/query?q=Chlorophant); [Coffin Purge](http://magiccards.info/query?q=Coffin Purge); [Cognivore](http://magiccards.info/query?q=Cognivore); [Crashing Centaur](http://magiccards.info/query?q=Crashing Centaur); [Deluge](http://magiccards.info/query?q=Deluge); [Dematerialize](http://magiccards.info/query?q=Dematerialize); [Devoted Caretaker](http://magiccards.info/query?q=Devoted Caretaker); [Divert](http://magiccards.info/query?q=Divert); [Dreamwinder](http://magiccards.info/query?q=Dreamwinder); [Escape Artist](http://magiccards.info/query?q=Escape Artist); [Extract](http://magiccards.info/query?q=Extract); [Fervent Denial](http://magiccards.info/query?q=Fervent Denial); [Frightcrawler](http://magiccards.info/query?q=Frightcrawler); [Immobilizing Ink](http://magiccards.info/query?q=Immobilizing Ink); [Ivy Elemental](http://magiccards.info/query?q=Ivy Elemental); [Laquatus's Creativity](http://magiccards.info/query?q=Laquatus's Creativity); [Lieutenant Kirtar](http://magiccards.info/query?q=Lieutenant Kirtar); [Luminous Guardian](http://magiccards.info/query?q=Luminous Guardian); [Master Apothecary](http://magiccards.info/query?q=Master Apothecary); [Mystic Crusader](http://magiccards.info/query?q=Mystic Crusader); [Mystic Penitent](http://magiccards.info/query?q=Mystic Penitent); [Mystic Visionary](http://magiccards.info/query?q=Mystic Visionary); [Mystic Zealot](http://magiccards.info/query?q=Mystic Zealot); [Nantuko Mentor](http://magiccards.info/query?q=Nantuko Mentor); [Nomad Decoy](http://magiccards.info/query?q=Nomad Decoy); [Nut Collector](http://magiccards.info/query?q=Nut Collector); [Obstinate Familiar](http://magiccards.info/query?q=Obstinate Familiar); [Pardic Miner](http://magiccards.info/query?q=Pardic Miner); [Patrol Hound](http://magiccards.info/query?q=Patrol Hound); [Persuasion](http://magiccards.info/query?q=Persuasion); [Pianna, Nomad Captain](http://magiccards.info/query?q=Pianna, Nomad Captain); [Pilgrim of Justice](http://magiccards.info/query?q=Pilgrim of Justice); [Pilgrim of Virtue](http://magiccards.info/query?q=Pilgrim of Virtue); [Primal Frenzy](http://magiccards.info/query?q=Primal Frenzy); [Psionic Gift](http://magiccards.info/query?q=Psionic Gift); [Pulsating Illusion](http://magiccards.info/query?q=Pulsating Illusion); [Ray of Distortion](http://magiccards.info/query?q=Ray of Distortion); [Recoup](http://magiccards.info/query?q=Recoup); [Refresh](http://magiccards.info/query?q=Refresh); [Repel](http://magiccards.info/query?q=Repel); [Resilient Wanderer](http://magiccards.info/query?q=Resilient Wanderer); [Sacred Rites](http://magiccards.info/query?q=Sacred Rites); [Savage Firecat](http://magiccards.info/query?q=Savage Firecat); [Second Thoughts](http://magiccards.info/query?q=Second Thoughts); [Seton, Krosan Protector](http://magiccards.info/query?q=Seton, Krosan Protector); [Shelter](http://magiccards.info/query?q=Shelter); [Shower of Coals](http://magiccards.info/query?q=Shower of Coals); [Soulcatcher](http://magiccards.info/query?q=Soulcatcher); [Spark Mage](http://magiccards.info/query?q=Spark Mage); [Spiritualize](http://magiccards.info/query?q=Spiritualize); [Syncopate](http://magiccards.info/query?q=Syncopate); [Testament of Faith](http://magiccards.info/query?q=Testament of Faith); [Thermal Blast](http://magiccards.info/query?q=Thermal Blast); [Tireless Tribe](http://magiccards.info/query?q=Tireless Tribe); [Touch of Invisibility](http://magiccards.info/query?q=Touch of Invisibility); [Tremble](http://magiccards.info/query?q=Tremble); [Volcanic Spray](http://magiccards.info/query?q=Volcanic Spray); [Volley of Boulders](http://magiccards.info/query?q=Volley of Boulders); [Wayward Angel](http://magiccards.info/query?q=Wayward Angel); [Whipkeeper](http://magiccards.info/query?q=Whipkeeper); [Whispering Shade](http://magiccards.info/query?q=Whispering Shade); [Zombie Cannibal](http://magiccards.info/query?q=Zombie Cannibal)
 * ONS: [Elven Riders](http://magiccards.info/query?q=Elven Riders); [Grand Coliseum](http://magiccards.info/query?q=Grand Coliseum); [Taunting Elf](http://magiccards.info/query?q=Taunting Elf)
 * PLC: [Battering Sliver](http://magiccards.info/query?q=Battering Sliver); [Darkheart Sliver](http://magiccards.info/query?q=Darkheart Sliver); [Necrotic Sliver](http://magiccards.info/query?q=Necrotic Sliver); [Poultice Sliver](http://magiccards.info/query?q=Poultice Sliver); [Reflex Sliver](http://magiccards.info/query?q=Reflex Sliver)
 * SHM: [Barrenton Medic](http://magiccards.info/query?q=Barrenton Medic); [Greater Auramancy](http://magiccards.info/query?q=Greater Auramancy); [Inquisitor's Snare](http://magiccards.info/query?q=Inquisitor's Snare); [Kinscaer Harpoonist](http://magiccards.info/query?q=Kinscaer Harpoonist); [Knacksaw Clique](http://magiccards.info/query?q=Knacksaw Clique); [Leech Bonder](http://magiccards.info/query?q=Leech Bonder); [Merrow Wavebreakers](http://magiccards.info/query?q=Merrow Wavebreakers); [Pale Wayfarer](http://magiccards.info/query?q=Pale Wayfarer)
 * SOK: [Ghost-Lit Nourisher](http://magiccards.info/query?q=Ghost-Lit Nourisher); [Ghost-Lit Raider](http://magiccards.info/query?q=Ghost-Lit Raider); [Ghost-Lit Redeemer](http://magiccards.info/query?q=Ghost-Lit Redeemer); [Ghost-Lit Stalker](http://magiccards.info/query?q=Ghost-Lit Stalker); [Ghost-Lit Warder](http://magiccards.info/query?q=Ghost-Lit Warder); [Shinen of Fear's Chill](http://magiccards.info/query?q=Shinen of Fear's Chill); [Shinen of Flight's Wings](http://magiccards.info/query?q=Shinen of Flight's Wings); [Shinen of Fury's Fire](http://magiccards.info/query?q=Shinen of Fury's Fire); [Shinen of Life's Roar](http://magiccards.info/query?q=Shinen of Life's Roar); [Shinen of Stars' Light](http://magiccards.info/query?q=Shinen of Stars' Light)
 * STH: [Acidic Sliver](http://magiccards.info/query?q=Acidic Sliver); [Sliver Queen](http://magiccards.info/query?q=Sliver Queen); [Soltari Champion](http://magiccards.info/query?q=Soltari Champion); [Spined Sliver](http://magiccards.info/query?q=Spined Sliver); [Victual Sliver](http://magiccards.info/query?q=Victual Sliver)
 * TOR: [Pay No Heed](http://magiccards.info/query?q=Pay No Heed)
 * TSB: [Spined Sliver](http://magiccards.info/query?q=Spined Sliver)
 * TSP: [Eternity Snare](http://magiccards.info/query?q=Eternity Snare); [Gemhide Sliver](http://magiccards.info/query?q=Gemhide Sliver); [Might Sliver](http://magiccards.info/query?q=Might Sliver); [Spinneret Sliver](http://magiccards.info/query?q=Spinneret Sliver); [Vampiric Sliver](http://magiccards.info/query?q=Vampiric Sliver); [Wheel of Fate](http://magiccards.info/query?q=Wheel of Fate)
 * UDS: [Opposition](http://magiccards.info/query?q=Opposition); [Taunting Elf](http://magiccards.info/query?q=Taunting Elf)
 * VIS: [Spitting Drake](http://magiccards.info/query?q=Spitting Drake); [Tremor](http://magiccards.info/query?q=Tremor)
 * WTH: [Dense Foliage](http://magiccards.info/query?q=Dense Foliage); [Familiar Ground](http://magiccards.info/query?q=Familiar Ground); [Fatal Blow](http://magiccards.info/query?q=Fatal Blow); [Nature's Resurgence](http://magiccards.info/query?q=Nature's Resurgence); [Tranquil Grove](http://magiccards.info/query?q=Tranquil Grove); [Vitalize](http://magiccards.info/query?q=Vitalize)
 bornofthegods/TokenAndCounters: 
