### Release 1.3.dev 2014-10-18v2
**Fixes**
* Reverted chat focus handling change.
* Fixed empty mana pool handling to handle multiple effects at the same time correctly.

* Artisan of Forms - Fixed that the copy effect did the copied creature not target.
* Changed draw message if a revealed card is drawn (e.g. Courser of Kruphix in play).

### Release 1.3.dev 2014-10-18
**New features**
* Constructed tournaments
* Tournaments and matches can now set a password that is needed to join the table.
* Battlefield has now some buttons for the skip hotkeys and old buttons are moved to this new area.
* Draft - Show draft time and draft progress in draft tournament panel.

**Fixes**
* Fixed Miracle handling (it's now also a triggered ability).
* Madness - Reworked Madness completely to be more rule accurate.
* F4/F5/F7 can also be used now without having priority.
* Tooltip of modal cards are now formatted with bullets per option.
* Fixed handling of CleanUp step if abilities trigger in that step (e.g. discard card with Madness)
* Fixed a bug of BecomesCreatureTargetEffect that to the target permanent the subtypes were not applied always.


**Fixed cards**
* Brigid, Hero of Kinsbaile - Fixed that the damage ability had no correct source reference.
* Goblin Charbelcher - Fixed a bug, that the return cards to library step looped endless.
* Helm of the Ghastlord - Fixed that the triggered ability only worked for combat damage instead correctly for all kind of damage.
* Masako the Humorless - Fixed that the thought as ability also worked unintended for creatures of opponents.
* Vastwood Animist - Fixed a bug that the activated ability was not correctly implemented as a P/T setting effect.
* Vile Requiem - Fixed bug that no targets could be choosen.