### Release 1.3.dev 2014-10-18v3 (2014-10-25)
**New**
* Player state in tournament panel shows now if a player is currently sideboarding.
* Set **Betrayers of Kamigawa** is complete now.

**Fixeds**
* Fixes to put token onto the battlefield that's a copy of creature on the battlefield effects that copy creatures that already copy other creatures.
* Updated banned card list for commander.
* Fixed that a check for the submitted deck was wrongly also made for limited tournaments.
* Commander - Fixed that a countered commander could not be moved instead to command zone if he left the stack.
* Overload - Fixed that Overload ability can't be used to cast a spell without mana to pay.
* Fixed bug of player handling if player left during sideboarding.
* Fixed ChatPanel transparency setting.
* Fixed player names text building for tournament match info.

**Fixed cards**
* Academy Rector - Fixed that the triggered abiliy did never work.
* Bile Blight - Fixed a bug that the object was not correctly copied
leading to error.
* Bow of Nylea - Fixed put on buttom of library effect.
* Iname Life Aspect - Fixed that the triggered abiliy did not work correctly.
* Loam Dweller - Fixed that no land could be selected for Loam Dwellers triggered ability.
* Obstinate Baloth - Fixed a bug that EntersBattlefieldTriggeredAbilities did not work if the triggering creature entered and left the battlefield during the resolution of an effect.
* Prossh, Skyraider of Kher - Fixed that the tokens were not created if the spell was countered.
* Roar of Jukai - Fixed that boost was assigned to blocking instead to blocked creatures.
* Scrivener - Fixed that also cards from other graveyards than from the controller could be selected.
* Surgical Extraction - Fixed search library handling so search can be prevented by replacement effect.
* Booster draft swiss - Fixed a bug that the draft object was not set to the tournament object. So the current booster / card was not shown in the tournament panel.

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