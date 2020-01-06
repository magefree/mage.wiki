# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## NEW FEATURES
### Cubes
### Tokens
### Cards
### User interface (UI)
### Images
### Deck editor
### Gameplay

## FIXES ----------------------------
### User interface (UI)
### Images
### Deck editor
### Viewer
### AI
### Other
### SET FIXES

### GENERAL FIXES
* Fixed a problem with check playable methods causing e.g. endless loop if Shared Fate was on the battlefield.
* Fixed a problem of triggered effects that detect if a creature was exiled but the creature ended in a another zone (e.g. commander) (fixes #5905).
* Reworked GainControlAllEffect that fixed a problem of Varchild, Betrayer of Kjeldor gaining control of creatures entering the battlefield after the Varchild left the battlefield.

### CARD FIXES
* Expropriate - Fixed a problem that the prompt text of the select permanent selection to get the control of the permanent was not shown.
* Faerie Artisans - Fixed a problem that the triggering permanent was not copied if it already left the battlefield (fixes #5904).
* Nissa, Vastwood Seer - Fixed a bug of the Nissa, Sage Animist that the animated lands lost the creature type as soon as Nissa was cast again from command zone or from hand (fixes #5677).
* Opportunistic Dragon - Fixed that the can't attack or block effect was not discarded if the Opportunistic Dragon left the battlefield.
* Tragic Arrogance - Fixed a problem that under some circumstances permanents of the wrong player were sacrificed.
* War's Toll - Fixed the implementation of the restriction effect.

### ADDED CARDS