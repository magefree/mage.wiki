## Release 0.10.1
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
* Some enchantments and equipments gained abilities to the permanents they are attached to. Now the abilties are handled correct as abilities of the enchantments and equipments (Lure, Heavy Arbalest, Infiltration Lens, Slow Motion, Canopy Cover, Blazing Torch. 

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

**New Cards (72)**
 * LEG: [Karakas](http://magiccards.info/query?q=Karakas)
 * LRW: [Caterwauling Boggart](http://magiccards.info/query?q=Caterwauling Boggart); [Gaddock Teeg](http://magiccards.info/query?q=Gaddock Teeg)
 * ONS: [Astral Slide](http://magiccards.info/query?q=Astral Slide); [Catapult Master](http://magiccards.info/query?q=Catapult Master)
 * BOK: [Jetting Glasskite](http://magiccards.info/query?q=Jetting Glasskite); [Kaijin of the Vanishing Touch](http://magiccards.info/query?q=Kaijin of the Vanishing Touch); [Kira, Great Glass-Spinner](http://magiccards.info/query?q=Kira, Great Glass-Spinner); [Minamo Sightbender](http://magiccards.info/query?q=Minamo Sightbender); [Psychic Spear](http://magiccards.info/query?q=Psychic Spear); [Shimmering Glasskite](http://magiccards.info/query?q=Shimmering Glasskite); [Soratami Mindsweeper](http://magiccards.info/query?q=Soratami Mindsweeper); [Sosuke's Summons](http://magiccards.info/query?q=Sosuke's Summons); [Sway of the Stars](http://magiccards.info/query?q=Sway of the Stars); [Tallowisp](http://magiccards.info/query?q=Tallowisp); [Teardrop Kami](http://magiccards.info/query?q=Teardrop Kami)
 * ARB: [Meddling Mage](http://magiccards.info/query?q=Meddling Mage)
 * EVE: [Flickerwisp](http://magiccards.info/query?q=Flickerwisp)
 * PCY: [Abolish](http://magiccards.info/query?q=Abolish)
 * DDF: [Abolish](http://magiccards.info/query?q=Abolish); [Catapult Master](http://magiccards.info/query?q=Catapult Master); [Saltblast](http://magiccards.info/query?q=Saltblast); [Sunlance](http://magiccards.info/query?q=Sunlance)
 * 6ED: [Enlightened Tutor](http://magiccards.info/query?q=Enlightened Tutor); [Mystical Tutor](http://magiccards.info/query?q=Mystical Tutor); [Wind Spirit](http://magiccards.info/query?q=Wind Spirit); [Worldly Tutor](http://magiccards.info/query?q=Worldly Tutor)
 * FEM: [Goblin War Drums](http://magiccards.info/query?q=Goblin War Drums)
 * GPT: [Gruul Nodorog](http://magiccards.info/query?q=Gruul Nodorog)
 * 5ED: [Goblin War Drums](http://magiccards.info/query?q=Goblin War Drums); [Imposing Visage](http://magiccards.info/query?q=Imposing Visage); [Wind Spirit](http://magiccards.info/query?q=Wind Spirit)
 * MMQ: [Two-Headed Dragon](http://magiccards.info/query?q=Two-Headed Dragon)
 * MRD: [Chalice of the Void](http://magiccards.info/query?q=Chalice of the Void)
 * APC: [AEther Mutation](http://magiccards.info/query?q=AEther Mutation); [Death Mutation](http://magiccards.info/query?q=Death Mutation); [Pernicious Deed](http://magiccards.info/query?q=Pernicious Deed)
 * 7ED: [Goblin War Drums](http://magiccards.info/query?q=Goblin War Drums)
 * ODY: [Demoralize](http://magiccards.info/query?q=Demoralize)
 * ICE: [Imposing Visage](http://magiccards.info/query?q=Imposing Visage); [Wind Spirit](http://magiccards.info/query?q=Wind Spirit)
 * 8ED: [Two-Headed Dragon](http://magiccards.info/query?q=Two-Headed Dragon)
 * UDS: [Metalworker](http://magiccards.info/query?q=Metalworker); [Thran Dynamo](http://magiccards.info/query?q=Thran Dynamo)
 * WWK: [Feral Contest](http://magiccards.info/query?q=Feral Contest); [Joraga Warcaller](http://magiccards.info/query?q=Joraga Warcaller); [Perimeter Captain](http://magiccards.info/query?q=Perimeter Captain); [Ruin Ghost](http://magiccards.info/query?q=Ruin Ghost); [Seer's Sundial](http://magiccards.info/query?q=Seer's Sundial); [Slingbow Trap](http://magiccards.info/query?q=Slingbow Trap); [Talus Paladin](http://magiccards.info/query?q=Talus Paladin); [Tuktuk Scrapper](http://magiccards.info/query?q=Tuktuk Scrapper); [Vastwood Zendikon](http://magiccards.info/query?q=Vastwood Zendikon)
 * DST: [Arcbound Worker](http://magiccards.info/query?q=Arcbound Worker); [Leonin Bola](http://magiccards.info/query?q=Leonin Bola)
 * PLS: [Meddling Mage](http://magiccards.info/query?q=Meddling Mage); [Orim's Chant](http://magiccards.info/query?q=Orim's Chant)
 * PLC: [Saltblast](http://magiccards.info/query?q=Saltblast); [Sunlance](http://magiccards.info/query?q=Sunlance); [Voidstone Gargoyle](http://magiccards.info/query?q=Voidstone Gargoyle)
 * TSP: [Mangara of Corondor](http://magiccards.info/query?q=Mangara of Corondor); [Two-Headed Sliver](http://magiccards.info/query?q=Two-Headed Sliver)
 * STH: [Mox Diamond](http://magiccards.info/query?q=Mox Diamond)
 * INV: [Artifact Mutation](http://magiccards.info/query?q=Artifact Mutation); [Aura Mutation](http://magiccards.info/query?q=Aura Mutation)
 * MIR: [Enlightened Tutor](http://magiccards.info/query?q=Enlightened Tutor); [Mystical Tutor](http://magiccards.info/query?q=Mystical Tutor); [Worldly Tutor](http://magiccards.info/query?q=Worldly Tutor)