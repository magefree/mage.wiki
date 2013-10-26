## Release 1.2.0 dev 20131026

### Fixes

**Game**
* Deck generator - Fixed a bug that during the deck generation cards with multiple colored mana symbols of the same color were unintended rated higher. So all generated decks tend to include more or nearly only cards with double or tripple colored mana symbols and so ignoring other cards.
* Pop up menu - Set correct popup menu for the watcher of a game.
* Fixed a bug that tournament player was not removed correctly, if he left the tournament start panel.
* Fixed a bug that sometimes a conceding player could be wrongly set as the winner of the game. 
* Fixed more while loops running endless if a player left game at this time.
* In small layout the timer is no shown too.

**Abilities/Effects**
* Fixed a bug of mass destruction class (DestroyAllEffect) that the no regeneration allowed option was not applied (concerns ~50 cards).
* Fixed must be blocked by all creatures if able target effects to be not abilities of the targeted creatures (so e.g. a turn to frog does not neutralize the effect). 
* Fixed must be blocked by all creatures if able effects to take only place if the creature with the effect also attacks. Could produce dead locks in game. (Lure, Prized Unicorn, Bloodscent, Gift of the Deity, Revenge of the Hunted, Golgari Decoy, Indrik Umbra, Dangerous)

**Cards**
* Blightspeaker - Fixed that Blightspeaker also can select Rebel enchantment from library.
* Faerie Imposter - Fixed AI didn't handle target (TargetPermanent) correctly.
* Havengul Lich - Fixed that cards can only be cast if regularly possible and also fixed tooltip text.
* Juggernaut - Fixed can't be blocked by walls ability (Juggernaut itself could not block).
* Rampart Crawler - Fixed can't be blocked by walls ability (Rampart Crawler itself could not block).
* Xathrid Gorgon - Fixed that the targeted creatures didn't get colorless.

### Enhancements
**Deck editor**
* Text import ignores now summary lines with content like "20 creatures" or "10 other spells".

**Game list**
* User list shows in how many active games/tournaments a player has joined.

**Game**
* Added a new option to preferences to show player names permanently on game panel.
* Pop up menus -Added F2/F3/F4/F9 to menu.
* Some more actions are written to the game log.

**Other**
* New sample decks.

