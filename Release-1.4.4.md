### Release 1.4.4v12 (2015-10-31)

**FIXES**

* Fixed a bug with removing spells from stack (e.g. Split Second had some problems).
* Fixed some dual lands from Scars of Mirrordin that did not come tapped into play with already 3 other controlled lands in play (Seachrome Coast, Blackleave Cliffs, Copperline Gorge and Razorverge Thicket).
* Fixed Heedless One and Reckless One to include non-creature permanents of appropriate subtype to their p/t count.
* Fixed some cards that care about subtypes to include non-creature cards of the subtype (e.g. Brightstone Ritual, Feeding Frenzy, Wirewood Lodge, ...).
* Fixed a problem that ability controller of replacement effects for cards entering the battlefield were not changed early enough (e.g. causing problem if putting Canopy Vista of opponent with Oblivion Sower onto th ebattlefield).
* Fixed a bug with DiscardTargetCost causing problems for cards with discard costs (e.g. Solitary Confinement).
* Fixed that for spells cast with flashback values calculated from the paid mana (e.g. Converge) did not work correctly.
* Fixed a problem that the AI was locked if a attack fee has to be paid but the AI was not able to pay the costs.
* Fixed that for a manifested morph creature of the opponent the tooltip for a morph creature instead a manifested creature was shown.

**CARD SPECIFIC FIXES**

