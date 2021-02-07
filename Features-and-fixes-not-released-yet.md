Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New game modes
* Custom jumpstart tourneys (you can upload your own jumpstart decks, see file example in `\xmage\mage-client\sample-decks\Jumpstart\` [folder](https://github.com/magefree/mage/blob/master/Mage.Client/release/sample-decks/Jumpstart/jumpstart_custom.txt))

## Game GUI improves
* Fixed that the playable card mark is not displayed for the second side after day/night button click;
* Improved ability picker dialog for double sides, split and adventure cards (if one side is playable then you can see ability name before play/cast it, see #7361);

## Commander and oathbreaker improves
* Fixed that some effects can't find MDF commanders on battlefield (example: Fierce Guardianship, #7504);
* Oathbreaker: fixed that some cards that refer to commander can affects signature spells too;

## Other
* Server: added loaded plugins stats and error message on outdated config.xml;

## Abilities fixes
* Landwalk abilities - fixed that it counting all lands instead defending player's (#7427);
* Flashback ability - fixed that split cards shows duplicated abilities in choose dialog (#7500);
* Kicker abilities - improved support with copied creature spells (example: Verazol, the Split Current, #7431, #7433);
* Copy target spell abilities - improve support of copied creature spells, now tokens will work same way as cards (bug example: lost kicked status for copied spell/token);
* Equip goaded - fixed in can't attack control in 2 player games (example: Bloodthirsty Blade, see #7466);

## Cards fixes
* Choice of Damnations - improved AI support, fixed rollback error in AI games;
* Pain's Reward - improved AI support, fixed rollback error in AI games;
* Volcano Hellion - improved AI support, fixed rollback error in AI games;
* Yawgmoth's Agenda - fixed that play from graveyard effect applies only to its controller (#7491);
* Mowu, Loyal Companion - fixed that it doesn't apply replacment effect to itself on ETB (#7111);
* Imoti, Celebrant of Bounty - fixed that it doesn't gives cascade to X spells (#7409);
* Repeated Reverberation - fixed rollback error on creatures cast (#7474);

