### Release 1.4.8v1 (2016-01-31)

**FIXES**

* Fixed that surge created exceptions for rule tooltip text generation.
* Fixed a problem with the history chat command for user without matches.
* Fixed a bug that put back auras always under owners control instead of abilities controller (e.g. triggered ability of It That Betrays).
* Fixed that the Genju enchantments did not return to hand from graveyard.
* Fixed a bug of OnOpponentsTurnCondition (used by Illusionist's Gambit, Wake the Dead, Siren's Call, Reset).
* Fixed a bug were abilities could trigger when a permanent was moved to graveyard but the triggering ability from the moved permanent were removed at that time.
* Fixed possible null pointer exception for commander cast count.

**CARD FIXES**

* Brutal Expulsion - Fix that it don't send damaged planeswalker to exile.
* Centaur Vinecrasher - Fixed that the triggered ability to return it to hand did not work.
* Do or Die - Fixed that the second pile did include all permanents and not only creatures that are not included in the first pile.
* Eternity Vessel - Fixed that the charge counters were not added while entering the battlefield.
* Flash of Insight - Fixed that its effect did not work from gaveyard.
* Ghostway - Fixed that only one card was returned to the battlefield.
* Hedonist's Trove - Fixed that all players could play the exiled cards.
* Kabira Evangel - Fixed that if the triggered ability triggered multiple times during one turn, it did not work correctly for different colors.* Mask of Avacyn - Fixed tooltip text.
* Lignify - Fixed that existing subtypes of the enchanted creature were not removed.
* Oath of Lieges - Fixed that wrongly the controller was always able to choose to use the search effect instead of only the active player.
* Quicken - Fixed possible null pointer exception.
* Victory's Herald - Added missing Flying ability.

**Added cards (18)**
 * 2ED: [Celestial Prism](http://magiccards.info/query?q=Celestial Prism)
 * 3ED: [Celestial Prism](http://magiccards.info/query?q=Celestial Prism)
 * 4ED: [Celestial Prism](http://magiccards.info/query?q=Celestial Prism); [Eternal Warrior](http://magiccards.info/query?q=Eternal Warrior)
 * 5ED: [Eternal Warrior](http://magiccards.info/query?q=Eternal Warrior)
 * CHK: [Moonring Mirror](http://magiccards.info/query?q=Moonring Mirror); [Uba Mask](http://magiccards.info/query?q=Uba Mask)
 * FNMP: [Smash to Smithereens](http://magiccards.info/query?q=Smash to Smithereens)
 * ICE: [Thunder Wall](http://magiccards.info/query?q=Thunder Wall)
 * LEA: [Celestial Prism](http://magiccards.info/query?q=Celestial Prism)
 * LEB: [Celestial Prism](http://magiccards.info/query?q=Celestial Prism)
 * LEG: [Eternal Warrior](http://magiccards.info/query?q=Eternal Warrior)
 * LRW: [Ceaseless Searblades](http://magiccards.info/query?q=Ceaseless Searblades)
 * ME2: [Thunder Wall](http://magiccards.info/query?q=Thunder Wall)
 * MOR: [Morsel Theft](http://magiccards.info/query?q=Morsel Theft)
 * ODY: [Simplify](http://magiccards.info/query?q=Simplify)
 * TMP: [Abandon Hope](http://magiccards.info/query?q=Abandon Hope); [Scorched Earth](http://magiccards.info/query?q=Scorched Earth)

### Release 1.4.8v0 (2016-01-23)

**NEW FUNCTIONS**
* A user history column was added to the user list and table waiting dialog that shows for each user some statistics. How many matches and/or tournaments he attended in the past and how many quits and/or disconnects happened for him.
* The command "\history [username] or \h [username] shows the history of a user in the private chat. Also for users currently not online.

**FIXES**
* Fixed a bug that conditional colorless mana was not removed from mana pool if mana pool was emptied.
* Added missing types to the non creature subtypes to check to be every creature type.
* Fixed some problems with creating additional colorless mana.
* Fixed a bug of block requirement check.
*Fixed that tap events were send multiple times if attacker was tapped untapped and tapped again (etc.). So you could abuse e.g. Vampire Envoy.

**CARD FIXES**

* Akoum Flameseeker - Fixed wrong discard and draw handling.
* Alhammarret's Archive - Fixed that the draw effect was also applied on cards drawn from other players.
* Aquamorph Entity - Fixed that it did not work correctly if it was turned face up.
* Cragganwick Cremator - Fixed that wrongly the target player discards a card instead of the spell controller.
* Form of the Dragon - Fixed tooltip text.
* Glittering Wish - Fixed that splitt spells mit monocolored halves of different colors are considered multicolored for non stack zones.
* Immobilizer Eldrazi - Fixed wrong tooltip text.
* Knowledge Pool - Fixed that the player could not correctly select from the exiled cards.
* Nissa's Judgment - Fixed that the target opponent creature was wrongly selected during resolution instead of declaration.
* Nissa's Judgment - Fixed that the supply counters power raise was not calculated for the damge dealt to target creature.
* Press into Service - Fixed missing haste und untap effect.
* Realm Razer - Fixed that the lands were not returned under owners control.
* Reckless Bushwhacker - Fixed that the boost and haste ability was also applied to Reckless Bushwhacker itself.
* Ruin in Their Wake - Fixed that the player could not select the basic land.
* Saddleback Lagac - Fixed that support could target Saddleback Lagac itself.
* Stone Idol Trap - Fixed that the token was removed at the next end step instead correctly at your next end step.
* Tatterkite - Fixed that it was not prevented to add counters if the counters were added while Tatterkite entered the battlöefield (e.g. Undying).
* Tribute to Hunger - Fixed that the sacrifice was wrongly handled targeted.

**Added cards (22)**
 * DST: [Tears of Rage](http://magiccards.info/query?q=Tears of Rage)
 * NMS: [Stronghold Gambit](http://magiccards.info/query?q=Stronghold Gambit)
 * ME2: [Elemental Augury](http://magiccards.info/query?q=Elemental Augury); [Portent](http://magiccards.info/query?q=Portent)
 * LEA: [Library of Leng](http://magiccards.info/query?q=Library of Leng)
 * DIS: [Carom](http://magiccards.info/query?q=Carom)
 * LGN: [Elvish Soultiller](http://magiccards.info/query?q=Elvish Soultiller)
 * 3ED: [Library of Leng](http://magiccards.info/query?q=Library of Leng)
 * ME4: [Library of Leng](http://magiccards.info/query?q=Library of Leng)
 * 2ED: [Library of Leng](http://magiccards.info/query?q=Library of Leng)
 * MED: [Urza's Bauble](http://magiccards.info/query?q=Urza's Bauble)
 * MRD: [Neurok Familiar](http://magiccards.info/query?q=Neurok Familiar); [Rust Elemental](http://magiccards.info/query?q=Rust Elemental)
 * PLC: [Dismal Failure](http://magiccards.info/query?q=Dismal Failure)
 * 4ED: [Library of Leng](http://magiccards.info/query?q=Library of Leng)
 * 5ED: [Library of Leng](http://magiccards.info/query?q=Library of Leng); [Portent](http://magiccards.info/query?q=Portent); [Urza's Bauble](http://magiccards.info/query?q=Urza's Bauble)
 * ICE: [Elemental Augury](http://magiccards.info/query?q=Elemental Augury); [Portent](http://magiccards.info/query?q=Portent); [Urza's Bauble](http://magiccards.info/query?q=Urza's Bauble)
 * LEB: [Library of Leng](http://magiccards.info/query?q=Library of Leng)
