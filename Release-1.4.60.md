# Release 1.4.60V3 (2026-07-11)

## Hot-fixes to many cards, abilities and choose dialogs

New release contains dozens of card and ability fixes, including copies, casts and dfc. It also improved GUI selection and auto-selection in some use cases, better game logs and many more.

## Other
* GUI, game: added detail logs about SBA actions (player lost reason, aura/battle/world move to graveyard reason, etc);
* GUI, game: fixed not working partly selected cards list in some dialogs (example: Eerie Ultimatum, #14413);
* GUI, game: fixed that auto-choose doesn't work in some dialogs with one possible selection (1 of 1, 2 of 2, example: Orvar, the All-Form, #14804);
* GUI, deck editor: updated bans and restrictions on June 29 2026;
* GUI, deck editor: improved app stability on file selection in some Windows (#15495);
* GUI, cards viewer: fixed error on empty sets list (#15575);
* images: added reprints from M3C;
* images: improved scryfall download support by latest api (#15552);
* server, API: fixed and simplified user settings change like avatar;
* test mode: improved quick test games, now it allow spectators (use wait for me and connect by another name);

## Ability fixes
* Companion ability - fixed that it was marked as playable in some use cases;
* Cast from copied cards - fixed that it can't be selected (example: Mizzix's Mastery, Baron Helmut Zemo, #15240, #14005, #14366);
* Cloak-disguised abilities - fixed miss ward text (#15190, #15470);
* Cloak-disguised abilities - fixed card type leak to opponent by face up cost (#13431);
* Copy abilities: fixed that flickering copied tokens can affect original permanents (example: rooms or saga, #14409, #14548);
* Modal double faced commanders - fixed that it was able to shuffle it without replacement effect (example: Glimpse of Tomorrow, #14991, #14992);
* Modal double faced cards: fixed wrong mana value for copied permanents (#15415, #15471);
* Non-modal double faced cards: fixed wrong mana value for back sides, for copied permanents (#15471);

## Card fixes
* Ant-Man, Elusive Avenger - fixed game error on usage (#15457);
* Aurelia, the Warleader - fixed wrong card name (#15581);
* Binding Geist // Spectral Binding - fixed not working aura face (#15472);
* Black Panther, Vanguard - fixed that it affect opponent's permanents;
* Blaster Hulk - fixed game error on usage;
* Deathbringer Regent - fixed that it count only controlled creatures;
* Shadowfax, Lord of Horse - fixed miss Haste ability (#15567);
* Stalwart Successor - fixed game error on non-creature tokens;
* Sword of the Meek - fixed that their combo was preventable by Elesh Norn, Mother of Machines and other (#15220, #15231);
* Syr Vondam, Sunstar Exemplar - fixed that it can't trigger on self exile or blink (#15583);
* Thalakos Deceiver - fixed wrong effect's duration, must be until end game (#15324);
* Thanos, the Mad Titan - fixed miss choosing by players;
* The Wondrous Wasp - fixed wrong lose abilities effect duration;
* Vibranium token - fixed miss vibranium subtype;
* With Great Power... - fixed not workable effect on die;


# Release 1.4.60V2 (2026-06-28)

## Hot-fixes and 39 new cards from Marvel's sets

New release contains improved game error dialog and hot-fixes for some newly added cards. Also it includes 39 new cards from MSH and MSC.

## Other
* GUI, game: improved error dialog for github reports (added time, game/stack state and latest game logs);
* GUI, deck editor: fixed that CLU and TMC were legal in modern format (#15409);
* GUI, cards viewer: improved performance on big set opening like SLD;
* images: added MSC tokens to download;
* images: added new SLD reprints;

## Ability fixes
* Create a token that's a copy - fixed game error on some use cases with double faced cards (example: Grist, the Plague Swarm, #13343);
* Zone change triggers - fixed game error on some mutated permanents and cards (#15438);

## Card fixes
* Mysterios Mirage - fixed game error on usage;
* Ragged Recluse - fixed game error on usage;
* That's Rough Buddy - fixed game error on usage

## New cards
* Total new cards: 39;
* Marvel Super Heroes:
  * Absorbing Man
  * Alien Invasion
  * Call Damage Control
  * Captain America, Living Legend
  * Crowd of True Believers
  * Echo, Perceptive Prodigy
  * Fin Fang Foom
  * HULK SMASH!
  * Hawkeye's Bow
  * I Am Iron Man
  * Jennifer Walters
  * Jessica Jones, Private Eye
  * Rapid Rescue
  * Reptil, Dinomorpher
  * Repulsor Blast
  * Restorative Technique
  * Rewrite History
  * Speed, Young Avenger
  * Stature, Size Shifter
  * Stolen Stark Tech
  * Super-Soldier Serum
  * Swordsman, Sharp Scoundrel
  * Team Tactics
  * Thanos, the Mad Titan
  * The Kingpin of Crime
  * The Ruinous Wrecking Crew
  * The Serpent Society
  * Thor, God of Thunder
  * Tony Stark
  * Trickster's Stratagem
  * U.S.Agent, John Walker
  * Vision Quest
  * Wakandan Royal Guard
  * Whiplash, Vengeful Engineer
  * Winter Soldier, Icy Assassin
* Marvel Super Heroes Commander - added 4 new cards:
  * Accelerated Evolution
  * Ancestral Communion
  * Astonishing Spider-Man
  * The Fantasticar


# Release 1.4.60V1 (2026-06-20)

## Marvel's sets, mutate and ~430 new cards

New release contains ~430 new cards from old and new sets, 30+ cards with mutate mechanic from Ikoria and other. It also has some fixes for cards, abilities, gui's card selection and deck editor.

## Other
* game: fixed game freeze on auto-choose and 1 available card to select (example: Inquisition of Kozilek, #14018, #14420, #14630);
* deck editor: improved check and error messages on importing of bad deck file or cards;
* deck editor: fixed layout errors on loading some decks (#11157);
* deck editor: fixed deck corruption (cards duplication) on oldest cards replacement use with O button, improved replace stats (#8104);

## Ability fixes
* Alternate casting - fixed that it was able to activate some alternate cost (example: Cyclonic Rift with Bolas's Citadel, #14934);
* Fateseal ability - fixed that it can't to put any cards to the bottom (example: Mesmeric Sliver, #14167);
* Squad costs - fixed that it require payments in some use cases (example: Space Marine Devastator with Etali, Primal Storm, #14940, #14966);
* Type adding effects - fixed that it doesn't apply to some MDFC and other multi faces creatures (example: Biotransference, Conspiracy, Leyline of Transformation, and Maskwood Nexus, #14817, #14925);
* X-cost spell with alternative cost - fixed that some effects can't see X value (example: Geometer's Arthropod, #14989);


## Card fixes
* Ennis, Debate Moderator - fixed game error on usage;
* Fix Flow State - fixed wrong effect's conditional (#14959);
* Hall of the Bandit Lord - fixed game error on usage (#12162);
* Maralen, Fae Ascendant - added outdated window cleanup, added card hints;
* Mishra, Excavation Prodigy - fixed wrong multi-triggers on discard effects;
* Old-Growth Educator - fixed that infusion ability only adds one +1/+1 counter (#14984);
* Raph & Mikey, Troublemakers - fixed game error on usage (#15191);
* Raphael, Most Attitude - fixed game error on usage;
* Seifer Almasy - fixed game error on usage (#14943);
* Seifer, Balamb Rival - fixed game error on usage (#14942);
* Spider-Man Noir - fixed game error on usage (#14935);
* Taster of Wares - fixed not working card targeting (#14932);
* The Ooze - fixed not working trigger (#15166);
* Urza, Powerstone Prodigy - fixed wrong multi-triggers on discard effects;

## New cards
* Total new cards: 424;
* Alchemy: Secrets of Strixhaven:
  * Corpseweaver Prodigy
  * Glorifying Verse
  * Grave Studies
  * Interdisciplinary Studies
* Commander Legends: Battle for Baldur's Gate:
  * Grell Philosopher
* Fallout:
  * Cass, Hand of Vengeance
  * Strong Back
* Ice Age:
  * Mercenaries
* Ikoria: Lair of Behemoths - added 31 new cards with mutate:
* Marvel Super Heroes - added 158 new cards;
* Marvel Super Heroes Commander - added 214 new cards;
* Mirage - added 1 new cards:
  * Cycle of Life
* Teenage Mutant Ninja Turtles:
  * Brilliance Unleashed
  * Novel Nunchaku
  * Turtles Forever
* Tempest:
  * No Quarter
* The Hobbit:
  * An Unexpected Party
  * Bilbo, Luckwearer
  * Bilbo, Thief in the Night
  * My Precious
  * Smaug the Magnificent
  * The Arkenstone
  * Tom, Bert, and William