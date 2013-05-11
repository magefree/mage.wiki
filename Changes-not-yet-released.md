## Release 1.0.X
### Fixes
**General**
* The tooltip rule text is more precise to start with uppercase characters.
* Missing modern format and some constructed formats are added to the formats available on the public server.

**Online play**
* If a user disconnects with the disconnect or close button of MAGE, he is removed from the list of players immediately.
* If a user disconnects from a server, the table chat window content is cleared now.

**Game**
* Fixed a bug that FreeForAll multiplayer games were never finished because no player got wins counted. Only losses were counted.
* The frame around the avatar of the active player is set to green instead of red. So it's distinguishable from the red frame around avatars of players that already lost in a free for all game.
* Players can't no more watch their own games. The action will be ignored.
* The player name showed when hovering with the mouse over the avatar image is shown more vertically centered, to prevent overlapping of frame and player name.
* Join messages during a game are shown in the chat area instead of the game log area.
* Fixed a bug that for the game log that the object name was not set for tokens that already left the battlefield.
* Elf Tokens - Created tokens have now the correct name enabling images for the created tokens.

**AI**
* In games against the AI spells cast by a human player with target cards in graveyard or hand do no more sometime fizzle without a reasonable cause. 
* AI will no longer attack with creatures at 0 power.

**Abilities/Effects**
* Living Weapon - added reminder text for tooltip rule text.

**Cards**
* Bane Alley Broker - The controller can now reveal and target the face down exiled card.
* Blood Vassal - The ability with sacrifice Blood Vassal costs is now a mana ability.
* Creakwood Liege - Created tokens have now the correct name enabling images for the created tokens.
* Curse of the Nightly Hunt - Curse is now applied to the correct player.
* Forbidden Orchard - Fixed wrong card name (was Forbidden Orchad). Second ability triggers now also, if Forbidden Orchard gains another mana ability and it is used.
* Goblin Trenches - Created tokens have now the correct name enabling images for the created tokens.
* Gorilla Warrior - Fixed wrong card name (was GorillaWarrior).
* Greenweaver Druid - The mana producing ability is now handled as mana ability.
* Hidden Strings - Handling is fixed to rules.
* Isperia's Skywatch - Fixed wrong card name (was Isperias Skywatch).
* Joraga Treespeaker - The ability assigned to elves is now a mana ability.
* Kazuul, Tyrant of the Cliffs - Created tokens have now the correct name enabling images for the created tokens.
* Krark Clan Stoker - The ability with sacrifice costs is now a mana ability.
* Meloku the Clouded Mirror - Created tokens have now the correct name enabling images for the created tokens. 
* Mulch - The displayed reveal window has now the correct titel.
* Myojin of Life's Web - Fixed wrong card name (was Myojin of Lifes Web).
* Myojin of Night's Reach - Fixed wrong card name (was Myojin of Nights Reach).
* Penumbra Bobcat - Created tokens have now the correct name enabling images for the created tokens.
* Penumbra Kavu - Created tokens have now the correct name enabling images for the created tokens.
* Penumbra Wurm - Created tokens have now the correct name enabling images for the created tokens.
* Praetors's Grasp - The controller can now reveal and target the face down exiled card.
* Primordial Hydra - The counter doubling triggers now replacement effects concerning counters (i.e. Corpsejack Menace).
* Reito Lantern - Fixed wrong card name (was Reito Latern).
* Restoration Angel - Fixed not correct text to select Restoration Angel's target.
* Sachi, Daughter of Seshiro - The gained ability is now a mana ability.
* Scarecrone - To draw a card you have to sacrifice now a Scarecrow creature instead of a Scarecrone.
* Terror of Krion Pass - Its effect concerns now only werewolves of the controller of Terror of Krion Pass.
* Turn Aside - fixed that turn Aside did not allow to target spells with more than one target object.
* Wand of the Elements - Created tokens have now the correct name enabling images for the created tokens.
* Zarichi Tiger - Fixed wrong card name (was ZarichiTiger).

### Enhancements
**General**
* Added Dragon's Maze as a set.
* Updated banned and restricted cards of the implemented formats.

**Online Play**
* Used Username is shown in the Titelbar of the MAGE window.
* Username length can now be defined in the server configuration (set to 4 -14 chars for public server).

**Card Editor**
* Dragon's Maze boosters are generated with the special land card slot

**Game**
* The game log shows now at the start of each game a match score, listing all involved players of the match and the number of their wins and losses.
* The tip text about the hotkeys is shown in the chat area instead of in the game log area.
* The text about the turn number in the game log are shown in a different color, to make the game log easier readable.
* Setting of the new table dialog like game type, wins etc. are saved and used again, if you craete a table after you restarted MAGE.

**Newly supported keywords**
* Split cards are supported (some comparing rules are not yet correctly supported - example rule 708.6a).
* Fuse of split cards is supported.

**Example Decks**
* Dragon's Maze intro packs and event decks.
* More sample decks.

**New cards (xxx):**
Dragon Maze set (without Trait Doctoring)