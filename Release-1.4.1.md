### Release 1.4.1v3 (2015-06-20)
**FIXES**
* Fixed a bug that if a human player had to discard more cards than he had on hand, the game UI was blocked.
* Splice on Arcane - Fixed that if a player used an alternate cost to cast the arcane spell (e.g. Nourishing Shoal) splice mana costs were also removed.
* Fixed that abilities of copied permanents (e.g. Phyrexian Metamorph copying Harmonic Sliver) that gain abilities to other permanents were in some situations not correctly applied to that other permanents.
* Kicker - Fixed that kicker did not work correctly if the kicker card did change zone again before kicker dependant ability resolved.
* Fixed a bug that existing continuous effects were not applied before state based effects were checked.
* Fixed that it was not possible to win by commander damage.

**CARD SPECIFIC FIXES**
* Bioshift - Fixed that always all counters were moved, the remove counter event was not fired and that the two targetes were handled as one target definition.
* Descendants' Path - Fixed that it did not work with Chnagelling or Has all creature types abililities.
* Dulcet Sirens - Added the missing tap cost.
* Harbor Serpent - Fixed that the attack restriction did not work correctly.
* Shifting Sky - Fixed not working color set effect.
* Tectonic Edge - Fixed that the number of lands condition was checked as a sum of all opponents instead of a separate check for each opponent on its own.

