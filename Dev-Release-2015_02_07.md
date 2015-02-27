[[All release notes|Changes-of-dev-releases]]

### Release 1.3.dev 2015-02-07v7 (2015-02-27)

**FIXES**
* Fixed a bug of attack restriction effect that did not allow to attack even if the needed condition was fulfilled (Dandan, Godhunter Octopus, Serpent of the Endless Sea, Sea Serpent, Pirate Ship, Whimwader, Sea Monster, Dreamwinder, Sealock Monster).
* Holiday Cube 2014 - Removed additional blank in the name of "Hero of Oxid Ridge" that prevented the use of this card in the cube.
* Reworked Delve and Convoke to be more rule conform.
* Fixed that commander mana sources could not produce mana where the symbols were only included in the rule text (Command Tower, Commanders Sphere, Opal Palace).
* 5 Primordial cards (e.g. Diluvian Primordial) - Fixed a bug that it only was able to cast a card from one opponent (last handled) in a multiplayer game.
* Miracle - Fixed that the Miracle ability was also checked for inital card draw.
* Bestow - Fixed that the converted mana costs were calculated from the bestow costs instead of the base cost of the spell (concerns also Overload ability).
* Undying - Fixed that the creature with undying returnd under the control of the previous controller instead of the card owner.
* Fixed some cards where it was possible to sacrifice not controlled permanents (e.g. Fireblast).

**CARD FIXES**
* Brain Maggot - Fixed that the exiled cards were not returned to opponents hand.
* Bramblewood Paragon - Fixed subtype check (not working for Changeling).
* Brutal Hordechief - Fixed that the activated ability to decide how to block did not work.
* Contaminated Bond - Fixed that the damage was wrongly dealt to aura controller instead of enchanted creatures controller.
* Contamination - Fixed that it also replaced mana from non land sources.
* Cranial Archive - Fixed that the cost was defined as sacrifice instead of correctly exile Cranial Archive.
* Defend the Hearth - Fixed that also non combat damage to the player was prevented.
* Frontier Siege - Fixed that the second ability (Kahns) was not optional.
* Garruk, Apex Predator - Fixed that the third abilit did not apply the life gain if the target creature did not die (e.g. because of indestructable).
* Ghostway - Fixed that the creatures returned wrongly tapped.
* Goblin Charbelcher - Fixed that the revealed land was taken into account to determine the damage to deal.
* Hellkite Tyrant - Fixed that the control effect did end if Hellkite Tyrant left the battlefield.
* Karona, False God - Fixed that the untap effect was applied continuous.
* Nether Traitor - Fixed that it did trigger for every card instead only for creature cards.
* Penumbra Wurm - Fixed wrong P/T of created token from 3/3 to 6/6.
* Praetor's Grasp - Fixed that the cast and reveal effects did not work.
* Runic Repetition - Fixed that exiled cards not in the default exile window could not be selected as target.
* Sharding Sphinx - Fixed that ability also triggered for damage not done to players, added missing color to created token.
* Shimian Specter - Fixed that the triggered ability did not work.
* Skirk Fire Marshal - Fixed that Skirk Fire Marshal could not tap Goblins with protection from red.
* Soulflayer - Fixed a bug that Soulflayer had abilities from previous casts when leaving and returning to battlefield.
* Sphinx Sovereign - Fixed that the life loss was also applied to the controller.
* Stoneforge Mystic - Fixed that all artifacts cards could be brought into play instead of only equipment artifacts.
* Tidehollow Sculler - Fixed that the exiled card did not return to opponents hand.
* Training Grounds - Fixed that the reduction did not work correctly with hybrid mana. Fixed the check what ability is an activated ability.
* Tuktuk Scrapper - Fixed that the triggered ability did not work.
* Vengeful Pharaoh - Fixed that it triggered for every creature doing simultaneously combat damage. Fixed that it wrongly also worked, if Vengeful Pharaoh already left the graveyard.

