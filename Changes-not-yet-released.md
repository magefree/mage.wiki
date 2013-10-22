## Release 1.2.0 dev xxxxxxxx

### Fixes

**Game**
* Deck generator - Fixed a bug that during the deck generation cards with multiple colored mana symbols of the same color were unintended rated higher. So all generated decks tend to include more or nearly only cards with double or tripple colored mana symbols and so ignoring other cards.
* Pop up menu - Set correct popup menu for the watcher of a game.
* Fixed a bug that tournament player was not removed correctly, if he left the tournament start panel.
* Fixed a bug that sometimes a conceding player could be wrongly set as the winner of the game. 
* Fixed more while loops running endless if a player left game at this time.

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
* Pop up menus -Added F2/F3/F4/F9 to menu.