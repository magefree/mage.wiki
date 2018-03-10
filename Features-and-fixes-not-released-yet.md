# Features and fixes not released yet

## NEW FEATURES

* Added new set "Master 25";
* Added a game log in JSON format to make external game analytics more easy.
* Added a "spectators allowed' option for match tables.

### User interface (UI)

 * Added SVG icons support on x64 linux systems (startup error fix: cleanup `\xmage\mage-client\lib` folder and run update 
again, see [#4421](https://github.com/magefree/mage/issues/4421));

### Images

* Added zendikar full art land drawings. 

### Deck editor

* Added a singleton search option for deck editor search.

### Gameplay

* Added Banding keyword;

### Cards

## FIXES ----------------------------

### User interface (UI)
 * Fixed wrong feedback panel color for non active turn;

### Images

### Deck editor

### Viewer

### AI

* Fixed a bug of AI not handling pass action correctly so the AI got sometimes passive. 
* Added AI possibility to act after blockers are declared (e.g. boost for blocking or blocked creatures).

### Other

* Fixed a problem with Animate Dead and bringing creatures with triggered abilities into play that had no targets. Maybe this could also fix some other problems related to rollbacks.
* Fixed a bug of SacrificeAllCost (fixing a problem with Soulblast looping forever).
* Fixed a bug that mana in the mana pool could not be used to pay mana costs that could only be payed with "you may spend mana as thought" effects (fixes [#2581](https://github.com/magefree/mage/issues/2581)).
* Fixed a problem to pay costs for e.g. triggering abilities while casting a spell.

### SET FIXES

### ABILITY FIXES

* Reworked flashback ability to fix some handling problems (fixes #4482 #3324 #215 #3435 #3883 #3337 #2183 #2447). 
* Fixed a bug with Menace, which accepted illegal blocks on some occasions

### CARD FIXES

* Assassin's Blade - Fixed that the attack condtion was not handled correctly.
* Defiant Vanguard - Fixed bug of not destroying any creatures from blocking.
* Dinosaur Hunter - Fixed that its ability also triggered for non combat damage.
* Eye for an Eye - Didn't work previously at all.
* Gaze of the Gorgon - Now correctly triggers at end of combat even if the original target is no longer on the battlefield.
* Gilt-Leaf Archdruid - Fixed that control handling was wrong (fixes #4596).
* Hellcarver Demon - Fixed being able to cast previously exiled nonland cards if they weren't cast yet.
* Hushwing Gryff - Fixed that log message was sent out too often (fixes #4548).
* No Mercy, Dread, Hot Soup - Fixed bug with the trigger killing creatures that reenter the battlefield while it's on the stack (fixes #4574).
* Pandemonium - Made the creature entering the battlefield the source of the damage dealt instead of the enchantment.
* Stifle - Fixed rule text and some other minor things also for other cards related to TargetActivatedAbility.
* Torment of Hailfire - Fixed bug where opponents with effects that prevent sacrifice (like Sigarda, Host of Herons) could choose "sacrifice" to skip instances of the spell's effect.
* Treetop Defense - Fixed that the attack condtion was not handled correctly.

## ADDED CARDS

TODO: Added the list of added cards