**Added cards (90)**
 * LEA: [Fastbond](http://magiccards.info/query?q=Fastbond)
 * LEB: [Fastbond](http://magiccards.info/query?q=Fastbond)
 * CHK: [Oathkeeper, Takeno's Daisho](http://magiccards.info/query?q=Oathkeeper, Takeno's Daisho); [Reverse the Sands](http://magiccards.info/query?q=Reverse the Sands); [Sift Through Sands](http://magiccards.info/query?q=Sift Through Sands); [Soulblast](http://magiccards.info/query?q=Soulblast); [Vassal's Duty](http://magiccards.info/query?q=Vassal's Duty)
 * BOK: [Mirror Gallery](http://magiccards.info/query?q=Mirror Gallery)
 * EVE: [Aerie Ouphes](http://magiccards.info/query?q=Aerie Ouphes); [Bloom Tender](http://magiccards.info/query?q=Bloom Tender); [Cauldron Haze](http://magiccards.info/query?q=Cauldron Haze); [Cauldron Haze](http://magiccards.info/query?q=Cauldron Haze); [Chaotic Backlash](http://magiccards.info/query?q=Chaotic Backlash); [Crackleburr](http://magiccards.info/query?q=Crackleburr); [Crag Puca](http://magiccards.info/query?q=Crag Puca); [Hatchet Bully](http://magiccards.info/query?q=Hatchet Bully); [Hateflayer](http://magiccards.info/query?q=Hateflayer); [Helix Pinnacle](http://magiccards.info/query?q=Helix Pinnacle); [Hotheaded Giant](http://magiccards.info/query?q=Hotheaded Giant); [Impelled Giant](http://magiccards.info/query?q=Impelled Giant); [Inside Out](http://magiccards.info/query?q=Inside Out); [Marshdrinker Giant](http://magiccards.info/query?q=Marshdrinker Giant); [Marshdrinker Giant](http://magiccards.info/query?q=Marshdrinker Giant); [Mindwrack Liege](http://magiccards.info/query?q=Mindwrack Liege); [Mirror Sheen](http://magiccards.info/query?q=Mirror Sheen); [Noggle Bandit](http://magiccards.info/query?q=Noggle Bandit); [Noggle Hedge-Mage](http://magiccards.info/query?q=Noggle Hedge-Mage); [Rekindled Flame](http://magiccards.info/query?q=Rekindled Flame); [Riverfall Mimic](http://magiccards.info/query?q=Riverfall Mimic); [Shrewd Hatchling](http://magiccards.info/query?q=Shrewd Hatchling); [Soul Reap](http://magiccards.info/query?q=Soul Reap); [Stigma Lasher](http://magiccards.info/query?q=Stigma Lasher); [Talara's Bane](http://magiccards.info/query?q=Talara's Bane); [Talara's Battalion](http://magiccards.info/query?q=Talara's Battalion); [Talara's Battalion](http://magiccards.info/query?q=Talara's Battalion); [Thunderblust](http://magiccards.info/query?q=Thunderblust); [Tilling Treefolk](http://magiccards.info/query?q=Tilling Treefolk); [Tilling Treefolk](http://magiccards.info/query?q=Tilling Treefolk); [Unnerving Assault](http://magiccards.info/query?q=Unnerving Assault); [Unwilling Recruit](http://magiccards.info/query?q=Unwilling Recruit)
 * RAV: [Suppression Field](http://magiccards.info/query?q=Suppression Field)
 * DIS: [Loaming Shaman](http://magiccards.info/query?q=Loaming Shaman); [Prahv, Spires of Order](http://magiccards.info/query?q=Prahv, Spires of Order)
 * 10E: [Soulblast](http://magiccards.info/query?q=Soulblast)
 * SCG: [Sliver Overlord](http://magiccards.info/query?q=Sliver Overlord)
 * TSB: [Desert](http://magiccards.info/query?q=Desert); [Essence Sliver](http://magiccards.info/query?q=Essence Sliver)
 * GPT: [Drowned Rusalka](http://magiccards.info/query?q=Drowned Rusalka)
 * 5DN: [Blasting Station](http://magiccards.info/query?q=Blasting Station)
 * ODY: [Blazing Salvo](http://magiccards.info/query?q=Blazing Salvo); [Blazing Salvo](http://magiccards.info/query?q=Blazing Salvo); [Cabal Patriarch](http://magiccards.info/query?q=Cabal Patriarch); [Caustic Tar](http://magiccards.info/query?q=Caustic Tar); [Decaying Soil](http://magiccards.info/query?q=Decaying Soil); [Dwarven Strike Force](http://magiccards.info/query?q=Dwarven Strike Force); [Engulfing Flames](http://magiccards.info/query?q=Engulfing Flames); [Firebolt](http://magiccards.info/query?q=Firebolt); [Frenetic Ogre](http://magiccards.info/query?q=Frenetic Ogre); [Ghastly Demise](http://magiccards.info/query?q=Ghastly Demise); [Kamahl's Desire](http://magiccards.info/query?q=Kamahl's Desire); [Magma Vein](http://magiccards.info/query?q=Magma Vein); [Minotaur Explorer](http://magiccards.info/query?q=Minotaur Explorer); [Molten Influence](http://magiccards.info/query?q=Molten Influence); [Mudhole](http://magiccards.info/query?q=Mudhole); [Need for Speed](http://magiccards.info/query?q=Need for Speed); [Pardic Swordsmith](http://magiccards.info/query?q=Pardic Swordsmith); [Price of Glory](http://magiccards.info/query?q=Price of Glory); [Rotting Giant](http://magiccards.info/query?q=Rotting Giant); [Tainted Pact](http://magiccards.info/query?q=Tainted Pact); [Tombfire](http://magiccards.info/query?q=Tombfire); [Zombie Assassin](http://magiccards.info/query?q=Zombie Assassin)
 * ARN: [Desert](http://magiccards.info/query?q=Desert)
 * 2ED: [Fastbond](http://magiccards.info/query?q=Fastbond)
 * PLC: [Fa'adiyah Seer](http://magiccards.info/query?q=Fa'adiyah Seer)
 * 3ED: [Fastbond](http://magiccards.info/query?q=Fastbond)
 * LGN: [Blade Sliver](http://magiccards.info/query?q=Blade Sliver); [Brood Sliver](http://magiccards.info/query?q=Brood Sliver); [Crypt Sliver](http://magiccards.info/query?q=Crypt Sliver); [Essence Sliver](http://magiccards.info/query?q=Essence Sliver); [Hunter Sliver](http://magiccards.info/query?q=Hunter Sliver); [Magma Sliver](http://magiccards.info/query?q=Magma Sliver); [Mistform Sliver](http://magiccards.info/query?q=Mistform Sliver); [Plated Sliver](http://magiccards.info/query?q=Plated Sliver); [Quick Sliver](http://magiccards.info/query?q=Quick Sliver); [Root Sliver](http://magiccards.info/query?q=Root Sliver); [Shifting Sliver](http://magiccards.info/query?q=Shifting Sliver); [Spectral Sliver](http://magiccards.info/query?q=Spectral Sliver); [Synapse Sliver](http://magiccards.info/query?q=Synapse Sliver); [Toxin Sliver](http://magiccards.info/query?q=Toxin Sliver); [Ward Sliver](http://magiccards.info/query?q=Ward Sliver)
