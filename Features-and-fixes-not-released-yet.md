# Features and fixes not released yet

## NEW FEATURES

### User interface (UI)

### Images
 * Fixed card numbers in 16 old sets (added support to download correct images from scryfall)
 * Affected sets: Limited Edition Alpha (LEA), Unlimited Edition (2ED), Arabian Nights (ARN), Antiquities (ATQ), Revised Edition (3ED), Legends (LEG), The Dark (DRK), Fallen Empires (FEM), Ice Age (ICE), Homelands (HML), Mirage (MIR), Visions (VIS), Weatherlight (WTH), Fifth Edition (5ED), Tempest (TMP), Stronghold (STH)

### Deck editor

### Gameplay
 * Added new deck types for constructed mode: Old School 93/94 (4 new variations) and Modern without banned cards
 * Planechase should be now available for Tournaments (as well as matches)

### Cards
 * Added tokens from Commander 2017 (C17) and Dominaria (DOM);

### Other

## FIXES ----------------------------

### User interface (UI)
* Fixed the pre-tournament game lobby window not restoring column widths and order
* Fixed the pre-tournament game lobby window not restoring the chat divider bar location
* Under The Hood: Refactored how window dividers, filters, and column widths are saved and restored in general  

### Images

* Fixed viewer's error with tokens not displaying (Mirage and other)
* Fixed some tokens.

### Deck editor

* Fixed deck import that can't recognize some cards with umlauts in name
* Fixed a bug that the card list could not be sorted by color text

### Viewer

### AI

* Some improvments to the AI's mana handling (conditional or multiple mana producing sources).

### Other

* Fixed a problem with the Wish cards of Judgement set where spell copies are incorrectly exiled with the original spell.
* Fixed NPE in Riptide Replicator and Volrath's Laboratory tokens
* Fixed token ability (id handling) and token cardType (reset was not correctly done) handling (this fixed problems with copying Planeswalker with Helm of the Host).
* Fixed that cast conditions of legendary sorceries were checked correctly if you cast a card owned by another player e.g. from exile (fixes #4921).

### SET FIXES

### ABILITY FIXES
* Fixed 8 cards with "attached permanent becomes creature" effect that it adds colors instead replace it:
  * Affected cards: Awaken the Ancient, Corrupted Zendikon, Crusher Zendikon, Deep Freeze, Guardian Zendikon, Living Terrain, Vastwood Zendikon, Wind Zendikon;

### CARD FIXES

* Abundance - fixed reaveal handling and log messages (fixes #4892).
* City in a Bottle - fixed that ability doesn't apply for some cards with umlauts in name.
* Corrosive Ooze - Fixed handling of destroying of equipments.
* Dauntless Bodyguard - fixed not giving indestructible.
* Grab The Reins - Fixed Sacrifice bug (fixes #4912).
* Herald's Horn - Correctly reduces chosen type of controlled spells again after wrong change in last release as mentioned multiple times in #4895.
* Hunting Wilds - fixed that it doesn't remove colors from forest on kicked.
* Karplusan Hound - fixed that it did damage everything.
* Lich's Mastery - fixed possible auto-win effects.
* Siren Reaver - Fixed that it doesn't always cost reduce (fixes #4914).
* Starlit Sanctum - Fixed not working activated lose life ability.
* Summon the Pack - fixed that it gives black color to cards.
* Teferi, Hero of Dominaria - fixed its untap trigger.
* Wall of Deceit - fixed not working "Turn face down" ability.
* Woodwraith Corrupter - fixed that it doesn't change target colors.

## ADDED CARDS


