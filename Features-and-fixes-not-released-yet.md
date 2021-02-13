Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New cards
* Judgment (JUD, 2002), 1 card: xxx;
* Secret Lair: Ultimate Edition (SLU, 2020): ~50 reprints;

## New game modes
* Added experimental support of real life boosters (factory uses special cards list to cut off and insert cards to the boosters, more info can be found in [lethe.xyz website](https://www.lethe.xyz/mtg/collation/collation-overview.html);
* Real life boosters used for Kaldheim and Theros Beyond Death sets (#7529);

## Other
* Performance: memory usage optimization of deck editor for low end computers, now it can works with 400 MB settings (#7515);
* Performance: fixed 2x memory usage on second search (#7177);
* Images: added download support of localized images for double faces cards;
* Images: fixed wrong second side image after localized images download (you must re-download KHM and ZNR sets to fix it);
* Images: added more download stats (now you can see a progress of prepare stage);
* Sample decks: added 2004 MTG World Championship deck series (#7540, look at `\xmage\mage-client\sample-decks\2004\`);
* Server: fixed bloated error messages on wrong AI usage in new game dialogs (#7556);

## Abilities fixes
* Copy aura target - fixed missing aura re-targeting for copied aura (example: Orvar, the All-Form, see #7536, #6798);

## Cards fixes
* Valki, God of Lies - fixed that it return cards after blinks (#7561);
* Ascent of the Worthy - fixed chapter 3 and added choice info into game logs;
* Surtland Flinger - fixed that it doesn't sacrificing the chosen creature (#7554);
* Curse of the Swine - fixed wrong exile order and improved support with cards like Ranar the Ever-Watchful (#7544);
* Gor Muldrak, Amphinologist - fixed that it doesn't working correctly when a player controls no creatures (#7545);
* Colfenor, the Last Yew - fixed that it doesn't being able to target correctly;
* Axgard Armory - fixed that it doesn't revealing on the search;
* Marwyn, the Nurturer - fixed that it doesn't trigger on non elf permanents like Prowess of the Fair (#7535);
* Obscuring Haze - fixed rollback on usage (#7534);