## Release 0.10.X
### Fixes
**General**
* Fixed a bug that froze the client if you started to create a new game within 8 seconds after you finished the last game.
* Automatically generated decks use appropriate basic land if the deck is generated from limited sets.


**Card editor**

**Game**

**AI**
* Improvements to the blocking behaviour.
* If AI has to make a choice it chooses more random instead of always the first possible value. 
* AI uses now some logic to choose a useful creature type if it has to choose one.

**Abilities/Effects**
* Fixed a bug with the handling of equipments and aura enchantments staying connected when the "attached to" objects were exiled and returned back to battlefield directly after.
* Populate on an already populated token works now correct instead of creating a token with zero power and toughness.
* Human players can now announce X costs of X cost spells. So cost reduction will work for human players (support for AI is still missing).

**Cards**
* Angel of Serenity - Fixed a bug that the enteres the battlefield triggered ability was not resolved if all possible targets were selected. 
* Chemister's Trick - Fixed a bug with overload that affected creature's not forced to attack.
* Conquering Manticore - Added missing flying ability.
* Curse of the Bloody Tome - Triggered ability triggers now in the correct phase.
* Consume Spirit - Gain life effect works now correct.
* Dragon Broodmother - The devour ability of the tokens triggers now also for tokens beyond the first one.
* Electrolyze - Deals now corretly 2 instead of 3 damages.
* Fiend of the Shadows - Playing the exiled cards checks now for the rules for playing that card (e.g. 
timig restriction).
* Primal Clay - Fixed that the P/T of the chosen comes into play type were not applied in the correct layer, leading to wrong results if combined with other layered effects.
* Prophetic Prism - Fixed mana ability.

* Refelecting Pool - Fixed the mana ability.
* Restoration Angel - AI uses now the enters the battlefield ability correct.
* Somberwald Sage - Gives now 3 mana of one color and game won't be locked anymore if used. 
* Serra Avenger - Corrected redundant tooltip text and restriction effect implementation.

### Enhancements
**General**
* Added first parts for supporting a Commander Mode
* The add basic land function from deck editor for sealed or draft tournaments adds now the appropriate basic land for the sets of the selected boosters.
* The complete Gatcrash set was added to the card pool.

**Game**
* Windows for choices are shown centered now, instead at the left upper corner.

**Newly supported keywords**

**Example Decks**
* The 5 gatcrash intro packs were added.
* The 2 gatcrash event decks were added.

**New cards (xxx):**
