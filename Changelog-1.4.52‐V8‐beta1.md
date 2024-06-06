New release contains ~300 newly added cards and ~400 reprints from MH3, M3C, PIP, WHO, MKM and other sets. It also includes new mechanics like colorless hybrid mana, radiation, cloak and other.

Stacked creatures and tokens
* Now all creatures and tokens stacked by x5 cards like lands;
* Only same permanents will be stacked (with same name, PT, abilities and other);
* ![shot_240606_210530](https://github.com/magefree/mage/assets/8344157/de0d5045-bf78-41e7-96c5-ecc78d74e9f3)

Improved images download
* added filter to download basic lands only;
* added new source for memory optimized images (scryfall's small images);
  * small images require x10 less disk space, network and memory usage;
  * it's look good in small screens and MTGO render mode (main menu - images);
  * if you use image render mode or 4K monitors then use big images source as before;
  * use "force" checkbox to re-download new images for existing set;
  * ![shot_240606_213751](https://github.com/magefree/mage/assets/8344157/816847b8-b020-435e-870f-be8f9f0ad548)
* added tokens download for many new sets;
* fixed images download for some special cards (#11926);

Server stability:
* improved game stability on player's concede (#11460);
* fixed that rollback requests do nothing in some use cases (related to #11285);
* added max tourneys limit on server (max games / 5);

Other fixes:
* GUI: improved rendering of some double-faced cards like Jace, Vryn's Prodigy (#12134);
* GUI: improved auto-answers support (right click menu) for some choose dialogs like Rhystic Study (#12088);
* game: updated banned cards (#12136);
* GUI: fixed wrong rendering of designation icons over avatar (#12169);
* game: improved Mystery Booster generation (#12138);
* GUI: fixed miss token image in some use cases (if it was created from a card and a set contains multiple images);

* GUI: fixed that size settings changes do not work in-game sometimes (broken fonts in feedback panel);
* GUI: fixed wrong font sizes in table's and feedback panel popup hints;
* GUI: fixed that attack/block arrows was visible after disconnect (#12258);
* GUI: fixed wrong render of attack and other arrows over dialogs (#12261);
* GUI: fixed wrong background rendering of card's popup window (#12261);

Ability fixes:
* Modal double-faced cards - fixed game error on usage with some replacement effects (example: Diluvian Primordial, #12176, #12184);
* Modal double-faced cards - improved support with copy effects (fixed that copied token has abilities from both sides, #10146, #8476);
* Phantom cards - improved counter remove on multiple damage (example: Phantom Wurm, #12179);
* Triggers for damage, life, milled and other - fixed too much triggers raise in some use cases with multiple source events at the same time;
* Gain abilities - improved combo support with Evoke, Dash and Prowl (example: Hunting Velociraptor, fixed #11714, #12237)

Card fixes:
* Xanathar, Guild Kingpin - fixed that it does not allow lands to be played from opponent's deck (#12133);
* Kess, Dissident Mage - improved support with adventure cards (#11924);
* Dragon Cultist - fixed wrong damage count (#12149);
* Zirda, the Dawnwaker - fixed wrong companion legality (#11346);
* Leafkin Avenger - fixed that it count opponent creatures, added card hint (#12146);
* Disciple of Caelus Nin - fixed that it doesn't ask other players to keep permanents #12151);
* Case the Joint - fixed that it doesn't look at other players library (#12151);
* Krark's Thumb - fixed that it can generates too many flip triggers (#12152);
* Calamity, Galloping Inferno - fixed that it not creating tokens on attack (#12175);
* Obeka, Splitter of Seconds - fixed wrong extra phase;
* Urborg Scavengers - fixed that it not getting keywords when exiling cards (#10409, #12180);
* Annie Joins Up - fixed missing creature check in second trigger (#12199);
* Legate Lanius, Caesar's Ace - fixed wrong counting creatures (#12183);
* The Master, Trasncendent - improved combo with other effects;
* Blood Baron of Vizkopa - fixed that it only checks one opponent (#12204);
* Transmutation Font - fixed game error on usage;
* Danse Macabre - fixed wrong usage (#12247);
* Fight or Flight, Do or Die - fixed that it separates all creatures instead of just the active player's (#12245);
* Hollow Marauder - fixed that it making it's owner discard cards instead of the target opponents (#12254);

New cards and reprints
* [MH3] Modern Horizons 3: added 242 new cards;
* [M3C] Modern Horizons 3 Commander: added 27 new cards; 
* [PIP] Fallout: added 34 new cards;
* [YDMU] Alchemy: Dominaria
  * Slimefoot, Thallid Transplant
  * Vinesoul Spider
* [MAT] March of the Machine: The Aftermath
  * Deification
* [ACR] Assassin's Creed
  * Cleopatra, Exiled Pharaoh
* [OTC] Outlaws of Thunder Junction Commander
  * Felix Five-Boots
* [WHO] Doctor Who
  * Flesh Duplicate
  * Trenzalore Clocktower
  * Weeping Angel
* [MKM] Murders at Karlov Manor
  * Coveted Falcon
  * Cryptic Coat
* [REX] Jurassic World Collection
  * Grim Giganotosaurus
  * Ian Malcolm, Chaotician
  * Indominus Rex, Alpha
  * Indoraptor, the Perfect Hybrid
* [BOT] Transformers
 * Slicer, High-Speed Antagonist
 * Slicer, Hired Muscle
* And hundreds of reprints in different sets