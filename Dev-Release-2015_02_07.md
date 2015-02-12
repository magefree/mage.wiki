[[All release notes|Changes-of-dev-releases]]

### Release 1.3.dev 2015-02-07v3 (2015-02-12)

**FIXES**
* Fixed FRF booster generation were sometimes common cards were missing.
* Fixed CPU load caused by calculation of available mana.

**Added cards (8)**
 * 2ED: [Siren's Call](http://magiccards.info/query?q=Siren's Call)
 * 3ED: [Siren's Call](http://magiccards.info/query?q=Siren's Call)
 * 4ED: [Siren's Call](http://magiccards.info/query?q=Siren's Call)
 * CMD: [Azorius Guildmage](http://magiccards.info/query?q=Azorius Guildmage)
 * DIS: [Azorius Guildmage](http://magiccards.info/query?q=Azorius Guildmage)
 * LEA: [Siren's Call](http://magiccards.info/query?q=Siren's Call)
 * LEB: [Siren's Call](http://magiccards.info/query?q=Siren's Call)
 * POR: [Taunt](http://magiccards.info/query?q=Taunt)

### Release 1.3.dev 2015-02-07v3 (2015-02-12)

**FIXES**
* Fixed a bug in calculation of available mana, that caused high CPU load by unintened looping (e.g. Chromatic Sphere or Chromatic Star cause this).
* Fixed some problems with filtering nonbasic lands (e.g. Fulminator Mage).
* Fixed a bug that mana sources that could produce any mana (e.g. Forbidden Orchard) did trigger the TAPPED_FO_MANA event twice.
* Fixed a possible endless loop while player left game during damage distribution.
* Fixed a possible null pointer exception concerning Aura enchantments without targets log message.
* Fixed that manifested or morphed creatures did wrongly trigger "enters the battlefield" abilities with their card attributes (e.g red card manifested triggered Foundry Street Denizen's boost ability).

**CARD FIXES**
* Benevolent Offering - Fixed that the number of creatures were not multiplied by 2 for life gain.
* Mesmeric Fiend - Fixed that the exiled card did not get back to hand of target opponent as Mesmeric Fiend left battlefield.

**Added cards (18)**
 * 4ED: [Oasis](http://magiccards.info/query?q=Oasis)
 * ARN: [Oasis](http://magiccards.info/query?q=Oasis)
 * CMD: [Mana-Charged Dragon](http://magiccards.info/query?q=Mana-Charged Dragon)
 * DD2: [Quicksilver Dragon](http://magiccards.info/query?q=Quicksilver Dragon)
 * DDJ: [Vigor Mortis](http://magiccards.info/query?q=Vigor Mortis)
 * DST: [Pulse of the Grid](http://magiccards.info/query?q=Pulse of the Grid)
 * MOR: [Knowledge Exploitation](http://magiccards.info/query?q=Knowledge Exploitation)
 * ONS: [Gratuitous Violence](http://magiccards.info/query?q=Gratuitous Violence); [Quicksilver Dragon](http://magiccards.info/query?q=Quicksilver Dragon)
 * PLC: [Wistful Thinking](http://magiccards.info/query?q=Wistful Thinking)
 * RAV: [Dimir Machinations](http://magiccards.info/query?q=Dimir Machinations); [Golgari Brownscale](http://magiccards.info/query?q=Golgari Brownscale); [Vigor Mortis](http://magiccards.info/query?q=Vigor Mortis)
 * STH: [Scapegoat](http://magiccards.info/query?q=Scapegoat)
 * TSP: [Magus of the Disk](http://magiccards.info/query?q=Magus of the Disk); [Nether Traitor](http://magiccards.info/query?q=Nether Traitor)
 * UDS: [Thran Foundry](http://magiccards.info/query?q=Thran Foundry)
 * USG: [Contamination](http://magiccards.info/query?q=Contamination)

### Release 1.3.dev 2015-02-07v2 (2015-02-08)

* Fixed a bug that tournament tables waiting for players to join where removed by the table healthy checker running every 10 minutes (Releasing fix later today 2014-02-08).
* Fixed spelling error for Fire // Ice card of Holiday Cube 2014.

* Rings of Brighthearth - Fixed that it triggered on every ability, not only your own.

### Release 1.3.dev 2015-02-07v1

* Added a small counter (below phase bar) that shows the number of spells called during the current turn (storm counter).
* Text importer - If available the most recent version of a card from expansion or core set type is used.

**FIXES**
* Fixed that devotion value was wrongly calculated with manifested/morphed creatures as beeing face up.
* Auras that enchant a card in a graveyard (e.g. Animate Dead) or a player are no longer attached to the first permanent on the battlefield. As long as they don't enchant a permanent on the battlefield they are in their own stack now.
* Fixed handling of enlarged view for manifested and morphed cards (shows manifest token image now, shows original card image if mouse wheel turned down, also on stack now for cards cast with morph).
* Fixed the TargetNonNasicLandPermanent class checking for name instead of subtype (concerned Ore Gorger, Tectonic Edge, Ravenous Baboons, Goblin Ruinblaster, Detritivore, Fissure Vent, Dust Bowl, Incendiary Command, Fulminator Mage).
* Commander format - Fixed that the commanders color identity was not correctly set for the mana replacement effect. Mana symbols from the rule text were not taken into account.
* Fixed some problems with Ferocious, were continuous effects check the Ferocious condition not only while the Ferocious resolved.
* Dash - Fixed that the return effect did also return the creature it it was already recast before end of turn.
* AI PLayer - Fixed a problem with targets of Venser, Shaper Savant.
* Fixed handling of morphed cards in exile zone.
* Fixed that Auras that were manifested had wrongly to select aura target.
* Annihilator - Fixed that the triggered ability did not resolve correctly, if the source was removed from battlefield before resolving.
* Fixed / reworked prevent damage by source effect (related to Burrenton Forge-Tender, Pay no Heed, Prahv, Spires of Order).
* Fixed handling of Split cards cast with Flashback (e.g. Snapcaster Mage) if not both sides had valid targets.
* Manifest - Fixed that turn face up costs of creatures with bestow were the bestow costs instead of the normal casting costs without bestow.
* Fixed that for "Shoal" spells a wrong CMC was calculated while on the stack, if alternate casting cost was used.
* Reworked calculation of available mana that can be a source of heavy server load.
* Fixed that PriorityTimer was not canceled. 

**CARD FIXES**
* Alchemist's Refuge - Fixed that the ability was restricted to creature cards instead of only nonland cards.
* Arcbond - Fixed that Arcbond fizzled if targeted creature died before arcbonds delayed triggered ability resolved.
* Cunning Strike - Fixed that double damage (2 x 2 to each target) was dealt.
* Fruit of the First Tree - Fixed that the life and card draw gained wronlgy the creature controller instead of Fruits controller.
* Jeskai Infiltrator - Fixed that Jeskai Infiltrator stayed wrongly on it's battlefield position after returning from exile.
* Order of Succession - Fixed multiplayer handling if player already lost or left.
* Pride of the Clouds - Fixed boost ability not counting only other creatures with flying.
* Profane Command - Fixed a bug that target of second mode was not set correctly.
* Putrit Imp - Fixed tooltip text for Threshhold.
* Rakshasa Vizier - Fixed that the ability also triggered for cards of other players.
* Rally the Ancestors - Fixed that creatures cards were moved to exile also if already in the graveyard.
* Rite of Undoing - Fixed that the first target could also be a non controlled permanent.
* Simic Charm - Fixed wrong color setting.
* Skaab Ruinator - Fixed that casting from graveyard was implemented as activated ability instead of casting creature spell (that prevented the use of Ancient Ziggurat for casting from graveyard).
* Stasis - Fixed that all untap actions were replaced instead of only the untap step of players.
* Sultai Emissary - Fixed wrong collectors number leading to wrong image download. Delete wrong image manually to download the correct image.
* Write into Being - Fixed that the other card could not be kept on top of library.

**Added cards (142)**
 * 10E: [Aura Graft](http://magiccards.info/query?q=Aura Graft)
 * 2ED: [Gauntlet of Might](http://magiccards.info/query?q=Gauntlet of Might)
 * 5DN: [Vedalken Orrery](http://magiccards.info/query?q=Vedalken Orrery)
 * 9ED: [Fishliver Oil](http://magiccards.info/query?q=Fishliver Oil)
 * ALL: [Sol Grail](http://magiccards.info/query?q=Sol Grail)
 * APC: [Urborg Uprising](http://magiccards.info/query?q=Urborg Uprising)
 * ARN: [Diamond Valley](http://magiccards.info/query?q=Diamond Valley); [Fishliver Oil](http://magiccards.info/query?q=Fishliver Oil)
 * CHK: [Hall of the Bandit Lord](http://magiccards.info/query?q=Hall of the Bandit Lord)
 * CMD: [Jotun Grunt](http://magiccards.info/query?q=Jotun Grunt)
 * CNS: [Crookclaw Transmuter](http://magiccards.info/query?q=Crookclaw Transmuter); [Custodi Soulbinders](http://magiccards.info/query?q=Custodi Soulbinders); [Drakestown Forgotten](http://magiccards.info/query?q=Drakestown Forgotten); [Realm Seekers](http://magiccards.info/query?q=Realm Seekers); [Vedalken Orrery](http://magiccards.info/query?q=Vedalken Orrery)
 * CSP: [Balduvian Rage](http://magiccards.info/query?q=Balduvian Rage); [Haakon, Stromgald Scourge](http://magiccards.info/query?q=Haakon, Stromgald Scourge); [Jotun Grunt](http://magiccards.info/query?q=Jotun Grunt); [Juniper Order Ranger](http://magiccards.info/query?q=Juniper Order Ranger)
 * DDE: [Quirion Elves](http://magiccards.info/query?q=Quirion Elves)
 * DDG: [Juniper Order Ranger](http://magiccards.info/query?q=Juniper Order Ranger)
 * DIS: [Cytoplast Root-Kin](http://magiccards.info/query?q=Cytoplast Root-Kin); [Novijen, Heart of Progress](http://magiccards.info/query?q=Novijen, Heart of Progress)
 * DST: [Mycosynth Lattice](http://magiccards.info/query?q=Mycosynth Lattice)
 * EXO: [Mindless Automaton](http://magiccards.info/query?q=Mindless Automaton); [Spike Rogue](http://magiccards.info/query?q=Spike Rogue)
 * FEM: [Feral Thallid](http://magiccards.info/query?q=Feral Thallid); [Icatian Javelineers](http://magiccards.info/query?q=Icatian Javelineers); [Thallid Devourer](http://magiccards.info/query?q=Thallid Devourer); [Thorn Thallid](http://magiccards.info/query?q=Thorn Thallid)
 * FUT: [Heartwood Storyteller](http://magiccards.info/query?q=Heartwood Storyteller); [Magus of the Moat](http://magiccards.info/query?q=Magus of the Moat); [Veilstone Amulet](http://magiccards.info/query?q=Veilstone Amulet)
 * GPT: [Ink-Treader Nephilim](http://magiccards.info/query?q=Ink-Treader Nephilim); [Spelltithe Enforcer](http://magiccards.info/query?q=Spelltithe Enforcer)
 * GRC: [Auramancer](http://magiccards.info/query?q=Auramancer); [Bloodcrazed Neonate](http://magiccards.info/query?q=Bloodcrazed Neonate); [Boggart Ram-Gang](http://magiccards.info/query?q=Boggart Ram-Gang); [Boneyard Wurm](http://magiccards.info/query?q=Boneyard Wurm); [Boomerang](http://magiccards.info/query?q=Boomerang); [Calciderm](http://magiccards.info/query?q=Calciderm); [Cenn's Tactician](http://magiccards.info/query?q=Cenn's Tactician); [Circle of Flame](http://magiccards.info/query?q=Circle of Flame); [Curse of the Bloody Tome](http://magiccards.info/query?q=Curse of the Bloody Tome); [Curse of Thirst](http://magiccards.info/query?q=Curse of Thirst); [Curse of Wizardry](http://magiccards.info/query?q=Curse of Wizardry); [Dauntless Dourbark](http://magiccards.info/query?q=Dauntless Dourbark); [Deathless Angel](http://magiccards.info/query?q=Deathless Angel); [Duergar Hedge-Mage](http://magiccards.info/query?q=Duergar Hedge-Mage); [Emeria Angel](http://magiccards.info/query?q=Emeria Angel); [Fiery Temper](http://magiccards.info/query?q=Fiery Temper); [Fling](http://magiccards.info/query?q=Fling); [Gather the Townsfolk](http://magiccards.info/query?q=Gather the Townsfolk); [Golem's Heart](http://magiccards.info/query?q=Golem's Heart); [Gravedigger](http://magiccards.info/query?q=Gravedigger); [Hada Freeblade](http://magiccards.info/query?q=Hada Freeblade); [Hellspark Elemental](http://magiccards.info/query?q=Hellspark Elemental); [Icatian Javelineers](http://magiccards.info/query?q=Icatian Javelineers); [Kalastria Highborn](http://magiccards.info/query?q=Kalastria Highborn); [Kor Duelist](http://magiccards.info/query?q=Kor Duelist); [Kor Firewalker](http://magiccards.info/query?q=Kor Firewalker); [Lava Axe](http://magiccards.info/query?q=Lava Axe); [Leatherback Baloth](http://magiccards.info/query?q=Leatherback Baloth); [Llanowar Elves](http://magiccards.info/query?q=Llanowar Elves); [Marisi's Twinclaws](http://magiccards.info/query?q=Marisi's Twinclaws); [Master's Call](http://magiccards.info/query?q=Master's Call); [Maul Splicer](http://magiccards.info/query?q=Maul Splicer); [Mind Control](http://magiccards.info/query?q=Mind Control); [Mind Stone](http://magiccards.info/query?q=Mind Stone); [Mogg Fanatic](http://magiccards.info/query?q=Mogg Fanatic); [Mycoid Shepherd](http://magiccards.info/query?q=Mycoid Shepherd); [Naya Sojourners](http://magiccards.info/query?q=Naya Sojourners); [Nearheath Stalker](http://magiccards.info/query?q=Nearheath Stalker); [Nissa's Chosen](http://magiccards.info/query?q=Nissa's Chosen); [Oona's Blackguard](http://magiccards.info/query?q=Oona's Blackguard); [Pathrazer of Ulamog](http://magiccards.info/query?q=Pathrazer of Ulamog); [Path to Exile](http://magiccards.info/query?q=Path to Exile); [Plague Myr](http://magiccards.info/query?q=Plague Myr); [Plague Stinger](http://magiccards.info/query?q=Plague Stinger); [Reckless Wurm](http://magiccards.info/query?q=Reckless Wurm); [Rise from the Grave](http://magiccards.info/query?q=Rise from the Grave); [Selkie Hedge-Mage](http://magiccards.info/query?q=Selkie Hedge-Mage); [Shrine of Burning Rage](http://magiccards.info/query?q=Shrine of Burning Rage); [Signal Pest](http://magiccards.info/query?q=Signal Pest); [Skinrender](http://magiccards.info/query?q=Skinrender); [Slave of Bolas](http://magiccards.info/query?q=Slave of Bolas); [Sprouting Thrinax](http://magiccards.info/query?q=Sprouting Thrinax); [Staggershock](http://magiccards.info/query?q=Staggershock); [Sylvan Ranger](http://magiccards.info/query?q=Sylvan Ranger); [Syphon Mind](http://magiccards.info/query?q=Syphon Mind); [Tormented Soul](http://magiccards.info/query?q=Tormented Soul); [Vampire Nighthawk](http://magiccards.info/query?q=Vampire Nighthawk); [Vault Skirge](http://magiccards.info/query?q=Vault Skirge); [Wilt-Leaf Cavaliers](http://magiccards.info/query?q=Wilt-Leaf Cavaliers); [Wood Elves](http://magiccards.info/query?q=Wood Elves); [Woolly Thoctar](http://magiccards.info/query?q=Woolly Thoctar); [Yixlid Jailer](http://magiccards.info/query?q=Yixlid Jailer); [Zoetic Cavern](http://magiccards.info/query?q=Zoetic Cavern)
 * INV: [Empress Galina](http://magiccards.info/query?q=Empress Galina); [Probe](http://magiccards.info/query?q=Probe); [Quirion Elves](http://magiccards.info/query?q=Quirion Elves); [Shivan Harvest](http://magiccards.info/query?q=Shivan Harvest)
 * JUD: [Krosan Wayfarer](http://magiccards.info/query?q=Krosan Wayfarer); [Phantom Flock](http://magiccards.info/query?q=Phantom Flock)
 * LEA: [Gauntlet of Might](http://magiccards.info/query?q=Gauntlet of Might)
 * LEB: [Gauntlet of Might](http://magiccards.info/query?q=Gauntlet of Might)
 * LEG: [Willow Satyr](http://magiccards.info/query?q=Willow Satyr)
 * LRW: [Dolmen Gate](http://magiccards.info/query?q=Dolmen Gate); [Spinerock Knoll](http://magiccards.info/query?q=Spinerock Knoll)
 * MIR: [Quirion Elves](http://magiccards.info/query?q=Quirion Elves)
 * MOR: [Bramblewood Paragon](http://magiccards.info/query?q=Bramblewood Paragon); [Cenn's Tactician](http://magiccards.info/query?q=Cenn's Tactician); [Maralen of the Mornsong](http://magiccards.info/query?q=Maralen of the Mornsong); [Oona's Blackguard](http://magiccards.info/query?q=Oona's Blackguard); [Sage of Fables](http://magiccards.info/query?q=Sage of Fables)
 * MRD: [Scrabbling Claws](http://magiccards.info/query?q=Scrabbling Claws)
 * ONS: [Centaur Glade](http://magiccards.info/query?q=Centaur Glade)
 * PLC: [Psychotrope Thallid](http://magiccards.info/query?q=Psychotrope Thallid); [Shivan Wumpus](http://magiccards.info/query?q=Shivan Wumpus); [Vitaspore Thallid](http://magiccards.info/query?q=Vitaspore Thallid)
 * PLS: [Magnigoth Treefolk](http://magiccards.info/query?q=Magnigoth Treefolk)
 * RAV: [Breath of Fury](http://magiccards.info/query?q=Breath of Fury); [Mnemonic Nexus](http://magiccards.info/query?q=Mnemonic Nexus); [Rally the Righteous](http://magiccards.info/query?q=Rally the Righteous)
 * SHM: [Din of the Fireherd](http://magiccards.info/query?q=Din of the Fireherd); [Everlasting Torment](http://magiccards.info/query?q=Everlasting Torment); [Grief Tyrant](http://magiccards.info/query?q=Grief Tyrant); [Kulrath Knight](http://magiccards.info/query?q=Kulrath Knight); [Manaforge Cinder](http://magiccards.info/query?q=Manaforge Cinder); [Mercy Killing](http://magiccards.info/query?q=Mercy Killing); [Poison the Well](http://magiccards.info/query?q=Poison the Well); [Sootwalkers](http://magiccards.info/query?q=Sootwalkers)
 * TOR: [Radiate](http://magiccards.info/query?q=Radiate)
 * TSB: [Icatian Javelineers](http://magiccards.info/query?q=Icatian Javelineers); [Mindless Automaton](http://magiccards.info/query?q=Mindless Automaton)
 * TSP: [Crookclaw Transmuter](http://magiccards.info/query?q=Crookclaw Transmuter); [Deathspore Thallid](http://magiccards.info/query?q=Deathspore Thallid); [Magus of the Candelabra](http://magiccards.info/query?q=Magus of the Candelabra); [Savage Thallid](http://magiccards.info/query?q=Savage Thallid)
 * VMA: [Drakestown Forgotten](http://magiccards.info/query?q=Drakestown Forgotten); [Realm Seekers](http://magiccards.info/query?q=Realm Seekers); [Urborg Uprising](http://magiccards.info/query?q=Urborg Uprising)


