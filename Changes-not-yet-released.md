## Release 0.10.X
### Fixes
**General**
* Fixed a bug that froze the client if you started to create a new game within 8 seconds after you finished the last game.
* Automatically generated decks use appropriate basic land if the deck is generated from limited sets.
* Conflux set icons will be shown properly now.
* Cards from the 8th and 9th box set edition were removed that interfere the regular cards from 8th and 9th edition.

**Card Editor**
* A new sort mode for piles was added that distincts the color combinations of multicolor cards.

**Game**
* Flipped cards from the Kamigawa Cycle are properly displayed now in game.
* The tooltip text of exiled cards is no longer shown behind the card itself in the exile window.
* The tooltip text window is closed now, if the corresponding card under the mouse pointer moves away (e.g. from hand to battlefield).
* Shown target or connection arrows are removed from panel now properly after game ends or you if you switch to another panel/window.
* The display of the hand area is now properly resized and repositioned after changing the size of the mage window.
* The size of the tooltip window will now be increased if the text does not fit in the window using the default size.

**AI**
* Minor improvements to the blocking behaviour.
* If the AI has to make a choice it chooses now a random value instead of always the first possible value. 
* AI uses now some logic to choose a useful creature type if it has to choose one.
* AI handles now exiling cards if it's enchanted by Curse of Oblivion.

**Abilities/Effects**
* Fixed a bug with the handling of equipments and aura enchantments staying connected when the "attached to" object that was exiled and returned back to battlefield directly after (e.g. Cloudshift).
* Miracle cards are no longer revealed when the miracle ability is not used.
* Populate on an already populated token works now correct instead of creating a token with zero power and toughness.
* Human players have now to announce the value of X for spells that have a variable mana cost. Therefore cost reduction for X spells will work for human players (support for AI is still missing).
* Devour and Unleash - The replace effect does no longer remove the enter the battlefield event but only modify it.

**Cards**
* Alchemist's Refuge - It no longer allows to cast cards from zones where it's regulary not allowed to 
cast the cards from.
* All Is Dust * Now permanents from all players are destroyed not only the ones from controller of All Is Dust.
* Angel of Serenity - Fixed a bug that the enters the battlefield triggered ability was not resolved if all possible targets were selected. 
* Army of the Damned - Tokens enter the battlefield now tapped.
* Break of Day - Fateful hour condition will now only considered when the spell resolves and not also later in that turn.
* Chemister's Trick - Fixed a bug with overload that affected creature's not forced to attack.
* Conquering Manticore - Added missing flying ability.
* Curse of the Bloody Tome - Triggered ability triggers now in the correct phase.
* Consume Spirit - Gain life effect works now correct.
* Dragon Broodmother - The devour ability of the tokens triggers now also for tokens beyond the first one.
* Due Respect - The replace effect does no longer remove the enter the battlefield event but only modify it.
* Electrolyze - Deals now corretly 2 instead of 3 damages.
* Evil Twin - Fixed a bug that the twin did not get its except ability.
* Feast of Worms - Wrong card number was corrected (leaded to downloading of the wrong image).
* Fiend of the Shadows - Playing the exiled cards checks now for the rules for playing that card (e.g. 
timig restriction).
* Geistcatchers Rig - Its triggered ability works now.
* Greatbow Doyen - Its triggered ability for Archers works now also for creatures with changeling.
* Infinite Reflection - Fixed that the copy effect was applied also to the enchanted creature itself and to token permanents.
* Jace, Architect of Thougt - It's first ability triggers now also if an own planeswalker or an ally or its planeswalker is attacked.
* Karn Liberated - The restart the game effect of the third ability does now work with the correct cards (without Sideboard) and game abilities and effects now work after the restart.
* Miran Mettle - Metalcraft condition will now only considered when the spell resolves and not also later in that turn.
* Nissas's Chosen - Its triggered ability applies now only for itself.
* Orb of Dreams - The replace effect does no longer remove the enter the battlefield event but only modify it.
* Primal Clay - Fixed that the P/T of the chosen comes into play type were not applied in the correct layer, leading to wrong results if combined with other layered effects.
* Prophetic Prism - Fixed mana ability.
* Refelecting Pool - Fixed the mana ability.
* Restoration Angel - AI uses now the enters the battlefield ability correct.
* Somberwald Sage - Gives now 3 mana of one color and game won't be locked anymore if used. 
* Serra Avenger - Corrected redundant tooltip text and restriction effect implementation.
* Torpor Orb - Enteres the battlefield triggered abilities for creatures are correctly suppressed now.
* Tragic Slip - Morbid condition will now only considered when the spell resolves and not also later in that turn.
* Tomb Hex - Landfall condition will now only considered when the spell resolves and not also later in that turn.
* Urabrask the Hidden - The replace effect does no longer remove the enter the battlefield event but only modify it.
* Vampire Hexmage - Counters are removed correctly now.
* Volrath's Stronghold - A bug was fixed that led to a ClassCastException.
* Yeva, Natures Herald - It no longer allows to cast cards from zones where it's regulary not allowed to cast the cards from.

### Enhancements
**General**
* Added first parts for supporting a Commander Mode
* The add basic land function from deck editor for sealed or draft tournaments adds now the appropriate basic land for the sets of the selected boosters.
* All Gatcrash cards were added to the card pool.
* Gatecrash and the old Alpha, Beta, Revised and Unlimited sets were added to the set selection.

**Game**
* It's now possible to show the command zone for each player.
* If a player has an emblem, it's shown in the command zone of the player.
* Dialog windows for choices are shown centered now, instead at the left upper corner.
* Player enchants show now which player is enchanted by showing an arrow to the player.
* For multiple at the same time triggering abilities targets are shown in the tooltip text and by arrows.

**Newly supported keywords**
* Battalion, Bloodrush, Cipher, Evolve, Extort

**Example Decks**
* The 5 gatecrash intro pack decks were added.
* The 2 gatecrash event decks were added.
* Decks for standard and modern format from GPs or MTGO.

**New cards (xxx):**
