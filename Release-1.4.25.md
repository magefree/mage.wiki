### Release 1.4.25v0 (2017-07-29)

**NEW FEATURES**

* Improved editor search function, fixed some problems with search for split card rules.

**FIXES**

* Fixed a bug that created a endless loop if mana producer were involved, that create mana of any type lands of players could produce (fixes ##3374).
* Fixed a bug that prevented players from paying costs during spell resolution (e.g. Mana Leak) - (fixes #3715).
* Fixed a problem that the table health check removed tables that were just created by adding 30 seconds check stop after table start to prevent checking while server still is initializing the table start.
* Afflict - Fixed that life loss of triggered afflict ability was not applied if creature with afflict was removed from battlefield before life loss effect resolved (fixes #3694).
* Some Aftermath rule text fixes.

**CARD FIXES**

* Breath of Fury - Fixed that the enchnatment was no longer properly moved (fixes #3722).
* Bronze Bombshell - Fixed that its triggered ability did not work if put into play with Endless Whispers.
* Grave Betrayal - Reworked card movement and color and subtype applying.
* Jandor's Ring - FIxed possible null pointer exception (discard has to be a cost still lacking).
* Kalitas, Bloodchief of Ghet - Fixed that the vampire token was also created if the destroyed creature was not moved to the graveyard.
* Kormus Bell - Fixed a bug with order land type changing effects are applied (fixes #3470).
* Mind's Desire - Fixed a problem with playing lands.
* Mystifying Maze - Fixed that it returns creature into play untapped (fixes #3746).
* Wild Evocation - Fixed handling to prevent errors in some cases.

**ADDED CARDS (39) **

* Bifurcate in Mercadian Masques
* Brand of Ill Omen in Ice Age
* Curse of the Cabal in Time Spiral
* Dark Privilege in Visions
* Daru Spiritualist in Scourge
* Destructive Urge in Urza's Saga
* Dimensional Breach in Scourge
* Festering Wound in Urza's Destiny
* Flooded Woodlands in Ice Age
* Giant Trap Door Spider in Masters Edition II
* Hivis of the Scale in MIrage
* Hunting Kavu in Invasion
* Iceberg in Masters Edition II
* Jeweled Amulet in Masters Edition II
* Katabatic Winds in Visions
* Kindle the Carnage in Dissension
* Kirtar's Desire in Odyssey
* Mudslide in Masters Edition II
* Nix in Future Sight
* Noble Benefactor in Weatherlight
* Oath of Scholars in Exodus
* Pack Hunt in Nemesis
* Paradise Plume in Time Spiral
* Pentarch Paladin in Time Spiral
* Piper's Melody in Odyssey
* Planar Guide in Legions
* Planeswalker's Mischief in Planeshift
* Reclamation in Ice Age
* Reparations in Mirage
* Rimescale Dragon in Coldsnap
* Rites of Refusal in Odyssey
* Ritual of Subdual in Ice Age
* Seedtime in Judgment
* Song of Serenity in Exodus
* Volcano Hellion in Planar Chaos
* War Elemental in Mirrodin
* War's Toll in Dissension
* Words of Waste in Onslaught
* Words of Wilding in Onslaught
