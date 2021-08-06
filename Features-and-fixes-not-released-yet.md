Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New cards and sets
* 

## Other
* 

## Abilities fixes
* Additional costs - added support of X costs on free cast (example: Kicker X, see Thieving Skydiver and Etali, Primal Storm combo);
* Alternative costs - fixed that it highlighting cards as playable without enough mana (example: Devastating Master);
* Foretell - fixed that it can cause rollback errors in some rare use cases with lands (#8044);
* As an additional cost discard X cards - fixed wrong text (example: Channeled Force, Firestorm);
* Target colored cards/creatures - fixed game freeze on cards in deck (example: Angel's Herald and other Herald cards);

## Cards fixes
* Charmed Pendant - fixed empty dialog on no choices (#8101);
* Ranar the Ever-Watchful - fixed rollback error on usage;
* Mutual Destruction - fixed that it doesn't gain flash even if you control a permanent with flash (#8102);
* Jadzi, Oracle of Arcavios - improved support with MDF cards (#7842);
* Twinning Glass - removed unnecessary confirm dialog (#4721);
* Elite Spellbinder - fixed wrong playable status for exiled card;
* Arcus Acolyte - fixed that it affecting creatures with +1/+1 counters rather than ones without (#8095);
* Zaffai, Thunder Conductor - fixed that it allows to choose opponent instead random (#8094);
* Intet, The Dreamer - fixed rollback error on trigger (#8090);
* Island Sanctuary - fixed that it could trigger in other players draw steps (#7999);
