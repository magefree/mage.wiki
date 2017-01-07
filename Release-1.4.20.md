### Release 1.4.20v0 (2017-01-08)

**NEW FEATURES**

* Added complete set Aether Revolt.
* Allow appending from the clipboard in deck editor to an existing deck.

**FIXES**

* Added logic to remove control effects that refer to permanents of a player that leaves the game.
* Fixed that selecting no target players let fizzle the spell (e.g. Wheel and Deal).
* Fixed a problem that selecting cards in hand or libraray could unintended trigger "becomes the target of a spell or ability" abilities.
* Fixed a problem that Dwarven Recruiter, Goblin Recruiter or Scouting Trek searched for the wrong subtype.
* Fixed that special actions (e.g. delve mana payment) were handled correctly if a player plays a turn for another player.
* Fixed a problem that Emblems created by permanents where its owner left the game caused errors in clients. Some handling cganges of emblems.
* Fixed a problem of AI target handling (e.g. for Precursor Golem)

**CARD FIXES**

* Debt to the Deathless - Fixed that it wrongly did damage to opponents instead of life loss.
* Eye of the Storm - Fixed possible endless loop.
* Gilded Drake - Fixed possible null pointer exception.
* Hardened Scales - Fixed that the counter was only added if at least one counter was added originally.
* Manifold Insights - Fixed possible endless loop.
* Marionette Master and Mortis Dogs, fixed that power below 0 caused life gain.
* Pia's Revolution - Fixed that it wrongly triggered for artifacts from other players.
* Recuperate - Fixed that now gains life for the spell controller works as it should.
* Sacred Ground - Fixed that the Sacred Ground effect did also move the land if it was removed from graveyard since the ability triggered.
* Tel-Jilad Wolf - Fixed that the ability triggered for all creatures not only artifact creatures (fixed #2738).
* Trasios, Triton Hero - Fixed that ability was not correctly putting reveled lands into play tapped.
* Uncle Istvan - Fixed a bug that all damage instead of only damage from creatures was prevented.
* Wild Pair - Fixed that it also triggered for creatures cast from opponents.
* Wrexial, the Risen Deep - Fixed a problem that prevented selecting the card from graveyard.

Starwars (custom set):
* Fulfill Contract - Fixed that the spell created an error.
* Show of Dominance - Fixed a bug that toughness instead of power was used to select creature.

**Added cards (202)** 

[Aegis Automaton](http://magiccards.info/query?q=Aegis Automaton)<br>
[Aerial Modification](http://magiccards.info/query?q=Aerial Modification)<br>
[Aeronaut Admiral](http://magiccards.info/query?q=Aeronaut Admiral)<br>
[Aether Chaser](http://magiccards.info/query?q=Aether Chaser)<br>
[Aether Herder](http://magiccards.info/query?q=Aether Herder)<br>
[Aether Inspector](http://magiccards.info/query?q=Aether Inspector)<br>
[Aether Poisoner](http://magiccards.info/query?q=Aether Poisoner)<br>
[Aether Swooper](http://magiccards.info/query?q=Aether Swooper)<br>
[Aethergeode Miner](http://magiccards.info/query?q=Aethergeode Miner)<br>
[Aethersphere Harvester](http://magiccards.info/query?q=Aethersphere Harvester)<br>
[Aetherstream Leopard](http://magiccards.info/query?q=Aetherstream Leopard)<br>
[Aethertide Whale](http://magiccards.info/query?q=Aethertide Whale)<br>
[Aetherwind Basker](http://magiccards.info/query?q=Aetherwind Basker)<br>
[Aid From The Cowl](http://magiccards.info/query?q=Aid From The Cowl)<br>
[Airdrop Aeronauts](http://magiccards.info/query?q=Airdrop Aeronauts)<br>
[Ajanis Aid](http://magiccards.info/query?q=Ajanis Aid)<br>
[Ajanis Comrade](http://magiccards.info/query?q=Ajanis Comrade)<br>
[Alley Evasion](http://magiccards.info/query?q=Alley Evasion)<br>
[Alley Strangler](http://magiccards.info/query?q=Alley Strangler)<br>
[Audacious Infiltrator](http://magiccards.info/query?q=Audacious Infiltrator)<br>
[Augmenting Automaton](http://magiccards.info/query?q=Augmenting Automaton)<br>
[Awe Strike](http://magiccards.info/query?q=Awe Strike)<br>
[Baral Chief Of Compliance](http://magiccards.info/query?q=Baral Chief Of Compliance)<br>
[Barals Expertise](http://magiccards.info/query?q=Barals Expertise)<br>
[Barricade Breaker](http://magiccards.info/query?q=Barricade Breaker)<br>
[Bastion Enforcer](http://magiccards.info/query?q=Bastion Enforcer)<br>
[Bastion Inventor](http://magiccards.info/query?q=Bastion Inventor)<br>
[Battle At The Bridge](http://magiccards.info/query?q=Battle At The Bridge)<br>
[Brainwash](http://magiccards.info/query?q=Brainwash)<br>
[Cagemail](http://magiccards.info/query?q=Cagemail)<br>
[Call For Unity](http://magiccards.info/query?q=Call For Unity)<br>
[Carapace](http://magiccards.info/query?q=Carapace)<br>
[Caught In The Brights](http://magiccards.info/query?q=Caught In The Brights)<br>
[Chandras Revolution](http://magiccards.info/query?q=Chandras Revolution)<br>
[Cogwork Assembler](http://magiccards.info/query?q=Cogwork Assembler)<br>
[Consulate Dreadnought](http://magiccards.info/query?q=Consulate Dreadnought)<br>
[Consulate Turret](http://magiccards.info/query?q=Consulate Turret)<br>
[Countless Gears Renegade](http://magiccards.info/query?q=Countless Gears Renegade)<br>
[Crackdown Construct](http://magiccards.info/query?q=Crackdown Construct)<br>
[Cruel Finality](http://magiccards.info/query?q=Cruel Finality)<br>
[Cyclopean Tomb](http://magiccards.info/query?q=Cyclopean Tomb)<br>
[Daredevil Dragster](http://magiccards.info/query?q=Daredevil Dragster)<br>
[Daring Demolition](http://magiccards.info/query?q=Daring Demolition)<br>
[Dark Suspicions](http://magiccards.info/query?q=Dark Suspicions)<br>
[Dawnfeather Eagle](http://magiccards.info/query?q=Dawnfeather Eagle)<br>
[Deadeye Harpooner](http://magiccards.info/query?q=Deadeye Harpooner)<br>
[Deadly Designs](http://magiccards.info/query?q=Deadly Designs)<br>
[Decommission](http://magiccards.info/query?q=Decommission)<br>
[Defiant Salvager](http://magiccards.info/query?q=Defiant Salvager)<br>
[Deft Dismissal](http://magiccards.info/query?q=Deft Dismissal)<br>
[Destructive Tampering](http://magiccards.info/query?q=Destructive Tampering)<br>
[Dispersal Technician](http://magiccards.info/query?q=Dispersal Technician)<br>
[Dralnus Crusade](http://magiccards.info/query?q=Dralnus Crusade)<br>
[Druid Of The Cowl](http://magiccards.info/query?q=Druid Of The Cowl)<br>
[Efficient Construction](http://magiccards.info/query?q=Efficient Construction)<br>
[Embraal Gear Smasher](http://magiccards.info/query?q=Embraal Gear Smasher)<br>
[Enraged Giant](http://magiccards.info/query?q=Enraged Giant)<br>
[Exquisite Archangel](http://magiccards.info/query?q=Exquisite Archangel)<br>
[Fang Of The Pack](http://magiccards.info/query?q=Fang Of The Pack)<br>
[Fatal Push](http://magiccards.info/query?q=Fatal Push)<br>
[Felidar Guardian](http://magiccards.info/query?q=Felidar Guardian)<br>
[Fen Hauler](http://magiccards.info/query?q=Fen Hauler)<br>
[Filigree Crawler](http://magiccards.info/query?q=Filigree Crawler)<br>
[Foundry Assembler](http://magiccards.info/query?q=Foundry Assembler)<br>
[Foundry Hornet](http://magiccards.info/query?q=Foundry Hornet)<br>
[Fourth Bridge Prowler](http://magiccards.info/query?q=Fourth Bridge Prowler)<br>
[Freejam Regent](http://magiccards.info/query?q=Freejam Regent)<br>
[Frontline Rebel](http://magiccards.info/query?q=Frontline Rebel)<br>
[Ghirapur Osprey](http://magiccards.info/query?q=Ghirapur Osprey)<br>
[Gifted Aetherborn](http://magiccards.info/query?q=Gifted Aetherborn)<br>
[Glint Sleeve Siphoner](http://magiccards.info/query?q=Glint Sleeve Siphoner)<br>
[Gontis Aether Heart](http://magiccards.info/query?q=Gontis Aether Heart)<br>
[Gontis Machinations](http://magiccards.info/query?q=Gontis Machinations)<br>
[Greenbelt Rampager](http://magiccards.info/query?q=Greenbelt Rampager)<br>
[Greenwheel Liberator](http://magiccards.info/query?q=Greenwheel Liberator)<br>
[Gremlin Infestation](http://magiccards.info/query?q=Gremlin Infestation)<br>
[Hall Of Gemstone](http://magiccards.info/query?q=Hall Of Gemstone)<br>
[Harsh Judgment](http://magiccards.info/query?q=Harsh Judgment)<br>
[Heart Of Kiran](http://magiccards.info/query?q=Heart Of Kiran)<br>
[Heartseeker](http://magiccards.info/query?q=Heartseeker)<br>
[Herald Of Anguish](http://magiccards.info/query?q=Herald Of Anguish)<br>
[Heroic Intervention](http://magiccards.info/query?q=Heroic Intervention)<br>
[Hidden Herbalists](http://magiccards.info/query?q=Hidden Herbalists)<br>
[Hidden Stockpile](http://magiccards.info/query?q=Hidden Stockpile)<br>
[Highspire Infusion](http://magiccards.info/query?q=Highspire Infusion)<br>
[Hinterland Drake](http://magiccards.info/query?q=Hinterland Drake)<br>
[Hope Of Ghirapur](http://magiccards.info/query?q=Hope Of Ghirapur)<br>
[Hungry Flames](http://magiccards.info/query?q=Hungry Flames)<br>
[Ice Over](http://magiccards.info/query?q=Ice Over)<br>
[Illusionists Stratagem](http://magiccards.info/query?q=Illusionists Stratagem)<br>
[Implement Of Combustion](http://magiccards.info/query?q=Implement Of Combustion)<br>
[Implement Of Examination](http://magiccards.info/query?q=Implement Of Examination)<br>
[Implement Of Ferocity](http://magiccards.info/query?q=Implement Of Ferocity)<br>
[Implement Of Improvement](http://magiccards.info/query?q=Implement Of Improvement)<br>
[Implement Of Malice](http://magiccards.info/query?q=Implement Of Malice)<br>
[Indomitable Creativity](http://magiccards.info/query?q=Indomitable Creativity)<br>
[Inspiring Roar](http://magiccards.info/query?q=Inspiring Roar)<br>
[Inspiring Statuary](http://magiccards.info/query?q=Inspiring Statuary)<br>
[Invigorated Rampage](http://magiccards.info/query?q=Invigorated Rampage)<br>
[Ironclad Revolutionary](http://magiccards.info/query?q=Ironclad Revolutionary)<br>
[Irontread Crusher](http://magiccards.info/query?q=Irontread Crusher)<br>
[Kari Zev Skyship Raider](http://magiccards.info/query?q=Kari Zev Skyship Raider)<br>
[Kari Zevs Expertise](http://magiccards.info/query?q=Kari Zevs Expertise)<br>
[Lathnu Sailback](http://magiccards.info/query?q=Lathnu Sailback)<br>
[Leave In The Dust](http://magiccards.info/query?q=Leave In The Dust)<br>
[Lifecraft Awakening](http://magiccards.info/query?q=Lifecraft Awakening)<br>
[Lifecraft Cavalry](http://magiccards.info/query?q=Lifecraft Cavalry)<br>
[Lifecrafters Bestiary](http://magiccards.info/query?q=Lifecrafters Bestiary)<br>
[Lifecrafters Gift](http://magiccards.info/query?q=Lifecrafters Gift)<br>
[Lightning Runner](http://magiccards.info/query?q=Lightning Runner)<br>
[Maggot Therapy](http://magiccards.info/query?q=Maggot Therapy)<br>
[Maulfist Revolutionary](http://magiccards.info/query?q=Maulfist Revolutionary)<br>
[Maverick Thopterist](http://magiccards.info/query?q=Maverick Thopterist)<br>
[Mechanized Production](http://magiccards.info/query?q=Mechanized Production)<br>
[Merchants Dockhand](http://magiccards.info/query?q=Merchants Dockhand)<br>
[Metallic Mimic](http://magiccards.info/query?q=Metallic Mimic)<br>
[Metallic Rebuke](http://magiccards.info/query?q=Metallic Rebuke)<br>
[Midnight Entourage](http://magiccards.info/query?q=Midnight Entourage)<br>
[Mirror Universe](http://magiccards.info/query?q=Mirror Universe)<br>
[Mobile Garrison](http://magiccards.info/query?q=Mobile Garrison)<br>
[Monstrous Onslaught](http://magiccards.info/query?q=Monstrous Onslaught)<br>
[Narnam Renegade](http://magiccards.info/query?q=Narnam Renegade)<br>
[Natural Obsolescence](http://magiccards.info/query?q=Natural Obsolescence)<br>
[Night Market Aeronaut](http://magiccards.info/query?q=Night Market Aeronaut)<br>
[Night Market Guard](http://magiccards.info/query?q=Night Market Guard)<br>
[Oath Of Ajani](http://magiccards.info/query?q=Oath Of Ajani)<br>
[Outland Boar](http://magiccards.info/query?q=Outland Boar)<br>
[Pacification Array](http://magiccards.info/query?q=Pacification Array)<br>
[Paradox Engine](http://magiccards.info/query?q=Paradox Engine)<br>
[Peacewalker Colossus](http://magiccards.info/query?q=Peacewalker Colossus)<br>
[Peema Aether Seer](http://magiccards.info/query?q=Peema Aether Seer)<br>
[Pendrell Flux](http://magiccards.info/query?q=Pendrell Flux)<br>
[Pendulum Of Patterns](http://magiccards.info/query?q=Pendulum Of Patterns)<br>
[Perilous Predicament](http://magiccards.info/query?q=Perilous Predicament)<br>
[Planar Bridge](http://magiccards.info/query?q=Planar Bridge)<br>
[Precise Strike](http://magiccards.info/query?q=Precise Strike)<br>
[Prizefighter Construct](http://magiccards.info/query?q=Prizefighter Construct)<br>
[Quicksmith Rebel](http://magiccards.info/query?q=Quicksmith Rebel)<br>
[Quicksmith Spy](http://magiccards.info/query?q=Quicksmith Spy)<br>
[Rabid Wombat](http://magiccards.info/query?q=Rabid Wombat)<br>
[Ramosian Rally](http://magiccards.info/query?q=Ramosian Rally)<br>
[Ravenous Intruder](http://magiccards.info/query?q=Ravenous Intruder)<br>
[Reckless Racer](http://magiccards.info/query?q=Reckless Racer)<br>
[Release The Gremlins](http://magiccards.info/query?q=Release The Gremlins)<br>
[Renegade Map](http://magiccards.info/query?q=Renegade Map)<br>
[Renegade Rallier](http://magiccards.info/query?q=Renegade Rallier)<br>
[Renegade Wheelsmith](http://magiccards.info/query?q=Renegade Wheelsmith)<br>
[Renegades Getaway](http://magiccards.info/query?q=Renegades Getaway)<br>
[Reservoir Walker](http://magiccards.info/query?q=Reservoir Walker)<br>
[Resourceful Return](http://magiccards.info/query?q=Resourceful Return)<br>
[Restoration Specialist](http://magiccards.info/query?q=Restoration Specialist)<br>
[Reverse Engineer](http://magiccards.info/query?q=Reverse Engineer)<br>
[Ridgescale Tusker](http://magiccards.info/query?q=Ridgescale Tusker)<br>
[Rishkar Peema Renegade](http://magiccards.info/query?q=Rishkar Peema Renegade)<br>
[Rishkars Expertise](http://magiccards.info/query?q=Rishkars Expertise)<br>
[Rogue Refiner](http://magiccards.info/query?q=Rogue Refiner)<br>
[Salvage Scuttler](http://magiccards.info/query?q=Salvage Scuttler)<br>
[Scrap Trawler](http://magiccards.info/query?q=Scrap Trawler)<br>
[Scrapper Champion](http://magiccards.info/query?q=Scrapper Champion)<br>
[Scrounging Bandar](http://magiccards.info/query?q=Scrounging Bandar)<br>
[Secret Salvage](http://magiccards.info/query?q=Secret Salvage)<br>
[Servo Schematic](http://magiccards.info/query?q=Servo Schematic)<br>
[Shielded Aether Thief](http://magiccards.info/query?q=Shielded Aether Thief)<br>
[Shipwreck Moray](http://magiccards.info/query?q=Shipwreck Moray)<br>
[Siege Modification](http://magiccards.info/query?q=Siege Modification)<br>
[Silkweaver Elite](http://magiccards.info/query?q=Silkweaver Elite)<br>
[Skyship Plunderer](http://magiccards.info/query?q=Skyship Plunderer)<br>
[Sly Requisitioner](http://magiccards.info/query?q=Sly Requisitioner)<br>
[Solemn Recruit](http://magiccards.info/query?q=Solemn Recruit)<br>
[Soul Channeling](http://magiccards.info/query?q=Soul Channeling)<br>
[Spire Of Industry](http://magiccards.info/query?q=Spire Of Industry)<br>
[Spire Patrol](http://magiccards.info/query?q=Spire Patrol)<br>
[Sram Senior Edificer](http://magiccards.info/query?q=Sram Senior Edificer)<br>
[Srams Expertise](http://magiccards.info/query?q=Srams Expertise)<br>
[Standing Stones](http://magiccards.info/query?q=Standing Stones)<br>
[Stomp And Howl](http://magiccards.info/query?q=Stomp And Howl)<br>
[Subterranean Shambler](http://magiccards.info/query?q=Subterranean Shambler)<br>
[Sweatworks Brawler](http://magiccards.info/query?q=Sweatworks Brawler)<br>
[Take Into Custody](http://magiccards.info/query?q=Take Into Custody)<br>
[Tezzeret The Schemer](http://magiccards.info/query?q=Tezzeret The Schemer)<br>
[Tezzerets Betrayal](http://magiccards.info/query?q=Tezzerets Betrayal)<br>
[Tezzerets Simulacrum](http://magiccards.info/query?q=Tezzerets Simulacrum)<br>
[Tezzerets Touch](http://magiccards.info/query?q=Tezzerets Touch)<br>
[Thopter Arrest](http://magiccards.info/query?q=Thopter Arrest)<br>
[Tolarian Sentinel](http://magiccards.info/query?q=Tolarian Sentinel)<br>
[Treasure Keeper](http://magiccards.info/query?q=Treasure Keeper)<br>
[Unbridled Growth](http://magiccards.info/query?q=Unbridled Growth)<br>
[Universal Solvent](http://magiccards.info/query?q=Universal Solvent)<br>
[Untethered Express](http://magiccards.info/query?q=Untethered Express)<br>
[Vengeful Rebel](http://magiccards.info/query?q=Vengeful Rebel)<br>
[Verdant Automaton](http://magiccards.info/query?q=Verdant Automaton)<br>
[Walking Ballista](http://magiccards.info/query?q=Walking Ballista)<br>
[Wall Of Putrid Flesh](http://magiccards.info/query?q=Wall Of Putrid Flesh)<br>
[Watchful Automaton](http://magiccards.info/query?q=Watchful Automaton)<br>
[Welder Automaton](http://magiccards.info/query?q=Welder Automaton)<br>
[Weldfast Engineer](http://magiccards.info/query?q=Weldfast Engineer)<br>
[Whir Of Invention](http://magiccards.info/query?q=Whir Of Invention)<br>
[Wind Kin Raiders](http://magiccards.info/query?q=Wind Kin Raiders)<br>
[Winding Constrictor](http://magiccards.info/query?q=Winding Constrictor)<br>
[Wrangle](http://magiccards.info/query?q=Wrangle)<br>
[Yahenni Undying Partisan](http://magiccards.info/query?q=Yahenni Undying Partisan)<br>
[Yahennis Expertise](http://magiccards.info/query?q=Yahennis Expertise)<br>