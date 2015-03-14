[[All release notes|Changes-of-dev-releases]]

### Release 1.3.dev 2015-03-14v1

**ADDED**
* Dragons of Tarkir Set 179 of 264 cards included

**FIXES**
* Fixed a bug that replacemet effects did not work if the source object of the replacemet effect also changed zone.
* Storm counter - Moved the counter to hot key area to prevent area movement for small screen resolutions. Added an option in preferences to switch counter on/off.
* Storm - Fixed a bug that the number of copies for storm were calculated wrong if a card was cast multiple times in one turn (e.g. by Yawgmoth's Will).
* Bestow - Fixed handling of Bestow that left the bestow creature as ara on the battlefield after the enchanted creature died.
* Cascade - Fixed a bug that caused the controlling player to lose the game if all cards of the library were exiled with cascade although the cards were returned to library.
* Fixed a bug that could cause endless loop of applying replacement/prevention effects (e.g. prevent effect of Hedron-Field Purists) locking the UI.
* Suspend - Removed the use prompt for suspend spells that can't be cast without suspend (e.g. Ancestral Vision) because mana payment can't be undone at this point anyway.
* Convoke - Fixed a bug that for convoke was wrongly checked that a creature has to be in the graveyard of the controller.
* Fixed that manifested card wrongly went to exile face down.
* Fixed that exile costs were not applied if the exiled creature was not moved to the exile zone because of (e.g. commander) replacement effect. Exile costs are considered as paid now (117.11).


**CARD FIXES**
* AEtherspouts - Fixed a bug that could lead to endless loop if player left during resolution.
* Bant Charm - Fixed missing null pointer check.
* Epochrasite - Fixed the not working suspend handling.
* Comet Storm - Fixed wrong damage handling for target players.
* Cylian Elf - Fixed missing creature card type attribute.
* Daretti, Scrap Savant - Fixed a bug that the game is locked if multiple delayed triggered abilities from the emblem trigger.
* Extirpate - Fixed that non basic lands could not be selected.
* Geist of Saint Traft - Fixed that the Token was not exiled at end of combat.
* It That Betrayed - Fixed a bug that sacrificing controlled but not owned permanents came back to the battlefield of the controller of It That Betrayed
* Jhoira of the Ghitu - Fixed the not working suspend handling.
* Lobotomy - Fixed that non basic lands could not be selected.
* Natural Order - Fixed that it was possible to search for all green cards instead of only green creature cards.
* Nemesis of Mortals - Fixed that the cost reduction did not work for the monstrosity ability.
* Parallax Wave - Fixed a bug that always all exiled objects returned also if they were exiled by an earlier instance of Parallax Wave (combo with Opalescence).
* Suppression Field - Fixed that the effect was also applied to special actions (e.g. Convoke).
* Surgical Extraction - Fixed that non basic lands could not be selected.
* True-Name Nemesis - Fixed that the protection ability did not work correctly concerning abilities of cards of target player in graveyard (e.g. Vengeful Pharaoh).

**ADDED CARDS ()**