**Added cards (132)**
 * 10E: [Dreamborn Muse](http://magiccards.info/query?q=Dreamborn Muse); [Elvish Berserker](http://magiccards.info/query?q=Elvish Berserker)
 * 2ED: [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll)
 * 3ED: [Onulet](http://magiccards.info/query?q=Onulet); [Onulet](http://magiccards.info/query?q=Onulet); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll)
 * 4ED: [Onulet](http://magiccards.info/query?q=Onulet); [Onulet](http://magiccards.info/query?q=Onulet); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces)
 * 5ED: [Errantry](http://magiccards.info/query?q=Errantry); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Tarpan](http://magiccards.info/query?q=Tarpan)
 * 9ED: [Elvish Berserker](http://magiccards.info/query?q=Elvish Berserker)
 * ARC: [Fertilid](http://magiccards.info/query?q=Fertilid)
 * ATQ: [Citanul Druid](http://magiccards.info/query?q=Citanul Druid); [Citanul Druid](http://magiccards.info/query?q=Citanul Druid); [Onulet](http://magiccards.info/query?q=Onulet); [Onulet](http://magiccards.info/query?q=Onulet); [Staff of Zegon](http://magiccards.info/query?q=Staff of Zegon); [Staff of Zegon](http://magiccards.info/query?q=Staff of Zegon)
 * CMD: [Dreamborn Muse](http://magiccards.info/query?q=Dreamborn Muse); [Fertilid](http://magiccards.info/query?q=Fertilid); [Soul Snare](http://magiccards.info/query?q=Soul Snare)
 * DIS: [Pain Magnification](http://magiccards.info/query?q=Pain Magnification)
 * DST: [Greater Harvester](http://magiccards.info/query?q=Greater Harvester)
 * EXO: [Elvish Berserker](http://magiccards.info/query?q=Elvish Berserker)
 * FUT: [Llanowar Empath](http://magiccards.info/query?q=Llanowar Empath)
 * HML: [Serra Aviary](http://magiccards.info/query?q=Serra Aviary); [Serra Aviary](http://magiccards.info/query?q=Serra Aviary)
 * HOP: [Fertilid](http://magiccards.info/query?q=Fertilid); [Living Hive](http://magiccards.info/query?q=Living Hive)
 * ICE: [Errantry](http://magiccards.info/query?q=Errantry); [Tarpan](http://magiccards.info/query?q=Tarpan)
 * LEA: [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll)
 * LEB: [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll)
 * LEG: [Acid Rain](http://magiccards.info/query?q=Acid Rain); [Acid Rain](http://magiccards.info/query?q=Acid Rain); [Horn of Deafening](http://magiccards.info/query?q=Horn of Deafening); [Horn of Deafening](http://magiccards.info/query?q=Horn of Deafening)
 * LGN: [Dreamborn Muse](http://magiccards.info/query?q=Dreamborn Muse)
 * LRW: [Aquitect's Will](http://magiccards.info/query?q=Aquitect's Will)
 * ME2: [Errantry](http://magiccards.info/query?q=Errantry)
 * ME4: [Acid Rain](http://magiccards.info/query?q=Acid Rain); [Acid Rain](http://magiccards.info/query?q=Acid Rain); [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Bee Sting](http://magiccards.info/query?q=Bee Sting); [Bee Sting](http://magiccards.info/query?q=Bee Sting); [Citanul Druid](http://magiccards.info/query?q=Citanul Druid); [Citanul Druid](http://magiccards.info/query?q=Citanul Druid); [Cloud Dragon](http://magiccards.info/query?q=Cloud Dragon); [Cloud Dragon](http://magiccards.info/query?q=Cloud Dragon); [Fire Tempest](http://magiccards.info/query?q=Fire Tempest); [Fire Tempest](http://magiccards.info/query?q=Fire Tempest); [Horn of Deafening](http://magiccards.info/query?q=Horn of Deafening); [Horn of Deafening](http://magiccards.info/query?q=Horn of Deafening); [Ironhoof Ox](http://magiccards.info/query?q=Ironhoof Ox); [Ironhoof Ox](http://magiccards.info/query?q=Ironhoof Ox); [Lava Flow](http://magiccards.info/query?q=Lava Flow); [Lava Flow](http://magiccards.info/query?q=Lava Flow); [Onulet](http://magiccards.info/query?q=Onulet); [Onulet](http://magiccards.info/query?q=Onulet); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Phantasmal Forces](http://magiccards.info/query?q=Phantasmal Forces); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll); [Sedge Troll](http://magiccards.info/query?q=Sedge Troll); [Serra Aviary](http://magiccards.info/query?q=Serra Aviary); [Serra Aviary](http://magiccards.info/query?q=Serra Aviary); [Staff of Zegon](http://magiccards.info/query?q=Staff of Zegon); [Staff of Zegon](http://magiccards.info/query?q=Staff of Zegon)
 * MED: [Onulet](http://magiccards.info/query?q=Onulet); [Onulet](http://magiccards.info/query?q=Onulet)
 * MIR: [Harbinger of Night](http://magiccards.info/query?q=Harbinger of Night); [Kaervek's Torch](http://magiccards.info/query?q=Kaervek's Torch)
 * MOR: [Fertilid](http://magiccards.info/query?q=Fertilid)
 * MRD: [Betrayal of Flesh](http://magiccards.info/query?q=Betrayal of Flesh); [Living Hive](http://magiccards.info/query?q=Living Hive)
 * NMS: [Flowstone Overseer](http://magiccards.info/query?q=Flowstone Overseer); [Rootwater Thief](http://magiccards.info/query?q=Rootwater Thief)
 * ORI: [Avaricious Dragon](http://magiccards.info/query?q=Avaricious Dragon); [Chandra's Ignition](http://magiccards.info/query?q=Chandra's Ignition); [Conclave Naturalists](http://magiccards.info/query?q=Conclave Naturalists); [Gideon, Battle-Forged](http://magiccards.info/query?q=Gideon, Battle-Forged); [Grasp of the Hieromancer](http://magiccards.info/query?q=Grasp of the Hieromancer); [Heavy Infantry](http://magiccards.info/query?q=Heavy Infantry); [Hixus, Prison Warden](http://magiccards.info/query?q=Hixus, Prison Warden); [Kytheon, Hero of Akros](http://magiccards.info/query?q=Kytheon, Hero of Akros); [Mantle of Webs](http://magiccards.info/query?q=Mantle of Webs); [Nissa, Sage Animist](http://magiccards.info/query?q=Nissa, Sage Animist); [Nissa, Vastwood Seer](http://magiccards.info/query?q=Nissa, Vastwood Seer); [Sentinel of the Eternal Watch](http://magiccards.info/query?q=Sentinel of the Eternal Watch); [Veteran's Sidearm](http://magiccards.info/query?q=Veteran's Sidearm)
 * PLC: [Ana Battlemage](http://magiccards.info/query?q=Ana Battlemage); [Ovinize](http://magiccards.info/query?q=Ovinize)
 * PO2: [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Bee Sting](http://magiccards.info/query?q=Bee Sting); [Bee Sting](http://magiccards.info/query?q=Bee Sting); [Ironhoof Ox](http://magiccards.info/query?q=Ironhoof Ox); [Ironhoof Ox](http://magiccards.info/query?q=Ironhoof Ox)
 * POR: [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Bee Sting](http://magiccards.info/query?q=Bee Sting); [Bee Sting](http://magiccards.info/query?q=Bee Sting); [Cloud Dragon](http://magiccards.info/query?q=Cloud Dragon); [Cloud Dragon](http://magiccards.info/query?q=Cloud Dragon); [Fire Tempest](http://magiccards.info/query?q=Fire Tempest); [Fire Tempest](http://magiccards.info/query?q=Fire Tempest); [Lava Flow](http://magiccards.info/query?q=Lava Flow); [Lava Flow](http://magiccards.info/query?q=Lava Flow)
 * S99: [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Alluring Scent](http://magiccards.info/query?q=Alluring Scent); [Fire Tempest](http://magiccards.info/query?q=Fire Tempest); [Fire Tempest](http://magiccards.info/query?q=Fire Tempest)
 * TSP: [Sengir Nosferatu](http://magiccards.info/query?q=Sengir Nosferatu); [Sprite Noble](http://magiccards.info/query?q=Sprite Noble)
 * USG: [Humble](http://magiccards.info/query?q=Humble)
 * VMA: [Kaervek's Torch](http://magiccards.info/query?q=Kaervek's Torch)

### Release 1.4.1v2 (2015-06-15)
**FIXES**
* Fixed that by some effects that move permanents from battlefield to other zones, the object was not moved and was still on the battlefield but also shown in the target zone.

**CARD SPECIFIC FIXES**
* Searing Blaze - Fixed that damage was not raised to 3 if the controller played a land before.
* Teferi, Mage of Zhalfir - Fixed that the flash ability was not applied to commander in command zone.

### Release 1.4.1v1 (2015-06-14)
**FIXES**
* Fixed a problem of the client with the country flags causing severe graphical problems for the client UI.

### Release 1.4.1v0 (2015-06-14)
**ADDED FEATURES**
* Country flag icon selectable on connection dialog and the country flag a user has selected is shown in the user list for each user.
* The column order and column size of the user table are saved on program quit and resused on the next start.
* Option to start matches and tournaments with a rollback option to rollback to the start of one the last turns (only if all players agree).
* Option to disable the request if a player wants to set the order cards go to graveyard.
* Additional option to not use mana that is already in the mana pool automatically (available from the context menu of the battlefield).
* Optional warning if mana is still in your mana pool and you confirm priority with an empty stack. Default for this option is on. Can be adjusted in the preferences.
* Add lands dialog allows now to select a set (within the limits of the event) the lands are taken from.
* Add lands dialog can now also be used in the free deck edit mode to add lands to custom decks.

**FIXES**
* Added missing world enchantments rule.
* Fixed a bug that continuous effects created by copied cards (e.g. by Isochron Scepter using Silence) were not applied correctly.
Grave Pact, Dictate of Erebos, Butcher of Malakir, Agent of the Fates, Tribute to the Wild and Yawning Fissure - Fixed that the selection for the object to sacrifice was wrongly handled targeted.
* Landfall - Fixed that it also works for Instant and Soceries copied from opponents. Corrected tooltip text formating.
* Heroic - Fixed that heroic only triggered for one mode if a modal spell with heroic targets in differnt modes was used (e.g. Dromoka's Command).
* Fixed that removed players (e.g. by lethal damage) changed the players in range wrongly immediatly instead of at the start of the next turn.
* Saved skill filter setting of active tables list.
* Dash - Fixed missing tooltip text for triggered return to hand ability.
* Fixed that player enchantments were not correctly removed as they left the battlefield causing problems if they were cast again later in the game.
* Tiny Leaders - Fixed wrong split cards converted mana costs check. Added check for sideboard card that was missing.
* Fixed a bug that cards with added abilities by continuous effects were not found when searching for cards with that ability.
* Fixed that countering the half spell of a split card did not work correctly.
* Fixed that attack each turn if able was always handled like attack each combat if able.

**CARD SPECIFIC FIXES**
* Akron Legionnaire - Fixed not correct working restrict ability.
* Alms Beast - Fixed that the liflink ability did not work correctly.
* Ancient Stirrings - Fixed that the card selection to move a card to hand was not optional (fixes #1020).
* Apostle's Blessing - Fixed that choice of type of protection had wrongly to be done while going to stack instead during resolution.
* Avarice Totem - Fixed the non working control changing activated ability.
* Banefire - Fixed Banefire's switched condition check.
* Bazaar Trader - Fixed that the control effect was applied after the target left and returned to the battlefield.
* Bloodshot Cyclops - Added missing tap source cost.
* Burning Earth - Fixed that the damage effect did not trigger.
* Burrenton Forge-Tender - Fixed that every source could be selected.
* Chromatic Sphere - Fixed Chromatic Sphere being undoable to spy for next card to draw.
* Dack Fayden - Fixed that the controll of Artifacts taken under control by Dack Faden wrongly also change with the control of Dack Fayden.
* Dance of the Dead - Fixed that the enchanted creature was not tapped as it entered the battlefield. Fixed that it was untapped in controllers untap phase without paying the mana costs.
* Deathmist Raptor - Fixed that the return ability did wrongly also work if the Raptor had left the graveyard.
* Deep-Sea Kraken - Fixed that the triggered ability to remove time counters did not work.
* Enduring Renewal - Fixed that the creature did not come back to hand.
* Erratic Portal - Fixed that the mana costs had not to be paid if the players said he wants to pay.
* Fallen Ferromancer - Added missing Infect ability.
* Forsaken City - Fixed mana ability only producing colorless mana.
* Grisly Salvage - Fixed that the move to hand effect was not optional.
* Helm of Possession - Added missing activation cost of {2}.
* Helm of Obedience - Fixed that card movement to graveyard was not handled correct. It was not checked, if card was really moved to graveyard.
* Homing Sliver - Fixed the gain Slivercycling ability.
* Hushwing Gryff - Fixed not correct implemented rule modifying effect.
* Keranos, God of Storms - Fixed that it's triggered ability triggered not only on the first card drawn on the turn.
* Laboratory Maniac - Removed wrong checks that prevented the player to win if his life was below 1 and he drew from an empty libraray.
* Mycosynth Golem - Fixed not working second ability.
* Mycosynth Lattice - Fixed that the change to colorless effect for non permanents was not removed as Mycosynth Lattice left the battlefield.
* Nemesis of Reason - Fixed IndexOutOfBoundsException.
* Novijen Sages - Fixed that it was not possible to pay the activated ability with the counters of Novijen Sages.
* Ojutai Exemplars - Fixed wrong tooltip text.
* Opal Palace - Fixed that a commander casr with opal palace did not get a +1/+1 counter.
* Otherworldly Journey - Fixed that the exiled card came back wrongly for the controller of Otherworldly Journey instead of the owner of the card.
* Painter Servant - Fixed that the color change was not reset as Painter Servant left the battlefield.
* Phantasmal Image - Fixed that under some circumstances copied Dies-Triggered abilities did not work (e.g. copying a Wurmcoil Engine and dying in combat).
* Pit Trap - Fixed tooltip text.
* Praetor's Grasp - Fixed that the exiled card could not be looked at nor played.
* Quenchable Fire - Fixed that the delayed triggered effect could not be removed by the special action.
* Quickling - Fixed that the selection of the other creature you control was handled targeted.
* Recurring Insight - FIxed target handling.
* Refraction Trap - Fixed a bunch of problems with that card.
* Skarrgan Firebird - Fixed that the condtion check of the activated ability was inverted.
* Soul Foundry - Fixed that the activation cost for the ability to put a copy of the imprinted card to the battlefield was calculated wrongly.
* Sphinx Summoner - Fixed that the searched card was not revealed.
* Stromkirk Noble - Fixed missing tooltip text.
* Tajuru Preserver - Fixed that also opponent was not able to sacrifice permants due to the effect.
* Teferi, Mage of Zhalfir - Fixed that Flash was not given to cards in the libraray (so e.g. Mystical Teachings did not work for creatures that did not have Flash by itself).
* The Mimeoplasm - Fixed that if a Mimeoplasm was copied (e.g. by Clone) that not the target copied by Mimeoplasm was copied but instead the Mimeoplasm itself.
* Treacherous Pit-Dweller - Fixed that the enteres the battlefield ability was not implemented correctly.
* Vectis Dominator - Fixed wrong activation cost.
* Worldheart Phoenix - Fixed that it could be cast from graveyard with it's regular casting costs.
* Zoetic Cavern - Fixed that if cast with Morph the spell was not handled as spell with card type "Creature" (e.g. causing problem with Possibility Storm).

**ADDED CARDS (176)**
 * 2ED: [Forcefield](http://magiccards.info/query?q=Forcefield); [Wall of Brambles](http://magiccards.info/query?q=Wall of Brambles)
 * 3ED: [Erg Raiders](http://magiccards.info/query?q=Erg Raiders); [Wall of Brambles](http://magiccards.info/query?q=Wall of Brambles)
 * 4ED: [Clay Statue](http://magiccards.info/query?q=Clay Statue); [Erg Raiders](http://magiccards.info/query?q=Erg Raiders); [Fissure](http://magiccards.info/query?q=Fissure); [Wall of Brambles](http://magiccards.info/query?q=Wall of Brambles)
 * 5ED: [Clay Statue](http://magiccards.info/query?q=Clay Statue); [Erg Raiders](http://magiccards.info/query?q=Erg Raiders); [Knight of Stromgald](http://magiccards.info/query?q=Knight of Stromgald); [Order of the White Shield](http://magiccards.info/query?q=Order of the White Shield); [Wall of Brambles](http://magiccards.info/query?q=Wall of Brambles)
 * 9ED: [Goblin Brigand](http://magiccards.info/query?q=Goblin Brigand)
 * ALL: [Yavimaya Ants](http://magiccards.info/query?q=Yavimaya Ants)
 * ARN: [Erg Raiders](http://magiccards.info/query?q=Erg Raiders); [Hasran Ogress](http://magiccards.info/query?q=Hasran Ogress)
 * ATQ: [Artifact Blast](http://magiccards.info/query?q=Artifact Blast); [Clay Statue](http://magiccards.info/query?q=Clay Statue)
 * CMD: [False Prophet](http://magiccards.info/query?q=False Prophet)
 * CSP: [Ronom Unicorn](http://magiccards.info/query?q=Ronom Unicorn); [White Shield Crusader](http://magiccards.info/query?q=White Shield Crusader)
 * DIS: [Drekavac](http://magiccards.info/query?q=Drekavac); [Isperia the Inscrutable](http://magiccards.info/query?q=Isperia the Inscrutable); [Taste for Mayhem](http://magiccards.info/query?q=Taste for Mayhem)
 * DRK: [Fissure](http://magiccards.info/query?q=Fissure)
 * DST: [Nim Abomination](http://magiccards.info/query?q=Nim Abomination); [Pulse of the Fields](http://magiccards.info/query?q=Pulse of the Fields)
 * EXO: [Shattering Pulse](http://magiccards.info/query?q=Shattering Pulse)
 * ICE: [Black Scarab](http://magiccards.info/query?q=Black Scarab); [Blue Scarab](http://magiccards.info/query?q=Blue Scarab); [Green Scarab](http://magiccards.info/query?q=Green Scarab); [Knight of Stromgald](http://magiccards.info/query?q=Knight of Stromgald); [Orcish Cannoneers](http://magiccards.info/query?q=Orcish Cannoneers); [Order of the White Shield](http://magiccards.info/query?q=Order of the White Shield); [Red Scarab](http://magiccards.info/query?q=Red Scarab); [Soldevi Simulacrum](http://magiccards.info/query?q=Soldevi Simulacrum); [White Scarab](http://magiccards.info/query?q=White Scarab)
 * INV: [Disrupt](http://magiccards.info/query?q=Disrupt); [Shivan Zombie](http://magiccards.info/query?q=Shivan Zombie); [Vodalian Zombie](http://magiccards.info/query?q=Vodalian Zombie)
 * JUD: [Benevolent Bodyguard](http://magiccards.info/query?q=Benevolent Bodyguard); [Guided Strike](http://magiccards.info/query?q=Guided Strike)
 * LEA: [Forcefield](http://magiccards.info/query?q=Forcefield); [Wall of Brambles](http://magiccards.info/query?q=Wall of Brambles)
 * LEB: [Forcefield](http://magiccards.info/query?q=Forcefield); [Wall of Brambles](http://magiccards.info/query?q=Wall of Brambles)
 * LRW: [Merrow Harbinger](http://magiccards.info/query?q=Merrow Harbinger)
 * MBP: [Ogre Arsonist](http://magiccards.info/query?q=Ogre Arsonist)
 * ME2: [Knight of Stromgald](http://magiccards.info/query?q=Knight of Stromgald); [Orcish Cannoneers](http://magiccards.info/query?q=Orcish Cannoneers); [Order of the White Shield](http://magiccards.info/query?q=Order of the White Shield); [Soldevi Simulacrum](http://magiccards.info/query?q=Soldevi Simulacrum)
 * ME3: [Fire Ambush](http://magiccards.info/query?q=Fire Ambush); [Jungle Lion](http://magiccards.info/query?q=Jungle Lion)
 * ME4: [Artifact Blast](http://magiccards.info/query?q=Artifact Blast); [Clay Statue](http://magiccards.info/query?q=Clay Statue); [False Summoning](http://magiccards.info/query?q=False Summoning); [Fire Imp](http://magiccards.info/query?q=Fire Imp); [Hasran Ogress](http://magiccards.info/query?q=Hasran Ogress)
 * MED: [Artifact Blast](http://magiccards.info/query?q=Artifact Blast); [Erg Raiders](http://magiccards.info/query?q=Erg Raiders); [Fissure](http://magiccards.info/query?q=Fissure); [Forcefield](http://magiccards.info/query?q=Forcefield); [Order of Leitbur](http://magiccards.info/query?q=Order of Leitbur); [Order of the Ebon Hand](http://magiccards.info/query?q=Order of the Ebon Hand); [Yavimaya Ants](http://magiccards.info/query?q=Yavimaya Ants)
 * MIR: [Sewer Rats](http://magiccards.info/query?q=Sewer Rats)
 * MMQ: [Eye of Ramos](http://magiccards.info/query?q=Eye of Ramos); [Heart of Ramos](http://magiccards.info/query?q=Heart of Ramos); [Horn of Ramos](http://magiccards.info/query?q=Horn of Ramos); [Power Matrix](http://magiccards.info/query?q=Power Matrix); [Saber Ants](http://magiccards.info/query?q=Saber Ants); [Skull of Ramos](http://magiccards.info/query?q=Skull of Ramos); [Thrashing Wumpus](http://magiccards.info/query?q=Thrashing Wumpus); [Tooth of Ramos](http://magiccards.info/query?q=Tooth of Ramos)
 * ODY: [Still Life](http://magiccards.info/query?q=Still Life)
 * ONS: [Mythic Proportions](http://magiccards.info/query?q=Mythic Proportions); [Searing Flesh](http://magiccards.info/query?q=Searing Flesh)
 * ORI: [Act of Treason](http://magiccards.info/query?q=Act of Treason); [Aegis Angel](http://magiccards.info/query?q=Aegis Angel); [Akroan Jailer](http://magiccards.info/query?q=Akroan Jailer); [Bellows Lizard](http://magiccards.info/query?q=Bellows Lizard); [Catacomb Slug](http://magiccards.info/query?q=Catacomb Slug); [Chandra's Fury](http://magiccards.info/query?q=Chandra's Fury); [Charging Griffin](http://magiccards.info/query?q=Charging Griffin); [Claustrophobia](http://magiccards.info/query?q=Claustrophobia); [Cobblebrute](http://magiccards.info/query?q=Cobblebrute); [Cruel Revival](http://magiccards.info/query?q=Cruel Revival); [Disperse](http://magiccards.info/query?q=Disperse); [Divine Verdict](http://magiccards.info/query?q=Divine Verdict); [Eagle of the Watch](http://magiccards.info/query?q=Eagle of the Watch); [Elvish Visionary](http://magiccards.info/query?q=Elvish Visionary); [Fiery Conclusion](http://magiccards.info/query?q=Fiery Conclusion); [Fiery Hellhound](http://magiccards.info/query?q=Fiery Hellhound); [Flesh to Dust](http://magiccards.info/query?q=Flesh to Dust); [Gold-Forged Sentinel](http://magiccards.info/query?q=Gold-Forged Sentinel); [Hitchclaw Recluse](http://magiccards.info/query?q=Hitchclaw Recluse); [Hydrolash](http://magiccards.info/query?q=Hydrolash); [Into the Void](http://magiccards.info/query?q=Into the Void); [Jayemdae Tome](http://magiccards.info/query?q=Jayemdae Tome); [Leaf Gilder](http://magiccards.info/query?q=Leaf Gilder); [Mahamoti Djinn](http://magiccards.info/query?q=Mahamoti Djinn); [Maritime Guard](http://magiccards.info/query?q=Maritime Guard); [Meteorite](http://magiccards.info/query?q=Meteorite); [Mighty Leap](http://magiccards.info/query?q=Mighty Leap); [Mind Rot](http://magiccards.info/query?q=Mind Rot); [Nightmare](http://magiccards.info/query?q=Nightmare); [Plummet](http://magiccards.info/query?q=Plummet); [Prized Unicorn](http://magiccards.info/query?q=Prized Unicorn); [Ringwarden Owl](http://magiccards.info/query?q=Ringwarden Owl); [Runed Servitor](http://magiccards.info/query?q=Runed Servitor); [Scrapskin Drake](http://magiccards.info/query?q=Scrapskin Drake); [Sengir Vampire](http://magiccards.info/query?q=Sengir Vampire); [Serra Angel](http://magiccards.info/query?q=Serra Angel); [Shivan Dragon](http://magiccards.info/query?q=Shivan Dragon); [Terra Stomper](http://magiccards.info/query?q=Terra Stomper); [Titanic Growth](http://magiccards.info/query?q=Titanic Growth); [Titan's Strength](http://magiccards.info/query?q=Titan's Strength); [Tower Geist](http://magiccards.info/query?q=Tower Geist); [Valor in Akros](http://magiccards.info/query?q=Valor in Akros); [Vastwood Gorger](http://magiccards.info/query?q=Vastwood Gorger); [Weave Fate](http://magiccards.info/query?q=Weave Fate); [Weight of the Underworld](http://magiccards.info/query?q=Weight of the Underworld); [Yeva's Forcemage](http://magiccards.info/query?q=Yeva's Forcemage); [Yoked Ox](http://magiccards.info/query?q=Yoked Ox)
 * PLC: [Dust Corona](http://magiccards.info/query?q=Dust Corona); [Dust Elemental](http://magiccards.info/query?q=Dust Elemental)
 * PLS: [Phyrexian Scuta](http://magiccards.info/query?q=Phyrexian Scuta); [Sinister Strength](http://magiccards.info/query?q=Sinister Strength)
 * PO2: [False Summoning](http://magiccards.info/query?q=False Summoning); [Ogre Arsonist](http://magiccards.info/query?q=Ogre Arsonist)
 * POR: [Fire Imp](http://magiccards.info/query?q=Fire Imp); [Jungle Lion](http://magiccards.info/query?q=Jungle Lion); [Mercenary Knight](http://magiccards.info/query?q=Mercenary Knight)
 * PTC: [False Prophet](http://magiccards.info/query?q=False Prophet)
 * PTK: [Fire Ambush](http://magiccards.info/query?q=Fire Ambush); [Preemptive Strike](http://magiccards.info/query?q=Preemptive Strike); [Ravaging Horde](http://magiccards.info/query?q=Ravaging Horde)
 * RAV: [Followed Footsteps](http://magiccards.info/query?q=Followed Footsteps); [Thundersong Trumpeter](http://magiccards.info/query?q=Thundersong Trumpeter)
 * SCG: [Break Asunder](http://magiccards.info/query?q=Break Asunder); [Extra Arms](http://magiccards.info/query?q=Extra Arms); [Goblin Brigand](http://magiccards.info/query?q=Goblin Brigand)
 * STH: [Tidal Warrior](http://magiccards.info/query?q=Tidal Warrior)
 * TOR: [Compulsion](http://magiccards.info/query?q=Compulsion); [Morningtide](http://magiccards.info/query?q=Morningtide)
 * TSP: [Fungus Sliver](http://magiccards.info/query?q=Fungus Sliver); [Goblin Skycutter](http://magiccards.info/query?q=Goblin Skycutter); [Spiketail Drakeling](http://magiccards.info/query?q=Spiketail Drakeling)
 * UDS: [False Prophet](http://magiccards.info/query?q=False Prophet); [Repercussion](http://magiccards.info/query?q=Repercussion)
 * USG: [Symbiosis](http://magiccards.info/query?q=Symbiosis)
 * VIS: [Teferi's Realm](http://magiccards.info/query?q=Teferi's Realm)
 * VMA: [Benevolent Bodyguard](http://magiccards.info/query?q=Benevolent Bodyguard)
 * WTH: [Disrupt](http://magiccards.info/query?q=Disrupt); [Guided Strike](http://magiccards.info/query?q=Guided Strike)