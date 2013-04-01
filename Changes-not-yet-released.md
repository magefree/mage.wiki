## Release 1.0.X
### Fixes
**General**
* A bug was fixed, that the list of players was sometimes not correctly updated.  
* The state of a tournament table is updated now correctly. Information about the number of seats was added.
* The player joins message in chat window will be shown now only, if the player isn't already in the room.
* The missing sound files are now included in client/plugin/sounds directory.

**Game**
* Tooltip rule text of cards in the select pile dialog will be shown in the foreground now and not behind the dialog.
* The hotkeys F4 and F9 can now be interrupted by pressing F3. F4 stops now also for declaring attackers. The new hotkey F2 can also be used to confirm messages.
* The placeholder {this} and {source} for selection of replacement effect order are replaced now with the correct names.
* The number of cards left in the deck is correctly displayed now also if the number is greater than 99.
* Fixed that sometimes at the begin of a turn creatures got mistakenly the optical effect for not beeing under its controller's control continuously since his or her most recent turn began.

**AI**
* AI should now be better in targeting good effects to own targets and bad effects to opponent targets.
* AI is now able to use other modes than the first from modal spells.
* AI announces now also the values for X spells. That mean that dependant targets will now be shown, when the spell is on the stack.

**Abilities/Effects**
* Fixed a bug that abilities (like all Merfolk creatures get +1/+1) weren't applied correct after the creature with that ability was controlled by opponent and the controll effect ended.
* If a source added a +1/+1 counter to a target, the effect should no longer fail, if the source isn't on the battlefield when the effect resolves.
* Convoke -  Fixed a bug that permanent tokens didn't work with Convoke.
* Drege - Updated rule texts with reminder and for order selection of the replacement effect a better text is shown.
* Echo - fixed the casting bug that was added with the 1.0.0 version.
* Extort - Decision and payment is handled now during resolution.
* Evolve - If triggerung creature has left the battlefield before resoltuion, the last known information from triggering creature is used.
* Flashback - Cost reduction effects should work now with Flashback
* Miracle - Fixed a bug that the miracle card could be cast for the reduced miracle costs, if the casts by miracle was canceled. 
* Persist - Reminder text was added.
* Retrace - Cost reduction effects should work now with Retrace
* Split Second - Does work now also for activated abilities (not only spells).

**Cards**
* Alms Beast - The lifelink ability is now a static ability instead of a triggered ability.
* Balustrade spy - Target player is mandatory now.
* Blood feud - The spell fizzles now, if one of the targets is no longer legal during resolution. The second target must be different from the selected first taget now. The targets are mandatory now.
* Carpet of Flowers - Added missing part of the rule tooltip text.
* Cryptic Command - The tap effect applies now only to opponent creatures instead to all.
* Domri rade - Its second ability fizzles now, if one of the targets is no longer legal during resolution. The second target must be different from the selected first taget now. The targets are mandatory now.
* Dread Slaver - Fixed a bug that the returned creature didn't get subtype Zombie and color black in addition to its colors and subtypes.
* Ember Beast - Can't attack or block alone abilities are handled correct now.
* Ethersworn Adjudicator - The destroy ability can now also target not controlled creatures or enchantments.
* Executioner's Swing - Improved target handling.
* Geist of Saint Traft - It's possible now to select who will be attacked by the token if defending player has one or more planeswalker on the battlefield.
* Grafted Exoskeleton - The triggered sacrifice ability should work now.
* Hero of Bladehold - It's possible now to select who will be attacked by the token if defending player has one or more planeswalker on the battlefield.
* Kabira Evangel - The protection ability works now also correctly if triggered multiple times during one turn.
* Kessig Cagebreakers - It's possible now to select who will be attacked by the tokens if defending player has one or more planeswalker on the battlefield.
* Lazav, Dimir Mastermind - The copy effect works now as intended (we hope so :-))
* Lord of the Undead - Boosts now all Zombies instead of only controlled Zombies.
* Mana Bloom - The mana ability is now really handled as mana ability.
* Mirrorworks - Fixed a bug that it didn't work for triggering artefacts that are still on the battlefield.
* Moonmist - Added the missing part of the tooltip rule text.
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
**General**
* The player joins chat message in the chat window won't be repeated every time you go to the tables panel
* It's no longer possible to post empty messages in the chat windows.
* If a player is disconnected, a " (discon.)" suffix is added to the name of the player.
* The server runs now a periodical job that removes all tables that are older than a definable time span to get rid of corrupt table entries.
* New Background images.
* The creator of a table can now remove the table by using the remove action from the list of tables (can be used to remove matches that became somehow broken.
* For a table are now shown the name of all players that joined the table.
* For normal matches the information about the number of wins was added.
* Finished matches and tournaments are shown now in the lower area with results.
* Added the "Modern" format to the list of available formats.

**Card Editor**
* Import uses now always the newest released version of a card instead of a random select from all existing versions for each single card.
* The view, the selected order and the pile toggle for the deck area are saved now in the java preferences (used for sideboarding, during a draft or deck building).

**Game**
* Tapped lands can now be untapped as long as the mana was not used for a spell.
* Dual lands check now if it's obvious which mana the user wants to produce and don't ask in this cases  which mana ability the player want to use.

**Newly supported keywords**
* Suspend
* Champion

**Example Decks**
* More example decks for different formats

**New cards (xxx):**
