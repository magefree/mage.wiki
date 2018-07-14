# Features and fixes not released yet

Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## NEW FEATURES

 * Full M19 implementation
 * Added MTGO Vintage Cube June 2018 to config.xml

### User interface (UI)

### Images

### Deck editor
  * New Mana Distribution graphic display in the 'M' Button (the 'Mana Analyser') in Deck Editor

### Gameplay
  * Fixed the constant dialog boxes of 'Choose replacement effect to resolve first' which occurred when two of your replacement effects were identical (such as controlling two Mana Reflections)
  * Allow activating equip ability
  * Checking for mutliple identical replacement effects and only ask players then if there are different ones

### Cards

### Other

## FIXES ----------------------------

### User interface (UI)
 * Add info about image download sources and modes

### Images
 * Fixed svg symbols download from scryfall (#5135);
 * Fixed card numbers (wrong images download from scryfall) in 2 old sets:
   * POR - Portal;
   * P02 - Portal Second Age.
 * Images: added localized card images download from scryfall source;

### Deck editor

### Viewer

### AI

### Other


### SET FIXES
 * Fix M19 - Basic lands now generated with the proper odds.
 * Fix M19 taplands appearance ratio
 * Fix 1 on 1 Brawl life total


### ABILITY FIXES


### CARD FIXES

 * Fix power/toughness for Dark-Dweller Oracle
 * Fix Ajani Adversary of Tyrants +1
 * Fix Ajani, Adversary of Tyrants emblem not triggereding (fixes #5115)
 * Fix Alpine Moon causing a rollback
 * Fix Archon of Valor's Reach not working for Planeswalkers
 * Fix Area of Influence
 * Fix Brine Shaman
 * Fix Capitalization
 * Fix Chaos Wand
 * Fix Council's Judgment choice ambiguity
 * Fix Departed Deckand p/t
 * Fix Fell Specter not having power or toughness (fixes #5052)
 * Fix Heat Stroke
 * Fix Jace, the Living Guildpact not having a third ability
 * Fix Mindlade Render not triggering
 * Fix Nightmare's Thirst giving +X/+X instead of -X/-X (fixes #5050)
 * Fix Novice Knight not working correctly
 * Fix One with the Machine counting all permanents and not just artifacts
 * Fix Order of Succession
 * Fix Preeminent Captain putting creatures into play untapped
 * Fix Riftsweeper issue
 * Fix Rite of Belzenlok token not damaging its controller
 * Fix Rowan Kenrith emblem not triggering (fixes #5109)
 * Fix Runic Armasaur triggering off of your abilities
 * Fix Rush of Knowledge counting all permanents (fixes #5069)
 * Fix Sages of the Anima moving cards to battlefield rather than hand (fixes #5080)
 * Fix Sarkhan Fireblood's loyalty costs
 * Fix Sarkhan's Unsealing second ability
 * Fix Skyrider Patrol confirmation text
 * Fix Talons of Wildwood giving +2/+2 instead of +1/+1
 * Fix Tezzeret, Artifice Master emblem not triggering
 * Fix The Eldest Reborn
 * Fix Vaevictis Asmadi, the Dire's triggered ability triggering incorrectly and not properly forcing sacrifice
 * Fix Vivien Reid's second ability cost
 * Fix Vivien of the Arkbow's second ability
 * Fix Young Pyromancer text
 * Fix card numbers in P02 - Portal Second Age (#4628)
 * Fix card numbers in POR - Portal (#4628)
 * Fix dual lands generation in the Core Set 2019 boosters
 * Fix equip and fortify abilities
 * Fix reflexive triggers triggering more than once
 * Fix some his or her to their
 * Fix svg symbols download from scryfall (#5135);
 * Fix that MaxCardNumberInBooster filter is applied incorrectly and only part of the commons is used for booster generation in the Core Set 2019, Dragon's Maze and Fate Reforged sets
 * Fix wrong P/T values of Aegis of the Heavens.
 * Fix Herald of Faith (life gain from 1 to 2)
 * Fix Revitalize life gaining, 3 instead of 4.
 * Fix Sinbirds Invocation - use standard method card card moving.
 * Performance fix - ManaOptions #5023
 * Performance fix - Some rework/fixes/optimizations of calculation of available mana.
 * Fix The Ur-Dragon - Reworked triggered ability.
 * Fix to ungendered wording
 * Fix Dragon Egg's subtypes
 * Fix Legacy banlist (https://magic.wizards.com/en/articles/archive/news/july-2-2018-banned-restricted-update-2018-07-02)
 * Fix Steamflogger Boss's text, Fix its filter
 * Fix how Standard and Brawl share legality
 * Fix isActivePlayer where possible, some minor text fixes

## ADDED CARDS



[Add on Release]
