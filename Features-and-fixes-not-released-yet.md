Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New cards
* Strixhaven: School of Mages (STX, 2021), 5 cards: Lorehold Command, Prismari Command, Quandrix Command, Silverquill Command, Witherbloom Command;

## Other
* AI: improved support of "as though mana" abilities (now computer can choose correct mana ability to pay, example: Draugr Necromancer);
* AI: improved spell ability choose for forced cast (example: cast target card without mana cost);
* Server: improved versioning to support new launcher (maven version numbers compatible, see #7515);
* GUI: improved spell ability choose for forced cast (now you can see only castable spells to choose);
* GUI: fixed that European Highlander games aren't visible in the lobby (#7612);

## Abilities fixes
* Damage to planeswalker - improved damage processing to permanents which is both a creature and a planeswalker (example: Gideon Jura, see #7592);
* Cascade - implemented latest oracle update (#7583);
* Cascade - fixed spell ability choose for forced cast of mdf and adventure cards (can contains one or both sides);
* Foretell/Foretold - fixed that it being uncastable after cost reduced to 0 (example: Ethereal Valkyrie, see #7607);
* Foretell/Foretold - fixed that you can look at opponent card (#7596);
* Attacked and isn't blocked conditional - fixed cards which trigger on unblocked attackers (example: Cloak of Confusion);

## Cards fixes
* Draugr Necromancer - fixed combo support with mdf/split/adventure cards (#7620);
* Draugr Necromancer - fixed that it doesn't allow snow mana to be used for exiled cards;
* Goblin Artisans - fixed that it doesn't work (#7629);
* Immortal Coil - fixed broken damage effect;
* Khalni Gem - fixed wrong targeting;
* Leyline of Combustion - fixed duplicated targeted triggers (example: Collective Brutality, see #7626, #7616);
* Archfiend's Vessel - fixed that it doesn't moving to exile (#7622);
* Gift of the Gargantuan - improved choices text;
* Faith's Reward - fixed that it counting cards which had left and re-entered graveyards;
* Fell Shepherd - fixed that it counting cards which had left and re-entered graveyards;
* Kruphix, God of Horizons and Horizon Stone - fixed endless replacement effect loop;
* King Harald's Revenge - fixed that it requiring all creatures to block rather than just one;
* Tibalt, Cosmic Impostor - fixed that emblem can't cast not owned cards (#7598);
* Spark Double - fixed duplicated counters on copying of another Spark Double (#7553);
* Geode Golem - fixed duplicated commander tax on damage trigger (#7593);
* Desertion - fixed rollback error on fizzled counter spell (#7613);
* Haldan, Avid Arcanist - fixed rollback error on usage without partner;
* King Narfi's Betrayal - fixed rollback error on no targets for exile;
* Elsha of the Infinite - fixed that it gives flash ability to cards in the hand instead library's top card (#7605);
* Rune of Might - fixed that it giving flying instead of trample through an equipment;
* Old-Growth Troll - fixed that card's copy doesn't trigger a death ability (#7601);
* Bane Alley Broker - improved implementation;
* Battle for Bretagard - fixed chapter III (#7599);
* Aquitect's Will - fixed that card's mana can't be used while casting spell (#7597);
* Haldan, Avid Arcanist - fixed that ability applying to all spells (#7585, #7589);
* Satyr Enchanter - fixed that draw trigger being optional (#7587);