[[All release notes|Changes-of-dev-releases]]

### Release 1.3.dev 2014-11-01v4 (2014-11-08)

**New features**
* Added Duel Commander format.

**Fixes**
* Fixed a bug that continuous effects of cards that were put onto battlefield not under owner control could be applied using the owner as controller. Fixes #604 (I guess).
* Fixed a bug that set wrong or did not reset to owner the controllerId of card abilities (lead to cards on hand that could not be cast because of put to battlefield from opponent before (e.g. with Bribery) than bounced to own hand, but owner is not able to play the card).
* Fixed misspelled card names of MTGO Legacy Cube (~300 cards with a trailing blank) and Ben's Cube (3 typos).
* Fixed commander format check. It ignores now mana symbols of reminder text like used for Extort (fixes #553).
* Fixed Batwing Brume, Cankerous Thirst, Invert the Skies, Moonhold, Unnerving Assault, Tin Street Hooligan, Dawnglow Infusion, Firespout where the condition if a special kind of mana was paid was always false.
* Commander - Players no longer go to a sideboarding phase during commander matches.
* Changed handling of tooltip size calculation.

**Fixed cards**
* Appetite for Brains - Fixed a bug that it could wrongly only exile creature cards.
* Aura Finesse - Fixed that the aura was wrongly also moved if the target creature was no valid target for the moved aura.
* Duskmantle Guildmage - Fixed possible NPE.
* Genesis Wave - Fixed that the cards were not revealed and it was not optional to put permanents to the battlefield.
* Living Death - Fixed a bug that wrongly all creatures were put onto battlefield under control of spell controller.
* Living End - Fixed a bug that wrongly all creatures were put onto battlefield under control of spell controller.
* Relic of Progenitus - Fixed cost from sacrifice to exile Relic of Progenitus.
* Squelch - Fixed that wrongly spells could be targeted.
* Suspension Field - Fixed that the enters the battlefield effect was not optional.

### Release 1.3.dev 2014-11-01v3 (2014-11-04)
**New features**
* Added MTGO Legacy Cube
* Alarm sound (60 seconds before auto submit) will now be played during deck constructing and sideboarding.

**Fixes**
* Fixed false default sorting of tables.
* Fixed a bug that the real tournament start time was not saved.
* Alarm sound (6 seconds before auto pick) will now only played if no card was picked yet.

### Release 1.3.dev 2014-11-01v2 (2014-11-02)
* Fixed a bug with table sort that caused the list of tables not to be updated.
* Some minor changes to content of list of open tables.

### Release 1.3.dev 2014-11-01
**New features**
* Tables - Some changes to table and match view (less columns, columns sortable). 
* Draft - Added display of player order to the draft panel.
* Draft - Added tray info for next card to pick if the XMage window is not active.
* Draft - Added possibility to mark a card to draft on timeout. 
* Draft - Added sounds to draft  (5 seconds warning, card picked).
* Example decks - Some legacy example decks from championship Philadelphia.
* Game - Added acustic an optical signals for use of skip buttons. 
* Game - Added logic to be able to auto select replacement effects.
* Swiss tournament - Set minimum possible number of swiss rounds in relation to number of players.
* Cubes - Added [Ben's Cube](http://cubetutor.com/viewcube/1) and the cube from www.mtgcube.com.

**Fixes**
* Outlast ability - Fixed typo of tooltip text.
* Conditional Mana- Fixed that conditional mana was not emptied at end of phase step.
* BecomesCreatureTargetEffect - Fixed a bug that type changing effects (e.g. 1st ability of Nissan Worldwaker) did wrongly always overwrite all subtypes.
* Fixed order of extra turns. Extra turns of a player were only performed before and after that players turn. That didn't handle the order of extra turns correctly.
* Morph - Fixed that copying a morph creature always copied the creature like it was face down.
* Fixed attack triggered ability. That could also trigger if the attack was undone before (e.g. Geist of Saint Traft).
* Fixed a bug that changing player type on new tournament panel started unwanted cascading change loop that needed longer time to resolve.
* Draft fixed a bug that mismatched the player draft order if a player was replaced by draftbot.

**Fixed cards**
* Angelic Arbiter - Fixed handling of the restriction effects.
* Copy Enchantment - Fixed a bug that it could not copy non aura enchantments.
* Chancellor of the Annex - Fixed second abilty that only triggered but did nothing.
* Living Death - Fixed bug that happened as graveyard was empty if Living Death was cast.
* Old Man of the Sea - Removed the wrong activation cost of {2}.
* Opt - Fixed missing reveal window.
* Painwracker Oni - Fixed typo of subtype check.
* Skirk Drill Sergeant - Fixed that all kind of permanents could be brought onto battlefield instead of only Goblin permanents.

### Added cards (32)
 * 10E: [Seedborn Muse](http://magiccards.info/query?q=Seedborn Muse)
 * 4ED: [Marsh Gas](http://magiccards.info/query?q=Marsh Gas)
 * 5DN: [Acquire](http://magiccards.info/query?q=Acquire)
 * 9ED: [Annex](http://magiccards.info/query?q=Annex); [Seedborn Muse](http://magiccards.info/query?q=Seedborn Muse)
 * CNS: [Academy Elite](http://magiccards.info/query?q=Academy Elite)
 * DDM: [Sadistic Augermage](http://magiccards.info/query?q=Sadistic Augermage)
 * DRK: [Marsh Gas](http://magiccards.info/query?q=Marsh Gas)
 * DST: [Fangren Firstborn](http://magiccards.info/query?q=Fangren Firstborn); [Savage Beating](http://magiccards.info/query?q=Savage Beating)
 * EXO: [Oath of Lieges](http://magiccards.info/query?q=Oath of Lieges)
 * ICE: [Illusions of Grandeur](http://magiccards.info/query?q=Illusions of Grandeur)
 * LGN: [Brontotherium](http://magiccards.info/query?q=Brontotherium); [Seedborn Muse](http://magiccards.info/query?q=Seedborn Muse)
 * LRW: [Elvish Branchbender](http://magiccards.info/query?q=Elvish Branchbender); [Rings of Brighthearth](http://magiccards.info/query?q=Rings of Brighthearth)
 * MIR: [Sacred Mesa](http://magiccards.info/query?q=Sacred Mesa)
 * MOR: [Distant Melody](http://magiccards.info/query?q=Distant Melody)
 * NMS: [Belbe's Portal](http://magiccards.info/query?q=Belbe's Portal)
 * ODY: [Delaying Shield](http://magiccards.info/query?q=Delaying Shield)
 * ONS: [Aggravated Assault](http://magiccards.info/query?q=Aggravated Assault); [Annex](http://magiccards.info/query?q=Annex); [Whipcorder](http://magiccards.info/query?q=Whipcorder)
 * RAV: [Sadistic Augermage](http://magiccards.info/query?q=Sadistic Augermage); [Thoughtpicker Witch](http://magiccards.info/query?q=Thoughtpicker Witch)
 * TMP: [Ghost Town](http://magiccards.info/query?q=Ghost Town)
 * TOR: [Overmaster](http://magiccards.info/query?q=Overmaster)
 * TSB: [Sacred Mesa](http://magiccards.info/query?q=Sacred Mesa)
 * TSP: [Paradox Haze](http://magiccards.info/query?q=Paradox Haze)
 * USG: [Gilded Drake](http://magiccards.info/query?q=Gilded Drake)
 * VIS: [Freewind Falcon](http://magiccards.info/query?q=Freewind Falcon); [Scalebane's Elite](http://magiccards.info/query?q=Scalebane's Elite)