* Call to Serve - Fixed missing non-black check.
* Howling Mine - Fixed that it did throw an exception if Howling Mine has left the battlefield before its triggered ability resolved.
* Infinite Obliteration - Fixed that the cards from players library were not exiled (also realted to other cards that use that effect class).
* Karn Liberated - Fixed that commanders were not returned to command zone after game reset.
* Sapling of Colfenor - Fixed that the card did not stay on top of library if it was no creature card.
* Scrap Mastery - Fixed a bug that card movement caused an exception.
* Scroll Rack - Fixed that the cards were shown face down if setting the order they go to library.
* Sharpened Pitchfork - Fixed wrong rarity.
* Spreading Seas - Fixed that not all existing land types (e.g. Urza's Mine) were removed if a land was enchanted by Spreading Seas.
* The Rack - Fixed that it did no damage to the chosen opponent.
* Thirst - Fixed wrong collectors number (showing wrong image).
* Void Winnower - Fixed that {X} costs of spells were not taken into account for the can't cast spells ability.

**ADDED CARDS (40)**

 * ARN: [Army of Allah](http://magiccards.info/query?q=Army of Allah)
 * LRW: [Cenn's Heir](http://magiccards.info/query?q=Cenn's Heir); [Kithkin Harbinger](http://magiccards.info/query?q=Kithkin Harbinger); [Kithkin Mourncaller](http://magiccards.info/query?q=Kithkin Mourncaller); [Lys Alana Scarblade](http://magiccards.info/query?q=Lys Alana Scarblade); [Prowess of the Fair](http://magiccards.info/query?q=Prowess of the Fair)
 * MIR: [Armor of Thorns](http://magiccards.info/query?q=Armor of Thorns); [Grave Servitude](http://magiccards.info/query?q=Grave Servitude); [Lightning Reflexes](http://magiccards.info/query?q=Lightning Reflexes); [Soar](http://magiccards.info/query?q=Soar); [Ward of Lights](http://magiccards.info/query?q=Ward of Lights)
 * MOR: [Kinsbaile Borderguard](http://magiccards.info/query?q=Kinsbaile Borderguard)
 * ONS: [Aphetto Grifter](http://magiccards.info/query?q=Aphetto Grifter); [Aven Brigadier](http://magiccards.info/query?q=Aven Brigadier); [Aven Fateshaper](http://magiccards.info/query?q=Aven Fateshaper); [Catapult Squad](http://magiccards.info/query?q=Catapult Squad); [Charging Slateback](http://magiccards.info/query?q=Charging Slateback); [Dive Bomber](http://magiccards.info/query?q=Dive Bomber); [Elvish Vanguard](http://magiccards.info/query?q=Elvish Vanguard); [Everglove Courier](http://magiccards.info/query?q=Everglove Courier); [Flamestick Courier](http://magiccards.info/query?q=Flamestick Courier); [Frightshroud Courier](http://magiccards.info/query?q=Frightshroud Courier); [Ghosthelm Courier](http://magiccards.info/query?q=Ghosthelm Courier); [Grassland Crusader](http://magiccards.info/query?q=Grassland Crusader); [Gravel Slinger](http://magiccards.info/query?q=Gravel Slinger); [Improvised Armor](http://magiccards.info/query?q=Improvised Armor); [Information Dealer](http://magiccards.info/query?q=Information Dealer); [Krosan Groundshaker](http://magiccards.info/query?q=Krosan Groundshaker); [Nameless One](http://magiccards.info/query?q=Nameless One); [Pearlspear Courier](http://magiccards.info/query?q=Pearlspear Courier); [Pinpoint Avalanche](http://magiccards.info/query?q=Pinpoint Avalanche); [Snarling Undorak](http://magiccards.info/query?q=Snarling Undorak); [Spurred Wolverine](http://magiccards.info/query?q=Spurred Wolverine); [Stag Beetle](http://magiccards.info/query?q=Stag Beetle); [Symbiotic Elf](http://magiccards.info/query?q=Symbiotic Elf)
 * VIS: [Mystic Veil](http://magiccards.info/query?q=Mystic Veil); [Parapet](http://magiccards.info/query?q=Parapet); [Relic Ward](http://magiccards.info/query?q=Relic Ward); [Spider Climb](http://magiccards.info/query?q=Spider Climb)
 * VMA: [Armor of Thorns](http://magiccards.info/query?q=Armor of Thorns)

### Release 1.4.4v11 (2015-10-21)

**FIXES**

* Fixed bug that prevented to use mana abilities manually.

### Release 1.4.4v10 (2015-10-21)

**FIXES**

* Fixed that permanents brought onto battlefield by search abilities were always tapped.
* Fixed that damage redirection to planeswalker did cause an exception.
* Fixed that spells without mana costs but suspend could be cast with no mana (e.g. Ancestral Vision).

**CARD SPECIFIC FIXES**

* Cursed Scroll - Fixed that the card name dialog was not opened.
* Golgari Grave-Troll - Fixed that it always came to battlefield with zero +1/+1 counters.
* Living Lore - Fixed that it did not get the +1/+1 counters as it entered the battlefield.
* Path to Exile - Fixed that the land was put unter control of the controller of Path to Exile to the battlefield.
* Tooth and Nail - Fixed that second mode did not put the selected creature cards to battlefield.
* Ulasht, the Hate Seed - Fixed that it always came to battlefield with zero +1/+1 counters.
* Unbreathing Horde - Fixed that it always came to battlefield with zero +1/+1 counters.
* Utopia Sprawl - Fixed that the color choice was not working.

### Release 1.4.4v9 (2015-10-21)

**FIXES**

* Image download - Fixed a bug of mythicspoiler source, that preveneted download of EXP images.
* Fixed a bug that caused creatures forced to attack could prevent to attack by deselecting the forced creature or be able to attack another defender by using the "Attack All" button.
* Fixed a bug that a commander on the stack could not be returned to command zone if an end turn effect resolved (e.g. from Sundial of the Infinite).
* Fixed some cards with "When a spell or ability an opponent controls causes you to discard" trigger (e.g. Guerrilla Tactics).
* Fixed that dies triggered abilities from sacrificed permanents did also trigger if the permanent was face down before the sacrifice (e.g. manifested Smothering Abomination).
* Fixed that land enchantments that caused the enchanted land to become a basic land type removed wrongly other card types than Land and non basic land subtypes (e.g. Spreading Seas enchanting animated Blinkmoth Nexus).
* Fixed that enters the battlefield replacement effects of objects entering the battlefield were able to see permanents that entered the battlefield by the same effect (e.g. a Phyrexian Metamorph put onto the battlefield with Show and Tell was able to copy permanents that other players put onto the battlefield with the same Show and Tell).
* Conspire - The player is now asked to use conspire only if he is able to pay the tap costs.
* Fixed that players during elemination tournaments could get multiple byes in a row.
* Fixed that continuous effects were not yet applied to lands entering the battlefield (preventing Prismatic Omen and Valakut, the Molten Pinnacle combo to work).
* Fixed a bug that if copied spells should be shuffled into the library the original spell was removed from the stack.
* Fixed that it was not possible to play spells without costs with alternative costs (e.g. Ancestral Visions with Omniscience).
* Fixed that playing spells with alternate costs did also remove additional costs (e.g. card with entwine cast with Omniscience).
* Fixed some spells that prevented and dealt the damage instead of only redirecting damage (e.g. Razia, Boros Archangel).

**CARD SPECIFIC FIXES**

* Ajani's Pridemate - Fixed incorrect casting costs.
* Archdemon of Greed (Revenous Demon) - Fixed missing black card color.
* Arrow Volley Trap - Added missing subtype Trap.
* Avatar of Slaughter - Fixe dthat it gave double strike also to non creature permanents.
* Balshan Griffin - Fixed incorrect casting costs.
* Blizzard Specter - Fixed that the seond mode (discard) did not work.
* Chorus of the Conclave - Fixed that the addional counters were sometimes also added to the cast creature if the costs were paid for another instance of the spell (e.g. Guile).
* Crushing Pain - Added missing subtype Arcane.
* Death Wish - Fixed that multiple cards could be selected instead of only one and added missing text to the tooltip.
* Domineering Will - Fixed not correctly working effects.
* Dust Stalker - Fixed missing card type Creature and subtype Eldrazi. Removed wrong supertypes.
* Ethereal Haze - Added missing subtype Arcane.
* Ethersworn Adjudicator - Added missing subtypes Vedalken and Knight.
* Fate Transfer - Fixed that +1/+1 or -1/-1 counters on target permanent were not applied.
* Fervent Denial - Fixed incorrect casting costs.
* Fodder Launch - Fixed missing Tribal card type.
* Genju of the Realm - Added missing supertype Legendary.
* Goblin Snowman - Fixed set code and source file location.
* Goblin Warchief - Added missing subtype Warrior.
* Gorilla Warrior - Added missing subtype Warrior.
* Highway Robber - Removed wrong subtype Rogue.
* Knowledge Pool - Fixed exile zone handling.
* Lightning Storm - Fixed that the always only the original controller was asked to change the target.
* Matsu-Tribe Birdstalker - Added missing subtype Archer.
* Mayael's Aria - Fixed that triggered ability did not work.
* Minamo Sightbender - Fixed wrong toughness, was 1 changd to 2.
* Oxidda Daredevil - Added missing subtypes Goblin and Artificer.
* Pattern of Rebirth - Fixed that the player that may search was not always the controller of the enchanted creature.
* Pensive Minotaur - Added missing subtype Warrior.
* Phylactery Lich - Fixed that the replacement effect to select an artifact was handled targeted.
* Rattleblaze Scarecrow - Fixed that the haze ability was gained from controlled black instead of red creature.
* Riptide Shapeshifter - Fixed incorrect casting costs.
* Serpentine Spike - Fixed that the three targets had not to be different.
* Shanodin Dryads - Added missing subtype Nymph.
* Skeleton Ship - Fixed wrong casting cost ({B} was missing).
* Skirk Commando - Removed wrong subtype "Shaman".
* Smelt-Ward Gatekeepers - Changed subtype from Soldier to Warrior.
* Songs of the Dryad - Fixed that the target did not become colorless.
* Sphinx of the Chimes - Replaced subtype Brd by Sphinx.
* Strionic Resonator - Fixed that also not controlled abilities could be targeted, fixed a bug of the tooltip text.
* Sunder - Fixed incorrect casting costs.
* Sylvan Library - Fixed that a player that controlled a Sylvan Library from another player was not forced to play life for cards he kept from Sylvan Library's triggered ability (fixes #1307).
* Tithe - Fixed wrong card number (causing wrong image).
* Unearthly Blizzard - Fixed wrong card type (was Instant instead of Sorcery).
* Urban Evolution - Removed subtype Wizard.

**ADDED CARDS (185)**

 * 10E: [Avatar of Might](http://magiccards.info/query?q=Avatar of Might); [Avatar of Might](http://magiccards.info/query?q=Avatar of Might)
 * 2ED: [Chaoslace](http://magiccards.info/query?q=Chaoslace); [Deathlace](http://magiccards.info/query?q=Deathlace); [Lifeforce](http://magiccards.info/query?q=Lifeforce); [Lifelace](http://magiccards.info/query?q=Lifelace); [Purelace](http://magiccards.info/query?q=Purelace); [Scavenging Ghoul](http://magiccards.info/query?q=Scavenging Ghoul); [Sunglasses of Urza](http://magiccards.info/query?q=Sunglasses of Urza); [Thoughtlace](http://magiccards.info/query?q=Thoughtlace)
 * 3ED: [Chaoslace](http://magiccards.info/query?q=Chaoslace); [Deathlace](http://magiccards.info/query?q=Deathlace); [Lifeforce](http://magiccards.info/query?q=Lifeforce); [Lifelace](http://magiccards.info/query?q=Lifelace); [Purelace](http://magiccards.info/query?q=Purelace); [Scavenging Ghoul](http://magiccards.info/query?q=Scavenging Ghoul); [Sunglasses of Urza](http://magiccards.info/query?q=Sunglasses of Urza); [Thoughtlace](http://magiccards.info/query?q=Thoughtlace)
 * 4ED: [Chaoslace](http://magiccards.info/query?q=Chaoslace); [Deathlace](http://magiccards.info/query?q=Deathlace); [Lifeforce](http://magiccards.info/query?q=Lifeforce); [Lifelace](http://magiccards.info/query?q=Lifelace); [Osai Vultures](http://magiccards.info/query?q=Osai Vultures); [Purelace](http://magiccards.info/query?q=Purelace); [Scavenging Ghoul](http://magiccards.info/query?q=Scavenging Ghoul); [Sunglasses of Urza](http://magiccards.info/query?q=Sunglasses of Urza); [Thoughtlace](http://magiccards.info/query?q=Thoughtlace)
 * 5ED: [Caribou Range](http://magiccards.info/query?q=Caribou Range); [Homarid Warrior](http://magiccards.info/query?q=Homarid Warrior); [Homarid Warrior](http://magiccards.info/query?q=Homarid Warrior); [Lifeforce](http://magiccards.info/query?q=Lifeforce)
 * 6ED: [Celestial Dawn](http://magiccards.info/query?q=Celestial Dawn)
 * ALL: [Juniper Order Advocate](http://magiccards.info/query?q=Juniper Order Advocate)
 * ARC: [Forgotten Ancient](http://magiccards.info/query?q=Forgotten Ancient); [Forgotten Ancient](http://magiccards.info/query?q=Forgotten Ancient)
 * ARN: [Khabal Ghoul](http://magiccards.info/query?q=Khabal Ghoul)
 * ATQ: [Drafna's Restoration](http://magiccards.info/query?q=Drafna's Restoration)
 * C15: [Eternal Witness](http://magiccards.info/query?q=Eternal Witness); [Kalemne, Disciple of Iroas](http://magiccards.info/query?q=Kalemne, Disciple of Iroas)
 * CSP: [Braid of Fire](http://magiccards.info/query?q=Braid of Fire); [Disciple of Tevesh Szat](http://magiccards.info/query?q=Disciple of Tevesh Szat); [Hibernation's End](http://magiccards.info/query?q=Hibernation's End)
 * DD2: [Hostility](http://magiccards.info/query?q=Hostility); [Hostility](http://magiccards.info/query?q=Hostility)
 * DD3: [Hostility](http://magiccards.info/query?q=Hostility); [Hostility](http://magiccards.info/query?q=Hostility)
 * DDI: [Downhill Charge](http://magiccards.info/query?q=Downhill Charge)
 * DRK: [Safe Haven](http://magiccards.info/query?q=Safe Haven)
 * DST: [Surestrike Trident](http://magiccards.info/query?q=Surestrike Trident)
 * EXO: [Wall of Nets](http://magiccards.info/query?q=Wall of Nets)
 * FEM: [Deep Spawn](http://magiccards.info/query?q=Deep Spawn); [Deep Spawn](http://magiccards.info/query?q=Deep Spawn); [Dwarven Armorer](http://magiccards.info/query?q=Dwarven Armorer); [Dwarven Armorer](http://magiccards.info/query?q=Dwarven Armorer); [Dwarven Lieutenant](http://magiccards.info/query?q=Dwarven Lieutenant); [Dwarven Lieutenant](http://magiccards.info/query?q=Dwarven Lieutenant); [Elven Lyre](http://magiccards.info/query?q=Elven Lyre); [Elven Lyre](http://magiccards.info/query?q=Elven Lyre); [Homarid Shaman](http://magiccards.info/query?q=Homarid Shaman); [Homarid Shaman](http://magiccards.info/query?q=Homarid Shaman); [Ring of Renewal](http://magiccards.info/query?q=Ring of Renewal); [Ring of Renewal](http://magiccards.info/query?q=Ring of Renewal); [Tidal Influence](http://magiccards.info/query?q=Tidal Influence); [Tidal Influence](http://magiccards.info/query?q=Tidal Influence)
 * FUT: [Vedalken AEthermage](http://magiccards.info/query?q=Vedalken AEthermage)
 * HML: [Chandler](http://magiccards.info/query?q=Chandler); [Roterothopter](http://magiccards.info/query?q=Roterothopter)
 * HOP: [Forgotten Ancient](http://magiccards.info/query?q=Forgotten Ancient); [Forgotten Ancient](http://magiccards.info/query?q=Forgotten Ancient)
 * ICE: [Caribou Range](http://magiccards.info/query?q=Caribou Range); [Naked Singularity](http://magiccards.info/query?q=Naked Singularity); [Spoils of Evil](http://magiccards.info/query?q=Spoils of Evil); [Spoils of Evil](http://magiccards.info/query?q=Spoils of Evil)
 * INV: [Teferi's Response](http://magiccards.info/query?q=Teferi's Response)
 * JUD: [Ironshell Beetle](http://magiccards.info/query?q=Ironshell Beetle)
 * LEA: [Chaoslace](http://magiccards.info/query?q=Chaoslace); [Deathlace](http://magiccards.info/query?q=Deathlace); [Lifeforce](http://magiccards.info/query?q=Lifeforce); [Lifelace](http://magiccards.info/query?q=Lifelace); [Purelace](http://magiccards.info/query?q=Purelace); [Scavenging Ghoul](http://magiccards.info/query?q=Scavenging Ghoul); [Sunglasses of Urza](http://magiccards.info/query?q=Sunglasses of Urza); [Thoughtlace](http://magiccards.info/query?q=Thoughtlace)
 * LEB: [Chaoslace](http://magiccards.info/query?q=Chaoslace); [Deathlace](http://magiccards.info/query?q=Deathlace); [Lifeforce](http://magiccards.info/query?q=Lifeforce); [Lifelace](http://magiccards.info/query?q=Lifelace); [Purelace](http://magiccards.info/query?q=Purelace); [Scavenging Ghoul](http://magiccards.info/query?q=Scavenging Ghoul); [Sunglasses of Urza](http://magiccards.info/query?q=Sunglasses of Urza); [Thoughtlace](http://magiccards.info/query?q=Thoughtlace)
 * LEG: [Avoid Fate](http://magiccards.info/query?q=Avoid Fate); [Boris Devilboon](http://magiccards.info/query?q=Boris Devilboon); [Osai Vultures](http://magiccards.info/query?q=Osai Vultures); [Ring of Immortals](http://magiccards.info/query?q=Ring of Immortals)
 * LRW: [Hostility](http://magiccards.info/query?q=Hostility); [Hostility](http://magiccards.info/query?q=Hostility)
 * ME2: [Armor Thrull](http://magiccards.info/query?q=Armor Thrull); [Armor Thrull](http://magiccards.info/query?q=Armor Thrull); [Caribou Range](http://magiccards.info/query?q=Caribou Range); [Combat Medic](http://magiccards.info/query?q=Combat Medic); [Combat Medic](http://magiccards.info/query?q=Combat Medic); [Deep Spawn](http://magiccards.info/query?q=Deep Spawn); [Deep Spawn](http://magiccards.info/query?q=Deep Spawn); [Elven Lyre](http://magiccards.info/query?q=Elven Lyre); [Elven Lyre](http://magiccards.info/query?q=Elven Lyre); [Juniper Order Advocate](http://magiccards.info/query?q=Juniper Order Advocate); [Roterothopter](http://magiccards.info/query?q=Roterothopter)
 * ME3: [Boris Devilboon](http://magiccards.info/query?q=Boris Devilboon)
 * ME4: [Lifeforce](http://magiccards.info/query?q=Lifeforce); [Naked Singularity](http://magiccards.info/query?q=Naked Singularity); [Osai Vultures](http://magiccards.info/query?q=Osai Vultures); [Ring of Renewal](http://magiccards.info/query?q=Ring of Renewal); [Ring of Renewal](http://magiccards.info/query?q=Ring of Renewal); [Scavenging Ghoul](http://magiccards.info/query?q=Scavenging Ghoul)
 * MED: [Basal Thrull](http://magiccards.info/query?q=Basal Thrull); [Basal Thrull](http://magiccards.info/query?q=Basal Thrull); [Khabal Ghoul](http://magiccards.info/query?q=Khabal Ghoul)
 * MIR: [Celestial Dawn](http://magiccards.info/query?q=Celestial Dawn); [Vigilant Martyr](http://magiccards.info/query?q=Vigilant Martyr)
 * MMQ: [Diplomatic Escort](http://magiccards.info/query?q=Diplomatic Escort); [Diplomatic Escort](http://magiccards.info/query?q=Diplomatic Escort)
 * MOR: [Fencer Clique](http://magiccards.info/query?q=Fencer Clique); [Weed-Pruner Poplar](http://magiccards.info/query?q=Weed-Pruner Poplar)
 * MRD: [Fatespinner](http://magiccards.info/query?q=Fatespinner)
 * NMS: [Downhill Charge](http://magiccards.info/query?q=Downhill Charge); [Infiltrate](http://magiccards.info/query?q=Infiltrate)
 * ONS: [Blatant Thievery](http://magiccards.info/query?q=Blatant Thievery)
 * PCY: [Alexi's Cloak](http://magiccards.info/query?q=Alexi's Cloak); [Alexi's Cloak](http://magiccards.info/query?q=Alexi's Cloak); [Avatar of Might](http://magiccards.info/query?q=Avatar of Might); [Avatar of Might](http://magiccards.info/query?q=Avatar of Might); [Avatar of Will](http://magiccards.info/query?q=Avatar of Will); [Avatar of Will](http://magiccards.info/query?q=Avatar of Will); [Barbed Field](http://magiccards.info/query?q=Barbed Field); [Barbed Field](http://magiccards.info/query?q=Barbed Field); [Chilling Apparition](http://magiccards.info/query?q=Chilling Apparition); [Chilling Apparition](http://magiccards.info/query?q=Chilling Apparition); [Despoil](http://magiccards.info/query?q=Despoil); [Devastate](http://magiccards.info/query?q=Devastate); [Devastate](http://magiccards.info/query?q=Devastate); [Fen Stalker](http://magiccards.info/query?q=Fen Stalker); [Fen Stalker](http://magiccards.info/query?q=Fen Stalker); [Flowering Field](http://magiccards.info/query?q=Flowering Field); [Heightened Awareness](http://magiccards.info/query?q=Heightened Awareness); [Latulla, Keldon Overseer](http://magiccards.info/query?q=Latulla, Keldon Overseer); [Latulla, Keldon Overseer](http://magiccards.info/query?q=Latulla, Keldon Overseer); [Mageta's Boon](http://magiccards.info/query?q=Mageta's Boon); [Mine Bearer](http://magiccards.info/query?q=Mine Bearer); [Mine Bearer](http://magiccards.info/query?q=Mine Bearer); [Noxious Field](http://magiccards.info/query?q=Noxious Field); [Noxious Field](http://magiccards.info/query?q=Noxious Field); [Quicksilver Wall](http://magiccards.info/query?q=Quicksilver Wall); [Quicksilver Wall](http://magiccards.info/query?q=Quicksilver Wall); [Ribbon Snake](http://magiccards.info/query?q=Ribbon Snake); [Ribbon Snake](http://magiccards.info/query?q=Ribbon Snake); [Scoria Cat](http://magiccards.info/query?q=Scoria Cat); [Scoria Cat](http://magiccards.info/query?q=Scoria Cat); [Silt Crawler](http://magiccards.info/query?q=Silt Crawler); [Silt Crawler](http://magiccards.info/query?q=Silt Crawler); [Spiketail Drake](http://magiccards.info/query?q=Spiketail Drake); [Spur Grappler](http://magiccards.info/query?q=Spur Grappler); [Spur Grappler](http://magiccards.info/query?q=Spur Grappler); [Sunken Field](http://magiccards.info/query?q=Sunken Field); [Sunken Field](http://magiccards.info/query?q=Sunken Field); [Troublesome Spirit](http://magiccards.info/query?q=Troublesome Spirit); [Troublesome Spirit](http://magiccards.info/query?q=Troublesome Spirit); [Vintara Elephant](http://magiccards.info/query?q=Vintara Elephant); [Vintara Elephant](http://magiccards.info/query?q=Vintara Elephant); [Vintara Snapper](http://magiccards.info/query?q=Vintara Snapper); [Vintara Snapper](http://magiccards.info/query?q=Vintara Snapper); [Well of Discovery](http://magiccards.info/query?q=Well of Discovery); [Well of Discovery](http://magiccards.info/query?q=Well of Discovery); [Well of Life](http://magiccards.info/query?q=Well of Life); [Well of Life](http://magiccards.info/query?q=Well of Life); [Zerapa Minotaur](http://magiccards.info/query?q=Zerapa Minotaur); [Zerapa Minotaur](http://magiccards.info/query?q=Zerapa Minotaur)
 * PLC: [Brain Gorgers](http://magiccards.info/query?q=Brain Gorgers); [Brain Gorgers](http://magiccards.info/query?q=Brain Gorgers); [Dash Hopes](http://magiccards.info/query?q=Dash Hopes); [Dash Hopes](http://magiccards.info/query?q=Dash Hopes); [Rebuff the Wicked](http://magiccards.info/query?q=Rebuff the Wicked); [Temporal Extortion](http://magiccards.info/query?q=Temporal Extortion); [Temporal Extortion](http://magiccards.info/query?q=Temporal Extortion)
 * PLS: [Confound](http://magiccards.info/query?q=Confound)
 * S99: [Hulking Ogre](http://magiccards.info/query?q=Hulking Ogre)
 * SCG: [Forgotten Ancient](http://magiccards.info/query?q=Forgotten Ancient); [Forgotten Ancient](http://magiccards.info/query?q=Forgotten Ancient)
 * TMP: [Bounty Hunter](http://magiccards.info/query?q=Bounty Hunter); [Fugitive Druid](http://magiccards.info/query?q=Fugitive Druid)
 * TOR: [Cabal Torturer](http://magiccards.info/query?q=Cabal Torturer); [Centaur Chieftain](http://magiccards.info/query?q=Centaur Chieftain); [Enslaved Dwarf](http://magiccards.info/query?q=Enslaved Dwarf); [Hell-Bent Raider](http://magiccards.info/query?q=Hell-Bent Raider); [Hydromorph Gull](http://magiccards.info/query?q=Hydromorph Gull); [Hydromorph Gull](http://magiccards.info/query?q=Hydromorph Gull); [Pardic Arsonist](http://magiccards.info/query?q=Pardic Arsonist); [Pardic Lancer](http://magiccards.info/query?q=Pardic Lancer); [Possessed Aven](http://magiccards.info/query?q=Possessed Aven); [Possessed Barbarian](http://magiccards.info/query?q=Possessed Barbarian); [Possessed Centaur](http://magiccards.info/query?q=Possessed Centaur); [Possessed Nomad](http://magiccards.info/query?q=Possessed Nomad); [Seton's Scout](http://magiccards.info/query?q=Seton's Scout)
 * TSB: [Avoid Fate](http://magiccards.info/query?q=Avoid Fate); [Celestial Dawn](http://magiccards.info/query?q=Celestial Dawn); [Goblin Snowman](http://magiccards.info/query?q=Goblin Snowman); [Safe Haven](http://magiccards.info/query?q=Safe Haven)
 * TSP: [Castle Raptors](http://magiccards.info/query?q=Castle Raptors); [Moonlace](http://magiccards.info/query?q=Moonlace)
 * UDS: [Capashen Standard](http://magiccards.info/query?q=Capashen Standard); [Disease Carriers](http://magiccards.info/query?q=Disease Carriers); [Dying Wail](http://magiccards.info/query?q=Dying Wail); [Encroach](http://magiccards.info/query?q=Encroach); [Field Surgeon](http://magiccards.info/query?q=Field Surgeon); [Flame Jet](http://magiccards.info/query?q=Flame Jet); [Hulking Ogre](http://magiccards.info/query?q=Hulking Ogre); [Illuminated Wings](http://magiccards.info/query?q=Illuminated Wings); [Kingfisher](http://magiccards.info/query?q=Kingfisher); [Magnify](http://magiccards.info/query?q=Magnify); [Mark of Fury](http://magiccards.info/query?q=Mark of Fury); [Marker Beetles](http://magiccards.info/query?q=Marker Beetles); [Mental Discipline](http://magiccards.info/query?q=Mental Discipline); [Metathran Soldier](http://magiccards.info/query?q=Metathran Soldier); [Phyrexian Monitor](http://magiccards.info/query?q=Phyrexian Monitor); [Plague Dogs](http://magiccards.info/query?q=Plague Dogs); [Reliquary Monk](http://magiccards.info/query?q=Reliquary Monk); [Rescue](http://magiccards.info/query?q=Rescue); [Slinking Skirge](http://magiccards.info/query?q=Slinking Skirge); [Urza's Incubator](http://magiccards.info/query?q=Urza's Incubator)
 * USG: [Douse](http://magiccards.info/query?q=Douse); [Metrognome](http://magiccards.info/query?q=Metrognome)

### Release 1.4.4v8 (2015-10-04)

**FIXES**

* Fixed a bug that if all targets (if targets were set) of a spell with an up to target definition (e.g. Adverse Conditions) became illegal the spell did not fizzle as it should.
* Fixed that the token image of Kithkin Solder was not shown (token was only named Kithkin instead of Kithkin Soldier).
* Cascade - Fixed that the remaining cards were not set to graveyard in a random order.
* Fixed variable remove counter costs to work also correctly if X=0 (e.g.  Retribution of the Ancients and Willbreaker).
* Fixed check of dies attched triggered abilities not always triggering if attachment and attached object went to graveyard at the same time.

**CARD SPECIFIC FIXES**

* Dromar, the Banisher - Fixed that it returned all types of permanents instead of only creatures.
* Greenwarden of Murasa - Fixed that it could still return itself from graveyard.
* Hoofprints of the Stag - Fixed that wrong token image was shown.
* Into the Core - Fixed that only the first target was exiled.
* Mayael's Aria - Fixed that the just added counters were taken into account to check the further conditions of the triggered ability.
* Munda, Ambush Leader - Fixed that he was able to reveal non-Ally cards.
* Spellskite - Fixed a bug that wrong log message was written if target was chnaged from a player to spellskite.
* Witch-Maw Nephilim - Fixed possible null pointer exception.

**ADDED CARDS (55)**

 * 5ED: [Mole Worms](http://magiccards.info/query?q=Mole Worms)
 * ALL: [Thought Lash](http://magiccards.info/query?q=Thought Lash);[Whip Vine](http://magiccards.info/query?q=Whip Vine)
 * ARC: [Skirk Commando](http://magiccards.info/query?q=Skirk Commando)
 * ATQ: [Phyrexian Gremlins](http://magiccards.info/query?q=Phyrexian Gremlins)
 * DIS: [Aurora Eidolon](http://magiccards.info/query?q=Aurora Eidolon); [Enigma Eidolon](http://magiccards.info/query?q=Enigma Eidolon); [Entropic Eidolon](http://magiccards.info/query?q=Entropic Eidolon); [Evolution Vat](http://magiccards.info/query?q=Evolution Vat); [Kill-Suit Cultist](http://magiccards.info/query?q=Kill-Suit Cultist); [Ogre Gatecrasher](http://magiccards.info/query?q=Ogre Gatecrasher); [Rakdos Ickspitter](http://magiccards.info/query?q=Rakdos Ickspitter); [Sandstorm Eidolon](http://magiccards.info/query?q=Sandstorm Eidolon); [Simic Ragworm](http://magiccards.info/query?q=Simic Ragworm); [Stoic Ephemera](http://magiccards.info/query?q=Stoic Ephemera); [Utvara Scalper](http://magiccards.info/query?q=Utvara Scalper); [Utvara Scalper](http://magiccards.info/query?q=Utvara Scalper); [Verdant Eidolon](http://magiccards.info/query?q=Verdant Eidolon); [Whiptail Moloch](http://magiccards.info/query?q=Whiptail Moloch); [Bound // Determined](http://magiccards.info/query?q=Bound Determined); [Hit // Run](http://magiccards.info/query?q=Hit Run); [Trial // Error](http://magiccards.info/query?q=Trial Error)
 * EXO: [Dominating Licid](http://magiccards.info/query?q=Dominating Licid); [Transmogrifying Licid](http://magiccards.info/query?q=Transmogrifying Licid)
 * GPT: [Rabble-Rouser](http://magiccards.info/query?q=Rabble-Rouser)
 * ICE: [Goblin Snowman](http://magiccards.info/query?q=Goblin Snowman); [Mole Worms](http://magiccards.info/query?q=Mole Worms)
 * LRW: [Boggart Sprite-Chaser](http://magiccards.info/query?q=Boggart Sprite-Chaser); [Fodder Launch](http://magiccards.info/query?q=Fodder Launch); [Quill-Slinger Boggart](http://magiccards.info/query?q=Quill-Slinger Boggart)
 * ME2: [Thought Lash](http://magiccards.info/query?q=Thought Lash)
 * MMQ: [Sand Squid](http://magiccards.info/query?q=Sand Squid)
 * MRD: [Spellweaver Helix](http://magiccards.info/query?q=Spellweaver Helix)
 * PLC: [Firefright Mage](http://magiccards.info/query?q=Firefright Mage)
 * PLS: [Mogg Jailer](http://magiccards.info/query?q=Mogg Jailer)
 * RAV: [Concerted Effort](http://magiccards.info/query?q=Concerted Effort); [Goblin Fire Fiend](http://magiccards.info/query?q=Goblin Fire Fiend)
 * SHM: [Wort, the Raidmother](http://magiccards.info/query?q=Wort, the Raidmother)
 * STH: [Calming Licid](http://magiccards.info/query?q=Calming Licid); [Convulsing Licid](http://magiccards.info/query?q=Convulsing Licid); [Corrupting Licid](http://magiccards.info/query?q=Corrupting Licid); [Gliding Licid](http://magiccards.info/query?q=Gliding Licid); [Tempting Licid](http://magiccards.info/query?q=Tempting Licid)
 * TMP: [Leeching Licid](http://magiccards.info/query?q=Leeching Licid); [Mogg Squad](http://magiccards.info/query?q=Mogg Squad); [Nurturing Licid](http://magiccards.info/query?q=Nurturing Licid); [Quickening Licid](http://magiccards.info/query?q=Quickening Licid); [Stinging Licid](http://magiccards.info/query?q=Stinging Licid); [Thalakos Dreamsower](http://magiccards.info/query?q=Thalakos Dreamsower)
 * TOR: [Chainer, Dementia Master](http://magiccards.info/query?q=Chainer, Dementia Master)
 * TSP: [Goblin Snowman](http://magiccards.info/query?q=Goblin Snowman)
 * UDS: [Goblin Masons](http://magiccards.info/query?q=Goblin Masons)
 * USG: [Mana Leech](http://magiccards.info/query?q=Mana Leech)
 * VIS: [Tithe](http://magiccards.info/query?q=Tithe)

### Release 1.4.4v7 (2015-09-29)

**FIXES**

* Updated the last announced changes to the ban lists.
* Fixed that using a previous internal avatar ID did create an exception while playing/watching a game.
* Fixed a bug that effects forcing creatures to block an attacker forced also creatures of players not attacked (multiplayer games) to block, locking the game UI.

**CARD SPECIFIC FIXES**

* Compost - Fixed that it triggered for all cards going to opponents graveyard (instead of only black cards).
* Maelstrom Nexus - Fixed that the compared casting cost was always 5 instead of the casting cost of the spell that got Cascade.
* Zada, Hedron Grinder - Fixed a bug with checking and copying modal spells.

### Release 1.4.4v6 (2015-09-27)

**FIXES**
* Fixed some attack forcing cards to only force to attack once a turn instead of wrongly forcing to attack each combat.
* Fixed a bug that automatically pass priority after putting an activated ability to stack passed to next phase if the ability was not put on the stack (e.g. Suspend).
* Ninjutsu - Fixed that the selection of the unblocked attacker was not handled untargeted (so shroud on a creature did prevent to be able to select it).
* Fixed a lot of cards with return permanent to hand costs, where the selection of the permanent was handled targeted.

**CARD SPECIFIC FIXES**
* Brutal Expulsion - Fixed that the spell could wrongly target itself on the stack.
* Emrakul, the Aeons Torn - Fixed that the shuffle graveyard to library was wrongly done for the controller of instead the owner.
* Enslave - Fixed that the set source of the damage was wrong.
* Goryo's Vengeance - Fixed that the beginning of next end step ability also exiled the target if it meanwhile left and returned the battlefield as sa new object.
* Greenwarden of Murasa - Fixed that it was possible to return Greenwarden of Murasa itself with its dies triggered ability.
* Hull Breach - Fixed that the first target of the third mode was not destroyed.
* Infuse with the Elements - Fixed that one +1/+1 counter too much was placed on target creature.
* Kiora, Master of the Depths - Fixed second ability that handled card movement to graveyard not correctly.
* Kozilek, Butcher of Truth - Fixed that the shuffle graveyard to library was wrongly done for the controller of instead the owner.
* Krond the Dawn-Clad - Added the missing vigilance ability.
* Munda, Ambush Leader - Fixed that all always all Ally cards had to be put on top of library.
* Reaper of Sheoldred - Fixed that damage was sometimes dealt to Reaper of Sheoldred controller.
* Rosheen Meanderer - Fixed that the created conditional mana could only be used for spells.
* Slab Hammer - Removed unneccessary target.
* Tempt with Discovery - Fixed that players had not to shuffle their library after card search.
* Thraben Doomsayer - Fixed that the boosting ability was also appied to Thraben Doomsayer.
* Triskelavus - Added missing {1} cost of activated ability.
* Ulamog, the Infinite Gyre - Fixed that the shuffle graveyard to library was wrongly done for the controller of instead the owner.

**Added cards (28)**
 * 4ED: [Flood](http://magiccards.info/query?q=Flood); [Sunken City](http://magiccards.info/query?q=Sunken City)
 * 5ED: [Flood](http://magiccards.info/query?q=Flood)
 * DRK: [Drowned](http://magiccards.info/query?q=Drowned); [Flood](http://magiccards.info/query?q=Flood); [Riptide](http://magiccards.info/query?q=Riptide); [Sunken City](http://magiccards.info/query?q=Sunken City)
 * EXO: [Dauthi Cutthroat](http://magiccards.info/query?q=Dauthi Cutthroat)
 * FUT: [Cutthroat il-Dal](http://magiccards.info/query?q=Cutthroat il-Dal); [Infiltrator il-Kor](http://magiccards.info/query?q=Infiltrator il-Kor)
 * ME4: [Drowned](http://magiccards.info/query?q=Drowned)
 * MED: [Sunken City](http://magiccards.info/query?q=Sunken City)
 * MIR: [Barbed-Back Wurm](http://magiccards.info/query?q=Barbed-Back Wurm); [Jungle Wurm](http://magiccards.info/query?q=Jungle Wurm)
 * MOR: [Notorious Throng](http://magiccards.info/query?q=Notorious Throng)
 * TMP: [Dauthi Ghoul](http://magiccards.info/query?q=Dauthi Ghoul); [Pegasus Refuge](http://magiccards.info/query?q=Pegasus Refuge); [Thalakos Mistfolk](http://magiccards.info/query?q=Thalakos Mistfolk)
 * TSP: [Faceless Devourer](http://magiccards.info/query?q=Faceless Devourer); [Stronghold Overseer](http://magiccards.info/query?q=Stronghold Overseer)
 * USG: [Great Whale](http://magiccards.info/query?q=Great Whale); [Hermetic Study](http://magiccards.info/query?q=Hermetic Study); [Midsummer Revel](http://magiccards.info/query?q=Midsummer Revel); [Torch Song](http://magiccards.info/query?q=Torch Song)
 * VIS: [Gossamer Chains](http://magiccards.info/query?q=Gossamer Chains); [Knight of Valor](http://magiccards.info/query?q=Knight of Valor)
 * VMA: [Jungle Wurm](http://magiccards.info/query?q=Jungle Wurm)

### Release 1.4.4v5 (2015-09-21)

**NEW FEATURES**
* Deck editor - Sort by Color Identity (option Color Detailed removed).

**FIXES**
* Monocolor hybrid mana - Fixed that the payment did not always try to pay the colored cost if possible.

**CARD SPECIFIC FIXES**
* Ally Encampment - Fixed wrong conditional filter for the any mana ability.
* Brutal Expulsion - Fixed that also spell targets were handled correctly.
* Emira Shepherd - Fixed that the returned card could be returned to battlefield if the played land was a Plains.
* Elder Pine of Jukai - Fixed that it also triggered if other players cast Spirit or Arcane spells.
* Evolutionary Leap - Fixed that also if no creature card was in the libraray a card was moved to the controller hand.
* From Beyond - Fixed that the searched cards was not revealed.
* Grip of Desolation - Fixed bugged card type definition.
* Horribly Awry - Fixed that it also could target non creature spells.
* Infuse with the Elements - Fixed that the target gained haste instead of trample.
* Lavastep Rider - Fixed wrong value for toughness.
* Ondu Rising - Fixed that the attacking creatures did not get lifelink.
* Ruination Guide - Fixed that it buffed itself.
* Tide Drifter - Fixed that it buffed itself.



### Release 1.4.4v4 (2015-09-19)

**NEW FEATURES**
* New September Legacy Cube
* Fully implemented Battle For Zendikar Set

**FIXES**
* Combat - Fixed a bug that the game log showed block information of blocks that were undone.
* Fixed that a player doing a library search with a stated quality (701.15b) couldn't fail to find a card if cards with the stated quality did exist in the searched library.

**CARD SPECIFIC FIXES**
* Brigid, Hero of Kinsbaile - Fixed that the activated ability did also damage to creatures of the controller of Brigid.
* Flamerush Rider - Fixed that the token put onto the battlefield was not attacking and not tapped.
* Fluctuator - Fixed that it crashed the game if onto the battlefield and a card with cycling was on the hand of the controller.
* Gather the Pack - Fixed that the cards were not revealed.
* Hex Parasite - Fixed a bug that the boost was not always applied if only one counter was removed.
* Kurkesh, Onakke Ancient - Fixed that it also triggered if other players did activate abilities of artifacts.
* Mystic Enforcer - Fixed that it did not get Flying from the threshold ability.
* Scarscale Ritual - Fixed that the spell fizzled as the creature the -1/-1 counter was placed on died by the impact of the counter.
* Selkie Hedge-Mage - Fixed that the triggered abilities did not work.
* Touch of Moonglove - Fixed that damage instead of life loss was applied.

**Added cards (285)**
 * 5ED: [Aurochs](http://magiccards.info/query?q=Aurochs)
 * BFZ: [Adverse Conditions](http://magiccards.info/query?q=Adverse Conditions); [Akoum Stonewaker](http://magiccards.info/query?q=Akoum Stonewaker); [Aligned Hedron Network](http://magiccards.info/query?q=Aligned Hedron Network); [Ally Encampment](http://magiccards.info/query?q=Ally Encampment); [Altar's Reap](http://magiccards.info/query?q=Altar's Reap); [Angel of Renewal](http://magiccards.info/query?q=Angel of Renewal); [Angelic Captain](http://magiccards.info/query?q=Angelic Captain); [Angelic Gift](http://magiccards.info/query?q=Angelic Gift); [Anticipate](http://magiccards.info/query?q=Anticipate); [Bane of Bala Ged](http://magiccards.info/query?q=Bane of Bala Ged); [Beastcaller Savant](http://magiccards.info/query?q=Beastcaller Savant); [Belligerent Whiptail](http://magiccards.info/query?q=Belligerent Whiptail); [Benthic Infiltrator](http://magiccards.info/query?q=Benthic Infiltrator); [Blighted Cataract](http://magiccards.info/query?q=Blighted Cataract); [Blighted Fen](http://magiccards.info/query?q=Blighted Fen); [Blighted Gorge](http://magiccards.info/query?q=Blighted Gorge); [Blighted Steppe](http://magiccards.info/query?q=Blighted Steppe); [Blighted Woodland](http://magiccards.info/query?q=Blighted Woodland); [Blisterpod](http://magiccards.info/query?q=Blisterpod); [Bloodbond Vampire](http://magiccards.info/query?q=Bloodbond Vampire); [Boiling Earth](http://magiccards.info/query?q=Boiling Earth); [Bone Splinters](http://magiccards.info/query?q=Bone Splinters); [Brilliant Spectrum](http://magiccards.info/query?q=Brilliant Spectrum); [Bring to Light](http://magiccards.info/query?q=Bring to Light); [Brood Monitor](http://magiccards.info/query?q=Brood Monitor); [Broodhunter Wurm](http://magiccards.info/query?q=Broodhunter Wurm); [Brutal Expulsion](http://magiccards.info/query?q=Brutal Expulsion); [Call the Scions](http://magiccards.info/query?q=Call the Scions); [Carrier Thrall](http://magiccards.info/query?q=Carrier Thrall); [Chasm Guide](http://magiccards.info/query?q=Chasm Guide); [Cliffside Lookout](http://magiccards.info/query?q=Cliffside Lookout); [Cloud Manta](http://magiccards.info/query?q=Cloud Manta); [Clutch of Currents](http://magiccards.info/query?q=Clutch of Currents); [Complete Disregard](http://magiccards.info/query?q=Complete Disregard); [Conduit of Ruin](http://magiccards.info/query?q=Conduit of Ruin); [Coralhelm Guide](http://magiccards.info/query?q=Coralhelm Guide); [Courier Griffin](http://magiccards.info/query?q=Courier Griffin); [Crumble to Dust](http://magiccards.info/query?q=Crumble to Dust); [Cryptic Cruiser](http://magiccards.info/query?q=Cryptic Cruiser); [Culling Drone](http://magiccards.info/query?q=Culling Drone); [Dampening Pulse](http://magiccards.info/query?q=Dampening Pulse); [Demon's Grasp](http://magiccards.info/query?q=Demon's Grasp); [Dispel](http://magiccards.info/query?q=Dispel); [Dragonmaster Outcast](http://magiccards.info/query?q=Dragonmaster Outcast); [Drana, Liberator of Malakir](http://magiccards.info/query?q=Drana, Liberator of Malakir); [Dust Stalker](http://magiccards.info/query?q=Dust Stalker); [Dutiful Return](http://magiccards.info/query?q=Dutiful Return); [Earthen Arms](http://magiccards.info/query?q=Earthen Arms); [Eldrazi Skyspawner](http://magiccards.info/query?q=Eldrazi Skyspawner); [Emeria Shepherd](http://magiccards.info/query?q=Emeria Shepherd); [Encircling Fissure](http://magiccards.info/query?q=Encircling Fissure); [Endless One](http://magiccards.info/query?q=Endless One); [Exert Influence](http://magiccards.info/query?q=Exert Influence); [Expedition Envoy](http://magiccards.info/query?q=Expedition Envoy); [Eyeless Watcher](http://magiccards.info/query?q=Eyeless Watcher); [Fertile Thicket](http://magiccards.info/query?q=Fertile Thicket); [Firemantle Mage](http://magiccards.info/query?q=Firemantle Mage); [Fortified Rampart](http://magiccards.info/query?q=Fortified Rampart); [From Beyond](http://magiccards.info/query?q=From Beyond); [Geyserfield Stalker](http://magiccards.info/query?q=Geyserfield Stalker); [Ghostly Sentinel](http://magiccards.info/query?q=Ghostly Sentinel); [Giant Mantis](http://magiccards.info/query?q=Giant Mantis); [Goblin War Paint](http://magiccards.info/query?q=Goblin War Paint); [Grave Birthing](http://magiccards.info/query?q=Grave Birthing); [Grip of Desolation](http://magiccards.info/query?q=Grip of Desolation); [Gruesome Slaughter](http://magiccards.info/query?q=Gruesome Slaughter); [Guul Draz Overseer](http://magiccards.info/query?q=Guul Draz Overseer); [Hagra Sharpshooter](http://magiccards.info/query?q=Hagra Sharpshooter); [Halimar Tidecaller](http://magiccards.info/query?q=Halimar Tidecaller); [Hedron Blade](http://magiccards.info/query?q=Hedron Blade); [Horribly Awry](http://magiccards.info/query?q=Horribly Awry); [Infuse with the Elements](http://magiccards.info/query?q=Infuse with the Elements); [Inspired Charge](http://magiccards.info/query?q=Inspired Charge); [Jaddi Offshoot](http://magiccards.info/query?q=Jaddi Offshoot); [Kalastria Healer](http://magiccards.info/query?q=Kalastria Healer); [Kalastria Nightwatch](http://magiccards.info/query?q=Kalastria Nightwatch); [Kitesail Scout](http://magiccards.info/query?q=Kitesail Scout); [Kor Bladewhirl](http://magiccards.info/query?q=Kor Bladewhirl); [Kor Castigator](http://magiccards.info/query?q=Kor Castigator); [Kor Entanglers](http://magiccards.info/query?q=Kor Entanglers); [Kozilek's Sentinel](http://magiccards.info/query?q=Kozilek's Sentinel); [Lavastep Raider](http://magiccards.info/query?q=Lavastep Raider); [Lifespring Druid](http://magiccards.info/query?q=Lifespring Druid); [Lithomancer's Focus](http://magiccards.info/query?q=Lithomancer's Focus); [Looming Spires](http://magiccards.info/query?q=Looming Spires); [Makindi Patrol](http://magiccards.info/query?q=Makindi Patrol); [Makindi Sliderunner](http://magiccards.info/query?q=Makindi Sliderunner); [Malakir Familiar](http://magiccards.info/query?q=Malakir Familiar); [March from the Tomb](http://magiccards.info/query?q=March from the Tomb); [Mind Raker](http://magiccards.info/query?q=Mind Raker); [Mire's Malice](http://magiccards.info/query?q=Mire's Malice); [Molten Nursery](http://magiccards.info/query?q=Molten Nursery); [Mortuary Mire](http://magiccards.info/query?q=Mortuary Mire); [Munda, Ambush Leader](http://magiccards.info/query?q=Munda, Ambush Leader); [Murasa Ranger](http://magiccards.info/query?q=Murasa Ranger); [Murk Strider](http://magiccards.info/query?q=Murk Strider); [Natural Connection](http://magiccards.info/query?q=Natural Connection); [Nettle Drone](http://magiccards.info/query?q=Nettle Drone); [Nirkana Assassin](http://magiccards.info/query?q=Nirkana Assassin); [Noyan Dar, Roil Shaper](http://magiccards.info/query?q=Noyan Dar, Roil Shaper); [Ondu Champion](http://magiccards.info/query?q=Ondu Champion); [Ondu Greathorn](http://magiccards.info/query?q=Ondu Greathorn); [Ondu Rising](http://magiccards.info/query?q=Ondu Rising); [Oracle of Dust](http://magiccards.info/query?q=Oracle of Dust); [Oran-Rief Invoker](http://magiccards.info/query?q=Oran-Rief Invoker); [Outnumber](http://magiccards.info/query?q=Outnumber); [Painful Truths](http://magiccards.info/query?q=Painful Truths); [Part the Waterveil](http://magiccards.info/query?q=Part the Waterveil); [Pathway Arrows](http://magiccards.info/query?q=Pathway Arrows); [Pilgrim's Eye](http://magiccards.info/query?q=Pilgrim's Eye); [Plated Crusher](http://magiccards.info/query?q=Plated Crusher); [Plummet](http://magiccards.info/query?q=Plummet); [Prism Array](http://magiccards.info/query?q=Prism Array); [Processor Assault](http://magiccards.info/query?q=Processor Assault); [Quarantine Field](http://magiccards.info/query?q=Quarantine Field); [Reckless Cohort](http://magiccards.info/query?q=Reckless Cohort); [Reclaiming Vines](http://magiccards.info/query?q=Reclaiming Vines); [Retreat to Coralhelm](http://magiccards.info/query?q=Retreat to Coralhelm); [Retreat to Hagra](http://magiccards.info/query?q=Retreat to Hagra); [Retreat to Valakut](http://magiccards.info/query?q=Retreat to Valakut); [Rising Miasma](http://magiccards.info/query?q=Rising Miasma); [Roilmage's Trick](http://magiccards.info/query?q=Roilmage's Trick); [Roil's Retribution](http://magiccards.info/query?q=Roil's Retribution); [Rot Shambler](http://magiccards.info/query?q=Rot Shambler); [Ruin Processor](http://magiccards.info/query?q=Ruin Processor); [Ruination Guide](http://magiccards.info/query?q=Ruination Guide); [Rush of Ice](http://magiccards.info/query?q=Rush of Ice); [Salvage Drone](http://magiccards.info/query?q=Salvage Drone); [Sanctum of Ugin](http://magiccards.info/query?q=Sanctum of Ugin); [Sandstone Bridge](http://magiccards.info/query?q=Sandstone Bridge); [Scatter to the Winds](http://magiccards.info/query?q=Scatter to the Winds); [Scour from Existence](http://magiccards.info/query?q=Scour from Existence); [Seek the Wilds](http://magiccards.info/query?q=Seek the Wilds); [Serene Steward](http://magiccards.info/query?q=Serene Steward); [Serpentine Spike](http://magiccards.info/query?q=Serpentine Spike); [Shadow Glider](http://magiccards.info/query?q=Shadow Glider); [Shatterskull Recruit](http://magiccards.info/query?q=Shatterskull Recruit); [Shrine of the Forsaken Gods](http://magiccards.info/query?q=Shrine of the Forsaken Gods); [Silent Skimmer](http://magiccards.info/query?q=Silent Skimmer); [Sire of Stagnation](http://magiccards.info/query?q=Sire of Stagnation); [Skyline Cascade](http://magiccards.info/query?q=Skyline Cascade); [Skyrider Elf](http://magiccards.info/query?q=Skyrider Elf); [Slab Hammer](http://magiccards.info/query?q=Slab Hammer); [Sludge Crawler](http://magiccards.info/query?q=Sludge Crawler); [Smite the Monstrous](http://magiccards.info/query?q=Smite the Monstrous); [Snapping Gnarlid](http://magiccards.info/query?q=Snapping Gnarlid); [Spawning Bed](http://magiccards.info/query?q=Spawning Bed); [Spell Shrivel](http://magiccards.info/query?q=Spell Shrivel); [Stone Haven Medic](http://magiccards.info/query?q=Stone Haven Medic); [Stonefury](http://magiccards.info/query?q=Stonefury); [Sure Strike](http://magiccards.info/query?q=Sure Strike); [Swarm Surge](http://magiccards.info/query?q=Swarm Surge); [Swell of Growth](http://magiccards.info/query?q=Swell of Growth); [Sylvan Scrying](http://magiccards.info/query?q=Sylvan Scrying); [Tajuru Beastmaster](http://magiccards.info/query?q=Tajuru Beastmaster); [Tajuru Stalwart](http://magiccards.info/query?q=Tajuru Stalwart); [Territorial Baloth](http://magiccards.info/query?q=Territorial Baloth); [Tide Drifter](http://magiccards.info/query?q=Tide Drifter); [Tightening Coils](http://magiccards.info/query?q=Tightening Coils); [Touch of the Void](http://magiccards.info/query?q=Touch of the Void); [Transgress the Mind](http://magiccards.info/query?q=Transgress the Mind); [Tunneling Geopede](http://magiccards.info/query?q=Tunneling Geopede); [Turn Against](http://magiccards.info/query?q=Turn Against); [Ugin's Insight](http://magiccards.info/query?q=Ugin's Insight); [Ulamog's Despoiler](http://magiccards.info/query?q=Ulamog's Despoiler); [Ulamog's Reclaimer](http://magiccards.info/query?q=Ulamog's Reclaimer); [Unified Front](http://magiccards.info/query?q=Unified Front); [Unnatural Aggression](http://magiccards.info/query?q=Unnatural Aggression); [Valakut Invoker](http://magiccards.info/query?q=Valakut Invoker); [Valakut Predator](http://magiccards.info/query?q=Valakut Predator); [Vampiric Rites](http://magiccards.info/query?q=Vampiric Rites); [Vestige of Emrakul](http://magiccards.info/query?q=Vestige of Emrakul); [Vile Aggregate](http://magiccards.info/query?q=Vile Aggregate); [Void Attendant](http://magiccards.info/query?q=Void Attendant); [Void Winnower](http://magiccards.info/query?q=Void Winnower); [Volcanic Upheaval](http://magiccards.info/query?q=Volcanic Upheaval); [Voracious Null](http://magiccards.info/query?q=Voracious Null); [Wasteland Strangler](http://magiccards.info/query?q=Wasteland Strangler); [Wave-Wing Elemental](http://magiccards.info/query?q=Wave-Wing Elemental); [Windrider Patrol](http://magiccards.info/query?q=Windrider Patrol); [Woodland Wanderer](http://magiccards.info/query?q=Woodland Wanderer); [Zada, Hedron Grinder](http://magiccards.info/query?q=Zada, Hedron Grinder); [Zulaport Cutthroat](http://magiccards.info/query?q=Zulaport Cutthroat)
 * DIS: [Magewright's Stone](http://magiccards.info/query?q=Magewright's Stone)
 * DRK: [Goblin Wizard](http://magiccards.info/query?q=Goblin Wizard)
 * FUT: [Grave Scrabbler](http://magiccards.info/query?q=Grave Scrabbler); [Grave Scrabbler](http://magiccards.info/query?q=Grave Scrabbler)
 * HML: [Clockwork Gnomes](http://magiccards.info/query?q=Clockwork Gnomes); [Grandmother Sengir](http://magiccards.info/query?q=Grandmother Sengir); [Reveka, Wizard Savant](http://magiccards.info/query?q=Reveka, Wizard Savant)
 * ICE: [Aegis of the Meek](http://magiccards.info/query?q=Aegis of the Meek); [Aurochs](http://magiccards.info/query?q=Aurochs); [Fanatical Fever](http://magiccards.info/query?q=Fanatical Fever); [Folk of the Pines](http://magiccards.info/query?q=Folk of the Pines); [Hoar Shade](http://magiccards.info/query?q=Hoar Shade); [Juniper Order Druid](http://magiccards.info/query?q=Juniper Order Druid); [Shambling Strider](http://magiccards.info/query?q=Shambling Strider); [Soldevi Machinist](http://magiccards.info/query?q=Soldevi Machinist)
 * JUD: [Book Burning](http://magiccards.info/query?q=Book Burning)
 * LEG: [Ghosts of the Damned](http://magiccards.info/query?q=Ghosts of the Damned); [Pixie Queen](http://magiccards.info/query?q=Pixie Queen); [Storm Seeker](http://magiccards.info/query?q=Storm Seeker)
 * ME2: [Aurochs](http://magiccards.info/query?q=Aurochs); [Folk of the Pines](http://magiccards.info/query?q=Folk of the Pines); [Grandmother Sengir](http://magiccards.info/query?q=Grandmother Sengir)
 * ME3: [Ghosts of the Damned](http://magiccards.info/query?q=Ghosts of the Damned); [Reveka, Wizard Savant](http://magiccards.info/query?q=Reveka, Wizard Savant)
 * ME4: [Clockwork Gnomes](http://magiccards.info/query?q=Clockwork Gnomes); [Soldevi Machinist](http://magiccards.info/query?q=Soldevi Machinist)
 * MED: [Goblin Wizard](http://magiccards.info/query?q=Goblin Wizard); [Shambling Strider](http://magiccards.info/query?q=Shambling Strider); [Storm Seeker](http://magiccards.info/query?q=Storm Seeker)
 * ONS: [Ebonblade Reaper](http://magiccards.info/query?q=Ebonblade Reaper)
 * STH: [Amok](http://magiccards.info/query?q=Amok); [Brush with Death](http://magiccards.info/query?q=Brush with Death); [Bullwhip](http://magiccards.info/query?q=Bullwhip); [Change of Heart](http://magiccards.info/query?q=Change of Heart); [Contemplation](http://magiccards.info/query?q=Contemplation); [Crossbow Ambush](http://magiccards.info/query?q=Crossbow Ambush); [Furnace Spirit](http://magiccards.info/query?q=Furnace Spirit); [Hesitation](http://magiccards.info/query?q=Hesitation); [Leap](http://magiccards.info/query?q=Leap); [Mindwarper](http://magiccards.info/query?q=Mindwarper); [Mob Justice](http://magiccards.info/query?q=Mob Justice); [Rabid Rats](http://magiccards.info/query?q=Rabid Rats); [Skyshroud Archer](http://magiccards.info/query?q=Skyshroud Archer); [Spike Soldier](http://magiccards.info/query?q=Spike Soldier); [Spike Worker](http://magiccards.info/query?q=Spike Worker); [Torment](http://magiccards.info/query?q=Torment)
 * ULG: [Last-Ditch Effort](http://magiccards.info/query?q=Last-Ditch Effort)
 * USG: [Crosswinds](http://magiccards.info/query?q=Crosswinds); [Despondency](http://magiccards.info/query?q=Despondency); [Fortitude](http://magiccards.info/query?q=Fortitude); [Gaea's Bounty](http://magiccards.info/query?q=Gaea's Bounty); [Monk Idealist](http://magiccards.info/query?q=Monk Idealist); [Skittering Skirge](http://magiccards.info/query?q=Skittering Skirge); [Viashino Weaponsmith](http://magiccards.info/query?q=Viashino Weaponsmith)
 * WTH: [Angelic Renewal](http://magiccards.info/query?q=Angelic Renewal); [Benalish Missionary](http://magiccards.info/query?q=Benalish Missionary); [Boiling Blood](http://magiccards.info/query?q=Boiling Blood); [Briar Shield](http://magiccards.info/query?q=Briar Shield); [Bubble Matrix](http://magiccards.info/query?q=Bubble Matrix); [Chimeric Sphere](http://magiccards.info/query?q=Chimeric Sphere); [Dwarven Berserker](http://magiccards.info/query?q=Dwarven Berserker); [Fallow Wurm](http://magiccards.info/query?q=Fallow Wurm); [Foriysian Brigade](http://magiccards.info/query?q=Foriysian Brigade); [Gallowbraid](http://magiccards.info/query?q=Gallowbraid); [Mana Chains](http://magiccards.info/query?q=Mana Chains); [Master of Arms](http://magiccards.info/query?q=Master of Arms); [Merfolk Traders](http://magiccards.info/query?q=Merfolk Traders); [Morinfen](http://magiccards.info/query?q=Morinfen); [Mwonvuli Ooze](http://magiccards.info/query?q=Mwonvuli Ooze); [Revered Unicorn](http://magiccards.info/query?q=Revered Unicorn); [Roc Hatchling](http://magiccards.info/query?q=Roc Hatchling); [Soul Shepherd](http://magiccards.info/query?q=Soul Shepherd); [Touchstone](http://magiccards.info/query?q=Touchstone); [Xanthic Statue](http://magiccards.info/query?q=Xanthic Statue)

### Release 1.4.4v3 (2015-09-13)

**FIXES**
* Suspend - Fixed that creatures coming into play with suspend didn't gain haste anymore.
* Fixed that state triggered abilities were not checked at the correct times.
* Fixed that for enchantments put into play (e.g. by Zur the Enchanter) that the selection of the enchanted permanent is not handled targeted.
* Fixed that activation of gained abilities of face down permanents (e.g. by Singing Bell Strike) did uninteded reveal the face down creature.
* Suspend, added the card name to the rule text of the ability triggering, so different suspended cards were not auto put on the stack by the activated same rule text option.
* Fixed that spells with targets cast without paying mana could simply be canceled by canceling the target selection (e.g. player was able to cancel a spell cast by suspend what's not allowed by the rules).
* Fixed put token into play thta's of copy of target effects to handle targets correctly that already copy something (e.g. Kiki-Jiki, Mirror Breaker copying a Body Double creature).
* Fixed some possible exceptions. 

**CARD SPECIFIC FIXES**
* Geth's Grimoire - Fixed exception for triggered ability.
* Gwyllion Hedge-Mage - Fixed that the second triggered ability did not work.
* Infernal Scarring - Fixed that the "Dies" trigger did not work if the enchanted creature was sacrificed (e.g. using Nantuko Husk).
* Isochron Scepter - Fixed that not always the correct spell ability was cat for the imprinted card (e.g. overload ability for cards with overload).
* Llanowar Augur - Fixed that the target creature did not get Trample.
* Nath of the Gilt-Leaf - Fixed exception for triggered ability.
* Pestilence Demon - Fixed that some of the dealt damage was handled as comat damage.
* Pyxis of Pandemonium - Fixed that the names of the face down cards were shown in the game log while moving to exile.
* Shallow Grave - Fixed that the delayed triggered ability did also effect the target if it changed zone meanwhile.
* Starfield of Nyx - Fixed that the continuous effect's dependancy to continuousEffects that add subtype aura was not checked.
* Swiftfoot Boots - Fixed missing haste ability.

**Added cards (163)**
 * 10E: [Duct Crawler](http://magiccards.info/query?q=Duct Crawler)
 * 2ED: [Granite Gargoyle](http://magiccards.info/query?q=Granite Gargoyle)
 * 3ED: [Granite Gargoyle](http://magiccards.info/query?q=Granite Gargoyle)
 * 4ED: [Brothers of Fire](http://magiccards.info/query?q=Brothers of Fire); [Murk Dwellers](http://magiccards.info/query?q=Murk Dwellers)
 * 5ED: [Brothers of Fire](http://magiccards.info/query?q=Brothers of Fire); [Craw Giant](http://magiccards.info/query?q=Craw Giant); [Icatian Scout](http://magiccards.info/query?q=Icatian Scout); [Mindstab Thrull](http://magiccards.info/query?q=Mindstab Thrull); [Murk Dwellers](http://magiccards.info/query?q=Murk Dwellers); [Wolverine Pack](http://magiccards.info/query?q=Wolverine Pack)
 * ALL: [Keeper of Tresserhorn](http://magiccards.info/query?q=Keeper of Tresserhorn); [Lim-Dul's Paladin](http://magiccards.info/query?q=Lim-Dul's Paladin); [Ritual of the Machine](http://magiccards.info/query?q=Ritual of the Machine)
 * ARN: [Merchant Ship](http://magiccards.info/query?q=Merchant Ship)
 * BFZ: [Akoum Firebird](http://magiccards.info/query?q=Akoum Firebird); [Akoum Hellkite](http://magiccards.info/query?q=Akoum Hellkite); [Catacomb Sifter](http://magiccards.info/query?q=Catacomb Sifter); [Deathless Behemoth](http://magiccards.info/query?q=Deathless Behemoth); [Desolation Twin](http://magiccards.info/query?q=Desolation Twin); [Drana's Emissary](http://magiccards.info/query?q=Drana's Emissary); [Fathom Feeder](http://magiccards.info/query?q=Fathom Feeder); [Felidar Sovereign](http://magiccards.info/query?q=Felidar Sovereign); [Greenwarden of Murasa](http://magiccards.info/query?q=Greenwarden of Murasa); [Grove Rumbler](http://magiccards.info/query?q=Grove Rumbler); [Grovetender Druids](http://magiccards.info/query?q=Grovetender Druids); [Herald of Kozilek](http://magiccards.info/query?q=Herald of Kozilek); [Kiora, Master of the Depths](http://magiccards.info/query?q=Kiora, Master of the Depths); [Lumbering Falls](http://magiccards.info/query?q=Lumbering Falls); [Ob Nixilis Reignited](http://magiccards.info/query?q=Ob Nixilis Reignited); [Planar Outburst](http://magiccards.info/query?q=Planar Outburst); [Resolute Blademaster](http://magiccards.info/query?q=Resolute Blademaster); [Roil Spout](http://magiccards.info/query?q=Roil Spout); [Scythe Leopard](http://magiccards.info/query?q=Scythe Leopard); [Shambling Vent](http://magiccards.info/query?q=Shambling Vent); [Smothering Abomination](http://magiccards.info/query?q=Smothering Abomination); [Stasis Snare](http://magiccards.info/query?q=Stasis Snare); [Tajuru Warcaller](http://magiccards.info/query?q=Tajuru Warcaller); [Tandem Tactics](http://magiccards.info/query?q=Tandem Tactics); [Ulamog's Nullifier](http://magiccards.info/query?q=Ulamog's Nullifier); [Undergrowth Champion](http://magiccards.info/query?q=Undergrowth Champion)
 * CSP: [Frozen Solid](http://magiccards.info/query?q=Frozen Solid)
 * DD2: [Ophidian](http://magiccards.info/query?q=Ophidian)
 * DD3: [Ophidian](http://magiccards.info/query?q=Ophidian)
 * DDI: [Coral Fighters](http://magiccards.info/query?q=Coral Fighters); [Cryptic Annelid](http://magiccards.info/query?q=Cryptic Annelid)
 * DRK: [Brothers of Fire](http://magiccards.info/query?q=Brothers of Fire); [Murk Dwellers](http://magiccards.info/query?q=Murk Dwellers)
 * FNMP: [Ophidian](http://magiccards.info/query?q=Ophidian)
 * FUT: [Bogardan Lancer](http://magiccards.info/query?q=Bogardan Lancer); [Char-Rumbler](http://magiccards.info/query?q=Char-Rumbler); [Cloudseeder](http://magiccards.info/query?q=Cloudseeder); [Cryptic Annelid](http://magiccards.info/query?q=Cryptic Annelid); [Knight of Sursi](http://magiccards.info/query?q=Knight of Sursi); [Llanowar Mentor](http://magiccards.info/query?q=Llanowar Mentor); [Pooling Venom](http://magiccards.info/query?q=Pooling Venom); [Skirk Ridge Exhumer](http://magiccards.info/query?q=Skirk Ridge Exhumer); [Sparkspitter](http://magiccards.info/query?q=Sparkspitter)
 * JR: [Rishadan Port](http://magiccards.info/query?q=Rishadan Port)
 * JUD: [Guiltfeeder](http://magiccards.info/query?q=Guiltfeeder)
 * LEA: [Granite Gargoyle](http://magiccards.info/query?q=Granite Gargoyle)
 * LEB: [Granite Gargoyle](http://magiccards.info/query?q=Granite Gargoyle)
 * LEG: [AErathi Berserker](http://magiccards.info/query?q=AErathi Berserker); [Chromium](http://magiccards.info/query?q=Chromium); [Craw Giant](http://magiccards.info/query?q=Craw Giant); [Frost Giant](http://magiccards.info/query?q=Frost Giant); [Hunding Gjornersen](http://magiccards.info/query?q=Hunding Gjornersen); [Marhault Elsdragon](http://magiccards.info/query?q=Marhault Elsdragon); [Wolverine Pack](http://magiccards.info/query?q=Wolverine Pack)
 * LGN: [Gempalm Polluter](http://magiccards.info/query?q=Gempalm Polluter)
 * MBP: [Ruinous Path](http://magiccards.info/query?q=Ruinous Path); [Scythe Leopard](http://magiccards.info/query?q=Scythe Leopard)
 * ME2: [Farrel's Zealot](http://magiccards.info/query?q=Farrel's Zealot); [Icatian Scout](http://magiccards.info/query?q=Icatian Scout); [Lim-Dul's High Guard](http://magiccards.info/query?q=Lim-Dul's High Guard); [Ritual of the Machine](http://magiccards.info/query?q=Ritual of the Machine); [Viscerid Armor](http://magiccards.info/query?q=Viscerid Armor); [Yavimaya Ancients](http://magiccards.info/query?q=Yavimaya Ancients)
 * ME3: [Chromium](http://magiccards.info/query?q=Chromium); [Frost Giant](http://magiccards.info/query?q=Frost Giant); [Hunding Gjornersen](http://magiccards.info/query?q=Hunding Gjornersen); [Marhault Elsdragon](http://magiccards.info/query?q=Marhault Elsdragon)
 * ME4: [Last Chance](http://magiccards.info/query?q=Last Chance)
 * MED: [Brothers of Fire](http://magiccards.info/query?q=Brothers of Fire); [Granite Gargoyle](http://magiccards.info/query?q=Granite Gargoyle); [Mindstab Thrull](http://magiccards.info/query?q=Mindstab Thrull)
 * MGDC: [Radiant Flames](http://magiccards.info/query?q=Radiant Flames); [Stasis Snare](http://magiccards.info/query?q=Stasis Snare)
 * MIR: [Brushwagg](http://magiccards.info/query?q=Brushwagg); [Chaos Charm](http://magiccards.info/query?q=Chaos Charm); [Coral Fighters](http://magiccards.info/query?q=Coral Fighters); [Crypt Cobra](http://magiccards.info/query?q=Crypt Cobra); [Horrible Hordes](http://magiccards.info/query?q=Horrible Hordes); [Ivory Charm](http://magiccards.info/query?q=Ivory Charm); [Merfolk Seer](http://magiccards.info/query?q=Merfolk Seer); [Seedling Charm](http://magiccards.info/query?q=Seedling Charm); [Serene Heart](http://magiccards.info/query?q=Serene Heart); [Teeka's Dragon](http://magiccards.info/query?q=Teeka's Dragon); [Tranquil Domain](http://magiccards.info/query?q=Tranquil Domain); [Unfulfilled Desires](http://magiccards.info/query?q=Unfulfilled Desires); [Unyaro Bee Sting](http://magiccards.info/query?q=Unyaro Bee Sting); [Vitalizing Cascade](http://magiccards.info/query?q=Vitalizing Cascade)
 * MLP: [Blight Herder](http://magiccards.info/query?q=Blight Herder)
 * NMS: [Parallax Dementia](http://magiccards.info/query?q=Parallax Dementia)
 * ONS: [Fever Charm](http://magiccards.info/query?q=Fever Charm); [Misery Charm](http://magiccards.info/query?q=Misery Charm); [Piety Charm](http://magiccards.info/query?q=Piety Charm); [Trickery Charm](http://magiccards.info/query?q=Trickery Charm); [Vitality Charm](http://magiccards.info/query?q=Vitality Charm)
 * PO2: [Abyssal Nightstalker](http://magiccards.info/query?q=Abyssal Nightstalker)
 * POR: [Last Chance](http://magiccards.info/query?q=Last Chance)
 * PTK: [Warrior's Oath](http://magiccards.info/query?q=Warrior's Oath)
 * S99: [Last Chance](http://magiccards.info/query?q=Last Chance)
 * SCG: [Aven Farseer](http://magiccards.info/query?q=Aven Farseer); [Fatal Mutation](http://magiccards.info/query?q=Fatal Mutation); [Frozen Solid](http://magiccards.info/query?q=Frozen Solid); [Root Elemental](http://magiccards.info/query?q=Root Elemental); [Uncontrolled Infestation](http://magiccards.info/query?q=Uncontrolled Infestation); [Woodcloaker](http://magiccards.info/query?q=Woodcloaker)
 * STH: [Duct Crawler](http://magiccards.info/query?q=Duct Crawler); [Thalakos Deceiver](http://magiccards.info/query?q=Thalakos Deceiver)
 * TMP: [Dauthi Mindripper](http://magiccards.info/query?q=Dauthi Mindripper)
 * TSB: [Craw Giant](http://magiccards.info/query?q=Craw Giant); [Swamp Mosquito](http://magiccards.info/query?q=Swamp Mosquito)
 * TSP: [Lim-Dul the Necromancer](http://magiccards.info/query?q=Lim-Dul the Necromancer); [Zealot il-Vec](http://magiccards.info/query?q=Zealot il-Vec)
 * VIS: [Dwarven Vigilantes](http://magiccards.info/query?q=Dwarven Vigilantes); [Goblin Swine-Rider](http://magiccards.info/query?q=Goblin Swine-Rider); [Hearth Charm](http://magiccards.info/query?q=Hearth Charm); [Hope Charm](http://magiccards.info/query?q=Hope Charm); [Lightning Cloud](http://magiccards.info/query?q=Lightning Cloud); [Mortal Wound](http://magiccards.info/query?q=Mortal Wound); [Raging Gorilla](http://magiccards.info/query?q=Raging Gorilla); [Suq'Ata Assassin](http://magiccards.info/query?q=Suq'Ata Assassin)
 * VMA: [Ophidian](http://magiccards.info/query?q=Ophidian)
 * WTH: [Bone Dancer](http://magiccards.info/query?q=Bone Dancer); [Goblin Grenadiers](http://magiccards.info/query?q=Goblin Grenadiers); [Ophidian](http://magiccards.info/query?q=Ophidian)

### Release 1.4.4v1 + 1.4.4v2 (2015-09-07)
Only installed to public servers - no client release.

**FIXES**
* Multiple bugs that caused exceptions and other server problems.
* Metalworker - Fixed null pointer exception of the mana ability.

### Release 1.4.4v0 (2015-09-05)

**NEW FEATURES**
* Automatic order for triggers can be set (use context menu on the triggers list window).
* Option for automatically set trigger order if all triggers have the same text.
* Option to autopass priority after putting a spell to stack.
* Option to autopass priority after putting activated ability to the stack.
* Automatic answers for "YES"/"NO" requests (use context menu on the buttons).

**FIXES**
* Fixed a bug of deck import not finding cards that were never included in regular core or expansion sets (e.g. Command Tower). The deck imports are now case insensitive (and so a little bit slower).
* Fixed wrong card numbers of some Fifthedition cards. Smoke, Stasis, SeaSerpent, Tsunami, Spirit Link, Mind Warp, Recall, Flare.
* Buyback - Fixed that the buyback spell with activated buyback returned also to hand if the spell fizzled or was countered.
* Phasing - Fixed that idirect phasing (attachments of permanents with phasing) were not phased out with the permanent they attached to.
* Commander - Fixed that a player has lost by commander damage was posted continuously to the game log while the multiplayer game was ongoing.
* Fixed that conditional mana (e.g. River of Tears) did not trigger mana adding effects like Vorinclex, Voice of Hunger.
* Fixed a bug that order of triggered abilities of tokens were not shown to human player and the UI was locked.
* Fixed some cards where effects for put into play tokens were not applied to all tokens if multiple tokens (e.g. caused by Doubling Season) were put into play.
* Lieutenant - Fixed that the Lieutenant effects were also applied if the commander was controlled by another player as the commander owner.
* Fixed that the new early way to add counters to permanents entering the battlefield (e.g. used for Undying and Persist) checked effects while the permanents was not already set to Zone battlefield. That caused e.g. the ability of Tatterkite not to work at that time.
* Split cards - Fixed a bug when split cards get copied (e.g. by Isochron Scepter) refering still to the copied card.
* Protection - Fixed that protection from spells is also checked for determining if a spell can be cast due to have a valid target available.
* Hideaway - Fixed a bug with playing lands from exile not working.
* Fixed a bug that ended continuous effects were not already removed before an aura enters the battlefield (e.g. Brago, King Eternal + Pentarch Ward combo).
* Supend - Fixed that the haste ability lasted also if a creature brought into play by supend if the creature left and returned the battlefield by another effect than suspend.
* Landfall - Fixed a bug that the check if a land was player did not work always correctly.

**CARD SPECIFIC FIXES**
* Aven Windreader - Fixed that the reveal ability did only show the card to the controller of the ability and that the card was removed from libraray instead only shown.
* Brimaz, King of Oreskos - Fixed that a attacker blocked by Brimaz was not able to set the damage assign order between Brimaz and cat tokens.
* Burning-Tree Shaman - Fixed target handling (using always the target from first time the ability triggered).
* Cabal Slaver - Fixed that the discard effect for damaged opponents did not work.
* Chain of Vapor - Fixed that the copied spell did nor work correctly.
* Deathbellow Raider - Fixed that attacking was not forced.
* Diluvian Primordial - Fixed that the spells cast were not moved to exile.
* Followed Footsteps - Fixed that the token copy was not working correctly if the target was already copying something (e.g. a Cryptoplasm).
* Goblin Recruiter - Fixed that the goblins cards put on top of the library were not revealed.
* Hazezon Tamar - Fixed that the token was wrongly created on the next upkeep instead of the next upkeep of the controller.
* Kira, Great Glass-Spinner - Some fixes to the triggered ability that controlled creatures gain.
* Leeching Bite - Fixed target handling to use correctly two target instances.
* Liliana, Defiant Necromancer - Fixed that the emblem ability did only trigger for controlled creatures dying instead correctly for all.
* Master of the Wild Hunt - Fixed that the damage that the controller of the targeted creature could assign was handled targeted and so hexproof could wrongly block that assignment.
* Marauding Maulhorn - Fixed that attacking was not forced.
* Megrim - Fixed target handling (using always the target from first time the ability triggered).
* Mighty Emergence - Fixed that the effect also worked for not controlled creatures.
* Mishra, Artificer Prodigy - Fixed that artifact put into play with it's triggered ability where wrongly handled face down.
* Molten Psyche - Fixed that abilities of permanents moved to library triggered from later card draw or putting cards into play.
* Momir Vig, Simic Visionary - Fixed, that the revealed card was wrongly moved to bottom of library if it's not creature instead of staying at top of library.
* Oblation - Fixed that abilities of the permanent moved to library triggered from later card draw.
* Oloro, Ageless Ascetic - Fixe dthat the life loss was wrongly dealt as damage to the opponents.
* Opalescence - Fixed that the dependent effect (613.7) Opalescence was applied before the effect of Enchanted Evening if Opalescence was cast earlier.
* Reciprocate - Fixed wrong casting cost.
* Rite of Passage - Fixed wrong tooltip text.
* Roiling Terrain - Fixed exception bug as it was cast.
* Spellskite - Fixed a bug of log message. Fixed a bug that multiple targets from different target instances could be changed with one activation.
* Terastodon - Fixed that the targets of the triggered ability were NOT handled targeted.
* The Great Aurora - Fixed that abilities of permanents moved to library triggered from later card draw or putting cards into play.
* Warp World - Fixed that abilities of permanents moved to library triggered from later card draw or putting cards into play.
* Wheel of Sun and Moon - Fixed a bug that happened as Wheel of Sun and Moon tried to move the card of a spell cast to the library.
* Wild Swing - Fixed random target selection.
* Winds of Change - Fixed wrong order hadling of moving cards to libraray and draw.

**Added cards (434)**
 * 10E: [Denizen of the Deep](http://magiccards.info/query?q=Denizen of the Deep); [High Ground](http://magiccards.info/query?q=High Ground)
 * 2ED: [Conversion](http://magiccards.info/query?q=Conversion); [Cursed Land](http://magiccards.info/query?q=Cursed Land); [Feedback](http://magiccards.info/query?q=Feedback); [Living Artifact](http://magiccards.info/query?q=Living Artifact); [Sacrifice](http://magiccards.info/query?q=Sacrifice); [Two-Headed Giant of Foriys](http://magiccards.info/query?q=Two-Headed Giant of Foriys); [Vesuvan Doppelganger](http://magiccards.info/query?q=Vesuvan Doppelganger); [Wanderlust](http://magiccards.info/query?q=Wanderlust); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact)
 * 3ED: [Conversion](http://magiccards.info/query?q=Conversion); [Cursed Land](http://magiccards.info/query?q=Cursed Land); [Dwarven Weaponsmith](http://magiccards.info/query?q=Dwarven Weaponsmith); [Feedback](http://magiccards.info/query?q=Feedback); [Living Artifact](http://magiccards.info/query?q=Living Artifact); [Sacrifice](http://magiccards.info/query?q=Sacrifice); [Sorceress Queen](http://magiccards.info/query?q=Sorceress Queen); [Vesuvan Doppelganger](http://magiccards.info/query?q=Vesuvan Doppelganger); [Wanderlust](http://magiccards.info/query?q=Wanderlust); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact)
 * 4ED: [Ashnod's Battle Gear](http://magiccards.info/query?q=Ashnod's Battle Gear); [Conversion](http://magiccards.info/query?q=Conversion); [Cosmic Horror](http://magiccards.info/query?q=Cosmic Horror); [Cursed Land](http://magiccards.info/query?q=Cursed Land); [Detonate](http://magiccards.info/query?q=Detonate); [Feedback](http://magiccards.info/query?q=Feedback); [Living Artifact](http://magiccards.info/query?q=Living Artifact); [Sorceress Queen](http://magiccards.info/query?q=Sorceress Queen); [Tawnos's Weaponry](http://magiccards.info/query?q=Tawnos's Weaponry); [Wanderlust](http://magiccards.info/query?q=Wanderlust); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact)
 * 5ED: [Cursed Land](http://magiccards.info/query?q=Cursed Land); [Dark Maze](http://magiccards.info/query?q=Dark Maze); [Detonate](http://magiccards.info/query?q=Detonate); [Feedback](http://magiccards.info/query?q=Feedback); [Living Artifact](http://magiccards.info/query?q=Living Artifact); [Sorceress Queen](http://magiccards.info/query?q=Sorceress Queen); [Tawnos's Weaponry](http://magiccards.info/query?q=Tawnos's Weaponry); [Wanderlust](http://magiccards.info/query?q=Wanderlust); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact)
 * 9ED: [Biorhythm](http://magiccards.info/query?q=Biorhythm); [Final Punishment](http://magiccards.info/query?q=Final Punishment); [Rogue Kavu](http://magiccards.info/query?q=Rogue Kavu)
 * ALL: [Burnout](http://magiccards.info/query?q=Burnout)
 * ARC: [Yavimaya Dryad](http://magiccards.info/query?q=Yavimaya Dryad)
 * ARN: [Sorceress Queen](http://magiccards.info/query?q=Sorceress Queen)
 * ATQ: [Ashnod's Battle Gear](http://magiccards.info/query?q=Ashnod's Battle Gear); [Detonate](http://magiccards.info/query?q=Detonate); [Dwarven Weaponsmith](http://magiccards.info/query?q=Dwarven Weaponsmith); [Gate to Phyrexia](http://magiccards.info/query?q=Gate to Phyrexia); [Orcish Mechanics](http://magiccards.info/query?q=Orcish Mechanics); [Priest of Yawgmoth](http://magiccards.info/query?q=Priest of Yawgmoth); [Tawnos's Weaponry](http://magiccards.info/query?q=Tawnos's Weaponry)
 * BFZ: [Barrage Tyrant](http://magiccards.info/query?q=Barrage Tyrant); [Blight Herder](http://magiccards.info/query?q=Blight Herder); [Breaker of Armies](http://magiccards.info/query?q=Breaker of Armies); [Brood Butcher](http://magiccards.info/query?q=Brood Butcher); [Canopy Vista](http://magiccards.info/query?q=Canopy Vista); [Cinder Glade](http://magiccards.info/query?q=Cinder Glade); [Coastal Discovery](http://magiccards.info/query?q=Coastal Discovery); [Defiant Bloodlord](http://magiccards.info/query?q=Defiant Bloodlord); [Dominator Drone](http://magiccards.info/query?q=Dominator Drone); [Drowner of Hope](http://magiccards.info/query?q=Drowner of Hope); [Eldrazi Devastator](http://magiccards.info/query?q=Eldrazi Devastator); [Felidar Cub](http://magiccards.info/query?q=Felidar Cub); [Forerunner of Slaughter](http://magiccards.info/query?q=Forerunner of Slaughter); [Gideon, Ally of Zendikar](http://magiccards.info/query?q=Gideon, Ally of Zendikar); [Gideon's Reproach](http://magiccards.info/query?q=Gideon's Reproach); [Guardian of Tazeem](http://magiccards.info/query?q=Guardian of Tazeem); [Hedron Archive](http://magiccards.info/query?q=Hedron Archive); [Hero of Goma Fada](http://magiccards.info/query?q=Hero of Goma Fada); [Incubator Drone](http://magiccards.info/query?q=Incubator Drone); [Kozilek's Channeler](http://magiccards.info/query?q=Kozilek's Channeler); [Lantern Scout](http://magiccards.info/query?q=Lantern Scout); [Mist Intruder](http://magiccards.info/query?q=Mist Intruder); [Nissa's Renewal](http://magiccards.info/query?q=Nissa's Renewal); [Oblivion Sower](http://magiccards.info/query?q=Oblivion Sower); [Omnath, Locus of Rage](http://magiccards.info/query?q=Omnath, Locus of Rage); [Oran-Rief Hydra](http://magiccards.info/query?q=Oran-Rief Hydra); [Prairie Stream](http://magiccards.info/query?q=Prairie Stream); [Radiant Flames](http://magiccards.info/query?q=Radiant Flames); [Retreat to Emeria](http://magiccards.info/query?q=Retreat to Emeria); [Rolling Thunder](http://magiccards.info/query?q=Rolling Thunder); [Ruinous Path](http://magiccards.info/query?q=Ruinous Path); [Sheer Drop](http://magiccards.info/query?q=Sheer Drop); [Skitterskin](http://magiccards.info/query?q=Skitterskin); [Smoldering Marsh](http://magiccards.info/query?q=Smoldering Marsh); [Sunken Hollow](http://magiccards.info/query?q=Sunken Hollow); [Titan's Presence](http://magiccards.info/query?q=Titan's Presence); [Ulamog, the Ceaseless Hunger](http://magiccards.info/query?q=Ulamog, the Ceaseless Hunger)
 * CSP: [Heidar, Rimewind Master](http://magiccards.info/query?q=Heidar, Rimewind Master); [Rime Transfusion](http://magiccards.info/query?q=Rime Transfusion); [Rimewind Cryomancer](http://magiccards.info/query?q=Rimewind Cryomancer); [Rimewind Taskmage](http://magiccards.info/query?q=Rimewind Taskmage)
 * DDP: [Dominator Drone](http://magiccards.info/query?q=Dominator Drone); [Forerunner of Slaughter](http://magiccards.info/query?q=Forerunner of Slaughter); [Oblivion Sower](http://magiccards.info/query?q=Oblivion Sower); [Sheer Drop](http://magiccards.info/query?q=Sheer Drop)
 * DIS: [Ratcatcher](http://magiccards.info/query?q=Ratcatcher)
 * DRK: [Hidden Path](http://magiccards.info/query?q=Hidden Path); [Scarwood Hag](http://magiccards.info/query?q=Scarwood Hag); [Wormwood Treefolk](http://magiccards.info/query?q=Wormwood Treefolk)
 * DST: [Pulse of the Forge](http://magiccards.info/query?q=Pulse of the Forge)
 * EXO: [High Ground](http://magiccards.info/query?q=High Ground); [Medicine Bag](http://magiccards.info/query?q=Medicine Bag); [Reckless Ogre](http://magiccards.info/query?q=Reckless Ogre); [Skyshroud Elite](http://magiccards.info/query?q=Skyshroud Elite)
 * FEM: [Ebon Praetor](http://magiccards.info/query?q=Ebon Praetor); [Fungal Bloom](http://magiccards.info/query?q=Fungal Bloom); [River Merfolk](http://magiccards.info/query?q=River Merfolk); [Spirit Shield](http://magiccards.info/query?q=Spirit Shield); [Spore Flower](http://magiccards.info/query?q=Spore Flower); [Thelonite Druid](http://magiccards.info/query?q=Thelonite Druid); [Thelonite Monk](http://magiccards.info/query?q=Thelonite Monk); [Zelyon Sword](http://magiccards.info/query?q=Zelyon Sword)
 * FNMP: [Roast](http://magiccards.info/query?q=Roast)
 * HML: [Aysen Highway](http://magiccards.info/query?q=Aysen Highway); [Dwarven Pony](http://magiccards.info/query?q=Dwarven Pony); [Veldrane of Sengir](http://magiccards.info/query?q=Veldrane of Sengir)
 * ICE: [Clairvoyance](http://magiccards.info/query?q=Clairvoyance); [Force Void](http://magiccards.info/query?q=Force Void); [Legions of Lim-Dul](http://magiccards.info/query?q=Legions of Lim-Dul); [Lightning Blow](http://magiccards.info/query?q=Lightning Blow); [Merieke Ri Berit](http://magiccards.info/query?q=Merieke Ri Berit); [Pyknite](http://magiccards.info/query?q=Pyknite); [Ray of Erasure](http://magiccards.info/query?q=Ray of Erasure); [Rime Dryad](http://magiccards.info/query?q=Rime Dryad); [Thermokarst](http://magiccards.info/query?q=Thermokarst); [Walking Wall](http://magiccards.info/query?q=Walking Wall); [Zuran Spellcaster](http://magiccards.info/query?q=Zuran Spellcaster)
 * INV: [Rogue Kavu](http://magiccards.info/query?q=Rogue Kavu)
 * JUD: [Mirror Wall](http://magiccards.info/query?q=Mirror Wall)
 * LEA: [Conversion](http://magiccards.info/query?q=Conversion); [Cursed Land](http://magiccards.info/query?q=Cursed Land); [Feedback](http://magiccards.info/query?q=Feedback); [Living Artifact](http://magiccards.info/query?q=Living Artifact); [Sacrifice](http://magiccards.info/query?q=Sacrifice); [Two-Headed Giant of Foriys](http://magiccards.info/query?q=Two-Headed Giant of Foriys); [Vesuvan Doppelganger](http://magiccards.info/query?q=Vesuvan Doppelganger); [Wanderlust](http://magiccards.info/query?q=Wanderlust); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact)
 * LEB: [Conversion](http://magiccards.info/query?q=Conversion); [Cursed Land](http://magiccards.info/query?q=Cursed Land); [Feedback](http://magiccards.info/query?q=Feedback); [Living Artifact](http://magiccards.info/query?q=Living Artifact); [Sacrifice](http://magiccards.info/query?q=Sacrifice); [Two-Headed Giant of Foriys](http://magiccards.info/query?q=Two-Headed Giant of Foriys); [Vesuvan Doppelganger](http://magiccards.info/query?q=Vesuvan Doppelganger); [Wanderlust](http://magiccards.info/query?q=Wanderlust); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact)
 * LEG: [Arcades Sabboth](http://magiccards.info/query?q=Arcades Sabboth); [Cosmic Horror](http://magiccards.info/query?q=Cosmic Horror); [Hyperion Blacksmith](http://magiccards.info/query?q=Hyperion Blacksmith); [Lady Caleria](http://magiccards.info/query?q=Lady Caleria); [Livonya Silone](http://magiccards.info/query?q=Livonya Silone); [Part Water](http://magiccards.info/query?q=Part Water); [Tor Wauki](http://magiccards.info/query?q=Tor Wauki); [Tuknir Deathlock](http://magiccards.info/query?q=Tuknir Deathlock)
 * LGN: [Akroma's Devoted](http://magiccards.info/query?q=Akroma's Devoted); [Aven Warhawk](http://magiccards.info/query?q=Aven Warhawk); [Cloudreach Cavalry](http://magiccards.info/query?q=Cloudreach Cavalry); [Covert Operative](http://magiccards.info/query?q=Covert Operative); [Daru Sanctifier](http://magiccards.info/query?q=Daru Sanctifier); [Defender of the Order](http://magiccards.info/query?q=Defender of the Order); [Glintwing Invoker](http://magiccards.info/query?q=Glintwing Invoker); [Keeper of the Nine Gales](http://magiccards.info/query?q=Keeper of the Nine Gales); [Liege of the Axe](http://magiccards.info/query?q=Liege of the Axe); [Patron of the Wild](http://magiccards.info/query?q=Patron of the Wild); [Primal Whisperer](http://magiccards.info/query?q=Primal Whisperer); [Skinthinner](http://magiccards.info/query?q=Skinthinner); [Smokespew Invoker](http://magiccards.info/query?q=Smokespew Invoker); [Sunstrike Legionnaire](http://magiccards.info/query?q=Sunstrike Legionnaire); [Vile Deacon](http://magiccards.info/query?q=Vile Deacon); [Wingbeat Warrior](http://magiccards.info/query?q=Wingbeat Warrior)
 * LRW: [Boggart Loggers](http://magiccards.info/query?q=Boggart Loggers)
 * MBP: [Aeronaut Tinkerer](http://magiccards.info/query?q=Aeronaut Tinkerer); [Arashin Sovereign](http://magiccards.info/query?q=Arashin Sovereign); [Archfiend of Depravity](http://magiccards.info/query?q=Archfiend of Depravity); [Boltwing Marauder](http://magiccards.info/query?q=Boltwing Marauder); [Chandra, Fire of Kaladesh](http://magiccards.info/query?q=Chandra, Fire of Kaladesh); [Chandra, Roaring Flame](http://magiccards.info/query?q=Chandra, Roaring Flame); [Dragon Fodder](http://magiccards.info/query?q=Dragon Fodder); [Dragonlord's Servant](http://magiccards.info/query?q=Dragonlord's Servant); [Dragonscale General](http://magiccards.info/query?q=Dragonscale General); [Evolving Wilds](http://magiccards.info/query?q=Evolving Wilds); [Flamerush Rider](http://magiccards.info/query?q=Flamerush Rider); [Foe-Razer Regent](http://magiccards.info/query?q=Foe-Razer Regent); [Gideon, Battle-Forged](http://magiccards.info/query?q=Gideon, Battle-Forged); [Harbinger of the Hunt](http://magiccards.info/query?q=Harbinger of the Hunt); [Jace, Telepath Unbound](http://magiccards.info/query?q=Jace, Telepath Unbound); [Jace, Vryn's Prodigy](http://magiccards.info/query?q=Jace, Vryn's Prodigy); [Kytheon, Hero of Akros](http://magiccards.info/query?q=Kytheon, Hero of Akros); [Liliana, Defiant Necromancer](http://magiccards.info/query?q=Liliana, Defiant Necromancer); [Liliana, Heretical Healer](http://magiccards.info/query?q=Liliana, Heretical Healer); [Necromaster Dragon](http://magiccards.info/query?q=Necromaster Dragon); [Nissa, Sage Animist](http://magiccards.info/query?q=Nissa, Sage Animist); [Nissa, Vastwood Seer](http://magiccards.info/query?q=Nissa, Vastwood Seer); [Pristine Skywise](http://magiccards.info/query?q=Pristine Skywise); [Sage-Eye Avengers](http://magiccards.info/query?q=Sage-Eye Avengers); [Sultai Charm](http://magiccards.info/query?q=Sultai Charm); [Temur War Shaman](http://magiccards.info/query?q=Temur War Shaman)
 * ME2: [Angel of Fury](http://magiccards.info/query?q=Angel of Fury); [Burnout](http://magiccards.info/query?q=Burnout); [Ebon Praetor](http://magiccards.info/query?q=Ebon Praetor); [Fungal Bloom](http://magiccards.info/query?q=Fungal Bloom); [Spore Flower](http://magiccards.info/query?q=Spore Flower); [Thelonite Druid](http://magiccards.info/query?q=Thelonite Druid); [Thermokarst](http://magiccards.info/query?q=Thermokarst); [Wolf Pack](http://magiccards.info/query?q=Wolf Pack); [Zuran Spellcaster](http://magiccards.info/query?q=Zuran Spellcaster)
 * ME3: [Arcades Sabboth](http://magiccards.info/query?q=Arcades Sabboth); [Corrupt Eunuchs](http://magiccards.info/query?q=Corrupt Eunuchs); [Cosmic Horror](http://magiccards.info/query?q=Cosmic Horror); [Desperate Charge](http://magiccards.info/query?q=Desperate Charge); [Fevered Strength](http://magiccards.info/query?q=Fevered Strength); [Forced Retreat](http://magiccards.info/query?q=Forced Retreat); [Ghostly Visit](http://magiccards.info/query?q=Ghostly Visit); [Guan Yu, Sainted Warrior](http://magiccards.info/query?q=Guan Yu, Sainted Warrior); [Guan Yu's 1,000-Li March](http://magiccards.info/query?q=Guan Yu's 1,000-Li March); [Hunting Cheetah](http://magiccards.info/query?q=Hunting Cheetah); [Lady Caleria](http://magiccards.info/query?q=Lady Caleria); [Lightning Blow](http://magiccards.info/query?q=Lightning Blow); [Liu Bei, Lord of Shu](http://magiccards.info/query?q=Liu Bei, Lord of Shu); [Livonya Silone](http://magiccards.info/query?q=Livonya Silone); [Riding the Dilu Horse](http://magiccards.info/query?q=Riding the Dilu Horse); [Shu Soldier-Farmers](http://magiccards.info/query?q=Shu Soldier-Farmers); [Slashing Tiger](http://magiccards.info/query?q=Slashing Tiger); [Stolen Grain](http://magiccards.info/query?q=Stolen Grain); [Sun Ce, Young Conquerer](http://magiccards.info/query?q=Sun Ce, Young Conquerer); [Tor Wauki](http://magiccards.info/query?q=Tor Wauki); [Trip Wire](http://magiccards.info/query?q=Trip Wire); [Tuknir Deathlock](http://magiccards.info/query?q=Tuknir Deathlock); [Wei Night Raiders](http://magiccards.info/query?q=Wei Night Raiders); [Wormwood Treefolk](http://magiccards.info/query?q=Wormwood Treefolk); [Young Wei Recruits](http://magiccards.info/query?q=Young Wei Recruits); [Zodiac Dragon](http://magiccards.info/query?q=Zodiac Dragon)
 * ME4: [Conversion](http://magiccards.info/query?q=Conversion); [Detonate](http://magiccards.info/query?q=Detonate); [Gate to Phyrexia](http://magiccards.info/query?q=Gate to Phyrexia); [Orcish Mechanics](http://magiccards.info/query?q=Orcish Mechanics); [Rockslide Ambush](http://magiccards.info/query?q=Rockslide Ambush); [Tawnos's Weaponry](http://magiccards.info/query?q=Tawnos's Weaponry); [Two-Headed Giant of Foriys](http://magiccards.info/query?q=Two-Headed Giant of Foriys); [Warp Artifact](http://magiccards.info/query?q=Warp Artifact); [Wicked Pact](http://magiccards.info/query?q=Wicked Pact)
 * MED: [Orcish Mechanics](http://magiccards.info/query?q=Orcish Mechanics); [River Merfolk](http://magiccards.info/query?q=River Merfolk); [Vesuvan Doppelganger](http://magiccards.info/query?q=Vesuvan Doppelganger); [Walking Wall](http://magiccards.info/query?q=Walking Wall); [Wanderlust](http://magiccards.info/query?q=Wanderlust)
 * MIR: [Benthic Djinn](http://magiccards.info/query?q=Benthic Djinn); [Dirtwater Wraith](http://magiccards.info/query?q=Dirtwater Wraith); [Goblin Scouts](http://magiccards.info/query?q=Goblin Scouts); [Nettletooth Djinn](http://magiccards.info/query?q=Nettletooth Djinn)
 * MMQ: [Cave Sense](http://magiccards.info/query?q=Cave Sense); [Cavern Crawler](http://magiccards.info/query?q=Cavern Crawler); [Haunted Crossroads](http://magiccards.info/query?q=Haunted Crossroads); [Tiger Claws](http://magiccards.info/query?q=Tiger Claws); [Vine Dryad](http://magiccards.info/query?q=Vine Dryad)
 * MOR: [Grimoire Thief](http://magiccards.info/query?q=Grimoire Thief); [Lunk Errant](http://magiccards.info/query?q=Lunk Errant); [Merrow Witsniper](http://magiccards.info/query?q=Merrow Witsniper)
 * MRD: [Detonate](http://magiccards.info/query?q=Detonate); [Dross Scorpion](http://magiccards.info/query?q=Dross Scorpion)
 * NMS: [Flowstone Armor](http://magiccards.info/query?q=Flowstone Armor); [Woodripper](http://magiccards.info/query?q=Woodripper)
 * ODY: [Flame Burst](http://magiccards.info/query?q=Flame Burst); [Muscle Burst](http://magiccards.info/query?q=Muscle Burst); [Pardic Firecat](http://magiccards.info/query?q=Pardic Firecat)
 * ONS: [Airdrop Condor](http://magiccards.info/query?q=Airdrop Condor); [Biorhythm](http://magiccards.info/query?q=Biorhythm); [Harsh Mercy](http://magiccards.info/query?q=Harsh Mercy)
 * PLC: [Heroes Remembered](http://magiccards.info/query?q=Heroes Remembered); [Serendib Sorcerer](http://magiccards.info/query?q=Serendib Sorcerer)
 * PLS: [Planeswalker's Favor](http://magiccards.info/query?q=Planeswalker's Favor); [Planeswalker's Fury](http://magiccards.info/query?q=Planeswalker's Fury); [Planeswalker's Mirth](http://magiccards.info/query?q=Planeswalker's Mirth); [Planeswalker's Scorn](http://magiccards.info/query?q=Planeswalker's Scorn)
 * PO2: [Angel of Fury](http://magiccards.info/query?q=Angel of Fury); [Denizen of the Deep](http://magiccards.info/query?q=Denizen of the Deep); [Extinguish](http://magiccards.info/query?q=Extinguish); [Jagged Lightning](http://magiccards.info/query?q=Jagged Lightning); [Mystic Denial](http://magiccards.info/query?q=Mystic Denial)
 * POR: [Alabaster Dragon](http://magiccards.info/query?q=Alabaster Dragon); [Ingenious Thief](http://magiccards.info/query?q=Ingenious Thief); [Mystic Denial](http://magiccards.info/query?q=Mystic Denial); [Nature's Cloak](http://magiccards.info/query?q=Nature's Cloak); [Wicked Pact](http://magiccards.info/query?q=Wicked Pact)
 * PTK: [Borrowing the East Wind](http://magiccards.info/query?q=Borrowing the East Wind); [Broken Dam](http://magiccards.info/query?q=Broken Dam); [Burning Fields](http://magiccards.info/query?q=Burning Fields); [Cao Ren, Wei Commander](http://magiccards.info/query?q=Cao Ren, Wei Commander); [Corrupt Court Official](http://magiccards.info/query?q=Corrupt Court Official); [Corrupt Eunuchs](http://magiccards.info/query?q=Corrupt Eunuchs); [Council of Advisors](http://magiccards.info/query?q=Council of Advisors); [Desert Sandstorm](http://magiccards.info/query?q=Desert Sandstorm); [Desperate Charge](http://magiccards.info/query?q=Desperate Charge); [Extinguish](http://magiccards.info/query?q=Extinguish); [False Mourning](http://magiccards.info/query?q=False Mourning); [Flanking Troops](http://magiccards.info/query?q=Flanking Troops); [Forced Retreat](http://magiccards.info/query?q=Forced Retreat); [Ghostly Visit](http://magiccards.info/query?q=Ghostly Visit); [Guan Yu, Sainted Warrior](http://magiccards.info/query?q=Guan Yu, Sainted Warrior); [Guan Yu's 1,000-Li March](http://magiccards.info/query?q=Guan Yu's 1,000-Li March); [Hunting Cheetah](http://magiccards.info/query?q=Hunting Cheetah); [Liu Bei, Lord of Shu](http://magiccards.info/query?q=Liu Bei, Lord of Shu); [Ma Chao, Western Warrior](http://magiccards.info/query?q=Ma Chao, Western Warrior); [Mystic Denial](http://magiccards.info/query?q=Mystic Denial); [Poison Arrow](http://magiccards.info/query?q=Poison Arrow); [Return to Battle](http://magiccards.info/query?q=Return to Battle); [Riding Red Hare](http://magiccards.info/query?q=Riding Red Hare); [Riding the Dilu Horse](http://magiccards.info/query?q=Riding the Dilu Horse); [Rockslide Ambush](http://magiccards.info/query?q=Rockslide Ambush); [Sage's Knowledge](http://magiccards.info/query?q=Sage's Knowledge); [Shu Defender](http://magiccards.info/query?q=Shu Defender); [Shu Grain Caravan](http://magiccards.info/query?q=Shu Grain Caravan); [Shu Soldier-Farmers](http://magiccards.info/query?q=Shu Soldier-Farmers); [Sima Yi, Wei Field Marshal](http://magiccards.info/query?q=Sima Yi, Wei Field Marshal); [Slashing Tiger](http://magiccards.info/query?q=Slashing Tiger); [Spring of Eternal Peace](http://magiccards.info/query?q=Spring of Eternal Peace); [Stolen Grain](http://magiccards.info/query?q=Stolen Grain); [Sun Ce, Young Conquerer](http://magiccards.info/query?q=Sun Ce, Young Conquerer); [Taoist Mystic](http://magiccards.info/query?q=Taoist Mystic); [Trained Cheetah](http://magiccards.info/query?q=Trained Cheetah); [Trip Wire](http://magiccards.info/query?q=Trip Wire); [Virtuous Charge](http://magiccards.info/query?q=Virtuous Charge); [Wei Ambush Force](http://magiccards.info/query?q=Wei Ambush Force); [Wei Night Raiders](http://magiccards.info/query?q=Wei Night Raiders); [Wielding the Green Dragon](http://magiccards.info/query?q=Wielding the Green Dragon); [Wolf Pack](http://magiccards.info/query?q=Wolf Pack); [Wu Admiral](http://magiccards.info/query?q=Wu Admiral); [Wu Scout](http://magiccards.info/query?q=Wu Scout); [Yellow Scarves Troops](http://magiccards.info/query?q=Yellow Scarves Troops); [Young Wei Recruits](http://magiccards.info/query?q=Young Wei Recruits); [Yuan Shao's Infantry](http://magiccards.info/query?q=Yuan Shao's Infantry); [Zhang He, Wei General](http://magiccards.info/query?q=Zhang He, Wei General); [Zhang Liao, Hero of Hefei](http://magiccards.info/query?q=Zhang Liao, Hero of Hefei); [Zhao Zilong, Tiger General](http://magiccards.info/query?q=Zhao Zilong, Tiger General); [Zodiac Dragon](http://magiccards.info/query?q=Zodiac Dragon); [Zuo Ci, the Mocking Sage](http://magiccards.info/query?q=Zuo Ci, the Mocking Sage)
 * RAV: [Disembowel](http://magiccards.info/query?q=Disembowel); [Grozoth](http://magiccards.info/query?q=Grozoth); [Psychic Drain](http://magiccards.info/query?q=Psychic Drain)
 * S99: [Denizen of the Deep](http://magiccards.info/query?q=Denizen of the Deep); [Extinguish](http://magiccards.info/query?q=Extinguish); [Ingenious Thief](http://magiccards.info/query?q=Ingenious Thief); [Jagged Lightning](http://magiccards.info/query?q=Jagged Lightning); [Nature's Cloak](http://magiccards.info/query?q=Nature's Cloak); [Wicked Pact](http://magiccards.info/query?q=Wicked Pact)
 * SCG: [Final Punishment](http://magiccards.info/query?q=Final Punishment); [Vengeful Dead](http://magiccards.info/query?q=Vengeful Dead)
 * TMP: [Knight of Dawn](http://magiccards.info/query?q=Knight of Dawn)
 * TOR: [Balshan Collaborator](http://magiccards.info/query?q=Balshan Collaborator); [Dwell on the Past](http://magiccards.info/query?q=Dwell on the Past); [Liquify](http://magiccards.info/query?q=Liquify); [Narcissism](http://magiccards.info/query?q=Narcissism); [Pardic Collaborator](http://magiccards.info/query?q=Pardic Collaborator); [Slithery Stalker](http://magiccards.info/query?q=Slithery Stalker); [Zombie Trailblazer](http://magiccards.info/query?q=Zombie Trailblazer)
 * TSB: [Merieke Ri Berit](http://magiccards.info/query?q=Merieke Ri Berit)
 * TSP: [Basalt Gargoyle](http://magiccards.info/query?q=Basalt Gargoyle); [Cloudchaser Kestrel](http://magiccards.info/query?q=Cloudchaser Kestrel); [Corpulent Corpse](http://magiccards.info/query?q=Corpulent Corpse); [D'Avenant Healer](http://magiccards.info/query?q=D'Avenant Healer); [Dementia Sliver](http://magiccards.info/query?q=Dementia Sliver); [Drudge Reavers](http://magiccards.info/query?q=Drudge Reavers); [Flamecore Elemental](http://magiccards.info/query?q=Flamecore Elemental); [Foriysian Interceptor](http://magiccards.info/query?q=Foriysian Interceptor); [Ith, High Arcanist](http://magiccards.info/query?q=Ith, High Arcanist); [Keldon Halberdier](http://magiccards.info/query?q=Keldon Halberdier); [Molder](http://magiccards.info/query?q=Molder); [Pendelhaven Elder](http://magiccards.info/query?q=Pendelhaven Elder); [Scarwood Treefolk](http://magiccards.info/query?q=Scarwood Treefolk); [Sprout](http://magiccards.info/query?q=Sprout); [Squall Line](http://magiccards.info/query?q=Squall Line); [Stormcloud Djinn](http://magiccards.info/query?q=Stormcloud Djinn); [Tectonic Fiend](http://magiccards.info/query?q=Tectonic Fiend); [Thrill of the Hunt](http://magiccards.info/query?q=Thrill of the Hunt); [Unyaro Bees](http://magiccards.info/query?q=Unyaro Bees); [Verdant Embrace](http://magiccards.info/query?q=Verdant Embrace); [Viashino Bladescout](http://magiccards.info/query?q=Viashino Bladescout); [Viscerid Deepwalker](http://magiccards.info/query?q=Viscerid Deepwalker); [Viscid Lemures](http://magiccards.info/query?q=Viscid Lemures); [Wormwood Dryad](http://magiccards.info/query?q=Wormwood Dryad); [Wurmcalling](http://magiccards.info/query?q=Wurmcalling); [Yavimaya Dryad](http://magiccards.info/query?q=Yavimaya Dryad)
 * USG: [Elvish Herder](http://magiccards.info/query?q=Elvish Herder); [Endoskeleton](http://magiccards.info/query?q=Endoskeleton); [Faith Healer](http://magiccards.info/query?q=Faith Healer); [Jagged Lightning](http://magiccards.info/query?q=Jagged Lightning); [Spire Owl](http://magiccards.info/query?q=Spire Owl); [Witch Engine](http://magiccards.info/query?q=Witch Engine)
 * VIS: [Feral Instinct](http://magiccards.info/query?q=Feral Instinct); [Jamuraan Lion](http://magiccards.info/query?q=Jamuraan Lion); [Solfatara](http://magiccards.info/query?q=Solfatara)
 * WTH: [Alabaster Dragon](http://magiccards.info/query?q=Alabaster Dragon); [Striped Bears](http://magiccards.info/query?q=Striped Bears)
