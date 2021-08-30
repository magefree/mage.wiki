Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New cards and sets
* New set: Adventures in the Forgotten Realms (AFR);
* Updated set: Forgotten Realms Commander (AFC) - new cards;
* Updated set: Secret Lair Drop (SLD) - new reprints;

## GUI improves
* Dungeons: added card hints with current and next rooms in card rules (#8012);
* Dungeons: added card popup hints in dungeon select dialog (#8012);
* Dungeons: added images download support (#8012);
* Card Viewer: fixed that Card Viewer can't open tokens list;
* Deck Editor: fixed multiple bugs and performance issues with Deck Editor and sets filter/search;

## Other
* Game: fixed wrong booster pass order in drafts (#8075);
* Game: improved mana cost symbols order to fit canonical order;

## Abilities fixes
* Roll die: improved support, now planar die compatible with roll die effects, improved AI support (#7989);
* Sacrifice as additional cost - fixed that you can't play card without legal targets for sacrifice (example: Devouring Greed, see #8097);
* Target permanent or suspended card - added AI support, fixed rollback errors in AI games (example: Shivan Sand-Mage, see #7896);
* Suspend ability - fixed that suspend can be activated from opponent's hand (AI related);

## Cards fixes
* Divine Intervention - reworked implementation;
* Waking the Troll - fixed that it sacrifice after chapter I (#8162);
* Shockmaw Dragon - fixed wrong damage trigger (#8155);
* Gauntlet of Power - fixed adding mana to the wrong mana pool (#8154);
* Scrounging Bandar - improved AI support;
* Hedonist's Trove - fixed that play from non hand effect doesn't work;
* Puppet Conjuror - fixed that it forces sacrifice on every upkeep (#8145);
* Glimpse the Cosmos - reworked implementation (#8144);
* Celestial Convergence - reworked implementation;
* Knights of the Black Rose - fixed rollback error on usage in monarch games;