**ADDED CARDS (132)**
 * 10E: [Flowstone Slide](http://magiccards.info/query?q=Flowstone Slide); [Mortal Combat](http://magiccards.info/query?q=Mortal Combat); [Reminisce](http://magiccards.info/query?q=Reminisce)
 * 2ED: [Force of Nature](http://magiccards.info/query?q=Force of Nature); [Fork](http://magiccards.info/query?q=Fork)
 * 3ED: [Force of Nature](http://magiccards.info/query?q=Force of Nature); [Fork](http://magiccards.info/query?q=Fork)
 * 4ED: [Force of Nature](http://magiccards.info/query?q=Force of Nature)
 * 5DN: [Armed Response](http://magiccards.info/query?q=Armed Response); [Ensouled Scimitar](http://magiccards.info/query?q=Ensouled Scimitar); [Eon Hub](http://magiccards.info/query?q=Eon Hub); [Retaliate](http://magiccards.info/query?q=Retaliate); [Stasis Cocoon](http://magiccards.info/query?q=Stasis Cocoon); [Summoner's Egg](http://magiccards.info/query?q=Summoner's Egg); [Summoning Station](http://magiccards.info/query?q=Summoning Station)
 * 5ED: [Force of Nature](http://magiccards.info/query?q=Force of Nature)
 * 7ED: [Foul Imp](http://magiccards.info/query?q=Foul Imp); [Serra Advocate](http://magiccards.info/query?q=Serra Advocate); [Sisay's Ring](http://magiccards.info/query?q=Sisay's Ring)
 * 9ED: [Flowstone Slide](http://magiccards.info/query?q=Flowstone Slide); [Force of Nature](http://magiccards.info/query?q=Force of Nature); [Foul Imp](http://magiccards.info/query?q=Foul Imp); [Reminisce](http://magiccards.info/query?q=Reminisce)
 * ARC: [Torrent of Souls](http://magiccards.info/query?q=Torrent of Souls)
 * CMD: [Reiver Demon](http://magiccards.info/query?q=Reiver Demon); [Righteous Cause](http://magiccards.info/query?q=Righteous Cause)
 * CSP: [Garza Zol, Plague Queen](http://magiccards.info/query?q=Garza Zol, Plague Queen)
 * DDC: [Abyssal Gatekeeper](http://magiccards.info/query?q=Abyssal Gatekeeper); [Charging Paladin](http://magiccards.info/query?q=Charging Paladin); [Demon's Jester](http://magiccards.info/query?q=Demon's Jester); [Foul Imp](http://magiccards.info/query?q=Foul Imp); [Reiver Demon](http://magiccards.info/query?q=Reiver Demon); [Righteous Cause](http://magiccards.info/query?q=Righteous Cause); [Serra Advocate](http://magiccards.info/query?q=Serra Advocate); [Serra's Boon](http://magiccards.info/query?q=Serra's Boon)
 * DDE: [Phyrexian Negator](http://magiccards.info/query?q=Phyrexian Negator); [Treva, the Renewer](http://magiccards.info/query?q=Treva, the Renewer)
 * DDH: [Sapseep Forest](http://magiccards.info/query?q=Sapseep Forest)
 * DDJ: [Reminisce](http://magiccards.info/query?q=Reminisce)
 * DDK: [Torrent of Souls](http://magiccards.info/query?q=Torrent of Souls)
 * DIS: [Demon's Jester](http://magiccards.info/query?q=Demon's Jester); [Hellhole Rats](http://magiccards.info/query?q=Hellhole Rats); [Sporeback Troll](http://magiccards.info/query?q=Sporeback Troll)
 * DRK: [Holy Light](http://magiccards.info/query?q=Holy Light); [Niall Silvain](http://magiccards.info/query?q=Niall Silvain)
 * DST: [Myr Landshaper](http://magiccards.info/query?q=Myr Landshaper)
 * EXO: [Charging Paladin](http://magiccards.info/query?q=Charging Paladin)
 * FUT: [Cloud Key](http://magiccards.info/query?q=Cloud Key); [Mystic Speculation](http://magiccards.info/query?q=Mystic Speculation)
 * ICE: [Songs of the Damned](http://magiccards.info/query?q=Songs of the Damned)
 * INV: [Treva, the Renewer](http://magiccards.info/query?q=Treva, the Renewer)
 * JUD: [Commander Eesha](http://magiccards.info/query?q=Commander Eesha)
 * LEA: [Force of Nature](http://magiccards.info/query?q=Force of Nature); [Fork](http://magiccards.info/query?q=Fork)
 * LEB: [Force of Nature](http://magiccards.info/query?q=Force of Nature); [Fork](http://magiccards.info/query?q=Fork)
 * LEG: [Arena of the Ancients](http://magiccards.info/query?q=Arena of the Ancients); [Bartel Runeaxe](http://magiccards.info/query?q=Bartel Runeaxe); [Dakkon Blackblade](http://magiccards.info/query?q=Dakkon Blackblade); [Gwendlyn Di Corci](http://magiccards.info/query?q=Gwendlyn Di Corci); [Jacques le Vert](http://magiccards.info/query?q=Jacques le Vert); [Lady Evangela](http://magiccards.info/query?q=Lady Evangela); [Ragnar](http://magiccards.info/query?q=Ragnar); [Tetsuo Umezawa](http://magiccards.info/query?q=Tetsuo Umezawa)
 * LGN: [Daru Mender](http://magiccards.info/query?q=Daru Mender)
 * MIR: [Dwarven Miner](http://magiccards.info/query?q=Dwarven Miner); [Village Elder](http://magiccards.info/query?q=Village Elder)
 * MMQ: [Rushwood Herbalist](http://magiccards.info/query?q=Rushwood Herbalist)
 * MRD: [Blinkmoth Urn](http://magiccards.info/query?q=Blinkmoth Urn); [Reiver Demon](http://magiccards.info/query?q=Reiver Demon)
 * NMS: [Flowstone Slide](http://magiccards.info/query?q=Flowstone Slide)
 * ONS: [Reminisce](http://magiccards.info/query?q=Reminisce); [Righteous Cause](http://magiccards.info/query?q=Righteous Cause)
 * PLC: [Mirri the Cursed](http://magiccards.info/query?q=Mirri the Cursed); [Serra's Boon](http://magiccards.info/query?q=Serra's Boon)
 * PLS: [Ertai, the Corrupted](http://magiccards.info/query?q=Ertai, the Corrupted); [Skyship Weatherlight](http://magiccards.info/query?q=Skyship Weatherlight)
 * POR: [Charging Paladin](http://magiccards.info/query?q=Charging Paladin)
 * PTK: [Control of the Court](http://magiccards.info/query?q=Control of the Court)
 * S99: [Charging Paladin](http://magiccards.info/query?q=Charging Paladin)
 * SCG: [Decree of Annihilation](http://magiccards.info/query?q=Decree of Annihilation); [Dragon Mage](http://magiccards.info/query?q=Dragon Mage)
 * SHM: [Advice from the Fae](http://magiccards.info/query?q=Advice from the Fae); [Barkshell Blessing](http://magiccards.info/query?q=Barkshell Blessing); [Blazethorn Scarecrow](http://magiccards.info/query?q=Blazethorn Scarecrow); [Burn Trail](http://magiccards.info/query?q=Burn Trail); [Cauldron of Souls](http://magiccards.info/query?q=Cauldron of Souls); [Chainbreaker](http://magiccards.info/query?q=Chainbreaker); [Disturbing Plot](http://magiccards.info/query?q=Disturbing Plot); [Furystoke Giant](http://magiccards.info/query?q=Furystoke Giant); [Ghastly Discovery](http://magiccards.info/query?q=Ghastly Discovery); [Giantbaiting](http://magiccards.info/query?q=Giantbaiting); [Grim Poppet](http://magiccards.info/query?q=Grim Poppet); [Heartmender](http://magiccards.info/query?q=Heartmender); [Illuminated Folio](http://magiccards.info/query?q=Illuminated Folio); [Impromptu Raid](http://magiccards.info/query?q=Impromptu Raid); [Inescapable Brute](http://magiccards.info/query?q=Inescapable Brute); [Lockjaw Snapper](http://magiccards.info/query?q=Lockjaw Snapper); [Madblind Mountain](http://magiccards.info/query?q=Madblind Mountain); [Medicine Runner](http://magiccards.info/query?q=Medicine Runner); [Moonring Island](http://magiccards.info/query?q=Moonring Island); [Morselhoarder](http://magiccards.info/query?q=Morselhoarder); [Mudbrawler Raiders](http://magiccards.info/query?q=Mudbrawler Raiders); [Puca's Mischief](http://magiccards.info/query?q=Puca's Mischief); [Rattleblaze Scarecrow](http://magiccards.info/query?q=Rattleblaze Scarecrow); [Raven's Run Dragoon](http://magiccards.info/query?q=Raven's Run Dragoon); [Rosheen Meanderer](http://magiccards.info/query?q=Rosheen Meanderer); [Sapseep Forest](http://magiccards.info/query?q=Sapseep Forest); [Scrapbasket](http://magiccards.info/query?q=Scrapbasket); [Scuttlemutt](http://magiccards.info/query?q=Scuttlemutt); [Tatterkite](http://magiccards.info/query?q=Tatterkite); [Tattermunge Witch](http://magiccards.info/query?q=Tattermunge Witch); [Thornwatch Scarecrow](http://magiccards.info/query?q=Thornwatch Scarecrow); [Torrent of Souls](http://magiccards.info/query?q=Torrent of Souls); [Traitor's Roar](http://magiccards.info/query?q=Traitor's Roar); [Tyrannize](http://magiccards.info/query?q=Tyrannize); [Valleymaker](http://magiccards.info/query?q=Valleymaker); [Watchwing Scarecrow](http://magiccards.info/query?q=Watchwing Scarecrow); [Wicker Warcrawler](http://magiccards.info/query?q=Wicker Warcrawler)
 * STH: [Foul Imp](http://magiccards.info/query?q=Foul Imp)
 * TMP: [Helm of Possession](http://magiccards.info/query?q=Helm of Possession)
 * TOR: [Mortal Combat](http://magiccards.info/query?q=Mortal Combat)
 * TSP: [Pit Keeper](http://magiccards.info/query?q=Pit Keeper)
 * UDS: [Aura Thief](http://magiccards.info/query?q=Aura Thief); [Serra Advocate](http://magiccards.info/query?q=Serra Advocate)
 * VIS: [Sisay's Ring](http://magiccards.info/query?q=Sisay's Ring)
 * WTH: [Abyssal Gatekeeper](http://magiccards.info/query?q=Abyssal Gatekeeper); [Scorched Ruins](http://magiccards.info/query?q=Scorched Ruins)

### Release 1.3.dev 2015-02-07v6 (2015-02-14)

**FIXES**
* Fixed more CPU load caused by endless loops in calculation of available mana (e.g. combination of Nykthos, Shrine to Nyx + Sylvan Caryatid + 1 land caused a endless loop).

**CARD FIXES**
* Vedalken Engineer - Fixed that the choice for the mana color selection was not shown.

### Release 1.3.dev 2015-02-07v5 (2015-02-12)

**FIXES**
* Fixed more CPU load caused by calculation of available mana.

### Release 1.3.dev 2015-02-07v4 (2015-02-12)

**FIXES**
* Fixed FRF booster generation were sometimes common cards were missing.
* Fixed CPU load caused by calculation of available mana.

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


