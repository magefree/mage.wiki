## Release 1.0.X
### Fixes
**General**
* The player joins chat message in the chat window won't be repeated every time you go to the tables panel
* It's no longer possible to post empty messages in the chat windows

**Card Editor**

**Game**
* Dual lands check now if it's obvious which mana the user wants to produce and don't ask in this cases  which mana ability the player want to use.
* Tooltip rule text of cards in the select pile dialog will be shown in the foreground now and not behind the dialog.


**AI**
* AI should now be better in targeting good effects to own targets and bad effects to opponent targets.
* AI is now able to use other modes than the first from modal spells.
* AI announces now also the values for X spells. That mean that dependant targets will now be shown, when the spell is on the stack.

**Abilities/Effects**
* Fixed a bug that abilities (like all Merfolk creatures get +1/+1) weren't applied correct after the creature with that ability was controlled by opponent and the controll effect ended.
* If a source added a +1/+1 counter to a target, the effect should no longer fail, if the source isn't on the battlefield when the effect resolves.
* Drege - Updated rule texts with reminder and for order selection of the replacement effect a better text is shown.
* Extort - Decision and payment is handled now during resolution.
* Evolve - If triggerung creature has left the battlefield before resoltuion, the last known information from triggering creature is used.
* Flashback - Cost reduction effects should work now with Flashback
* Persist - Reminder text was added.
* Retrace - Cost reduction effects should work now with Retrace

**Cards**
* Alms Beast - The lifelink ability is now a static ability instead of a triggered ability.
* Balustrade spy - Target player is mandatory now.
* Blood feud - The spell fizzles now, if one of the targets is no longer legal during resolution. The second target must be different from the selected first taget now. The targets are mandatory now.
* Cryptic Command - The tap effect applies now only to opponent creatures instead to all.
* Domri rade - Its second ability fizzles now, if one of the targets is no longer legal during resolution. The second target must be different from the selected first taget now. The targets are mandatory now.
* Ember Beast - Can't attack or block alone abilities are handled correct now.
* Ethersworn Adjudicator - The destroy ability can now also target not controlled creatures or enchantments.
* Executioner's Swing - Improved target handling.
* Geist of Saint Traft - It's possible now to select who will be attacked by the token if defending player has one or more planeswalker on the battlefield.
* Grafted Exoskeleton - The triggered sacrifice ability should work now.
* Hero of Bladehold - It's possible now to select who will be attacked by the token if defending player has one or more planeswalker on the battlefield.
* Kessig Cagebreakers - It's possible now to select who will be attacked by the tokens if defending player has one or more planeswalker on the battlefield.
* Mana Bloom - The mana ability is now really handled as mana ability.
* Ogre Slumlord - The triggered ability triggers now for all dying nontoken creatures not only for controlled ones and is optional.
* Orim's Thunder - Fixed target handling.
* Pit fight - The spell fizzles now, if one of the targets is no longer legal during resolution. The second target must be different from the selected first taget now. The targets are mandatory now.
* Prey upon - The targets are mandatory now.
* Quest for Renewal - The triggered ability triggers now only if a creature you control is tapped instead for all permanents you control.
* Stillmoon Cavalier - Missing third ability was added. Protection ability is now only one ability.
* Ulvenwald Tracker - The activated ability fizzles now, if one of the targets is no longer legal during resolution. The second target must be different from the selected first taget now. The targets are mandatory now.
* Unbreathing Horde - If it would be dealt damage only one counter is now removed and not one counter per point of damage.
* Vizkopa Guildmage - Its second ability causes now lose live instead of damage.
* Wall of Roots - The mana ability is now really handled as mana ability.

### Enhancements
**AI**

**General**
* The server runs now a periodical job that removes all tables that are older than a definable time span to get rid of corrupt table entries.

**Card Editor**
* Import uses now always the newest released version of a card instead of a random select from all existing versions for each single card.

**Game**

**Newly supported keywords**
* Suspend

**Example Decks**
* More example decks for different formats

**New cards (xxx):**
