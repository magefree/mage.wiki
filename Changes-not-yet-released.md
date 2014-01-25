## Release 1.3.0 dev2014-01-25

### Fixes
* Bestow - Fixed that creature with bestow went to graveyard if enchanted target got protection from a color of the bestow permanent (fixed already on public server).
* Commander - Fixed a bug that if a player lost due to 21 commander damage the message was repeated every time state base effect were checked during the rest of the game of the remaining players (fixed already on public server).

**Cards**
* Curse of Shallow Graves - Fixed that tokens did not enter the battlefield tapped.
* Curse of Shallow Graves - Changed outcome for better AI behaviour.
* Dungeon Geists - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Full Moon's Rise - Fixed that Werewolf creatures you control didn't have trample.
* Helm of Obedience - Added missing sacrifice source and put into play creature effect.
* Joraga Treespeaker - Fixed a bug, that elves did not get the mana ability from Level 5 of the Joraga Treespeaker (caused by wrong handling of continuous effects that added abilities that added abilities).
* Karn Liberated -  Fixed that targets of first and second ability were not mandatory.
* Oloro, Ageless Ascetic - Fixed a bug that second ability did not trigger properly.
* Polukranos, World Eater - Fixed a bug, that the damage made by the targeted creatures did not set the source correctly. So e.g. deathtouch was not applied to Polukranos.
* Shipbreaker Kraken - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Spinal Embrace - Fixed wrong casting costs.
* Thopter Assembly - Fixed the not working triggered ability.
* Tidebinder Mage - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Curse of Shallow Graves - Fixed that tokens did not enter the battlefield tapped.
* Curse of Shallow Graves - Changed outcome for better AI behaviour.
* Dungeon Geists - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Full Moon's Rise - Fixed that Werewolf creatures you control didn't have trample.
* Helm of Obedience - Added missing sacrifice source and put into play creature effect.
* Joraga Treespeaker - Fixed a bug, that elves did not get the mana ability from Level 5 of the Joraga Treespeaker (caused by wrong handling of continuous effects that added abilities that added abilities).
* Karn Liberated -  Fixed that targets of first and second ability were not mandatory.
* Oloro, Ageless Ascetic - Fixed a bug that second ability did not trigger properly.
* Polukranos, World Eater - Fixed a bug, that the damage made by the targeted creatures did not set the source correctly. So e.g. deathtouch was not applied to Polukranos.
* Shipbreaker Kraken - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.
* Spinal Embrace - Fixed wrong casting costs.
* Thopter Assembly - Fixed the not working triggered ability.
* Tidebinder Mage - Fixed that the not untap effect lasted forever if the creature with the ability was destroyed or exiled while the ability was on the stack.

### Enhancements
* Added the new expansion "Born of the Gods" to the list of sets.
* Added the cards of BNG 162/165. Three cards are not implemented yet.
* Limited Tournaments - Cube format was added (3 prefefined cubes are added). It's not yet possible to use a deck as cube, if you start the tournament, you can only use the cubes installed on the server.
* Added a swiss like format to tournaments, so players are not eliminated after they loss a match. They play against other opponents with about equivalent amount of points.
* Draft - Card images of the dards to select from are displayed now with variable size. 
* Main player lobby - Has a new column to show a short note that the user can set.
* Chat - Added commands to set the user not and to whisper to other users.
* Chat - Some color changes.
* Deckeditor - Moving cards from one zone to another doesn't change the sorting anymore. The sorting is saved to but there are still some minor issued about restoring the saved sort order (fixed in next update).
