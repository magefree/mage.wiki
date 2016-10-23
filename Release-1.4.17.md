### Release 1.4.17v0 (2016-10-23)

**NEW FEATURES**

* Deck editor - new sort types, selection by card type, first version of a mana analysis, possibility to duplicate selection.
* Added variable key binding for game action buttons. 
* Added 4 new cubes.

**FIXES**

* Fixed a problem with Ooze Token that was wrongly created with P/T 0/0 (related to Inexorable Blob, Mitotic Slime and Corrupted Zendikon).
* Fixed a problem with emerge, that the spell could not be cast with emerge, if the player had less mana available as the full emerge mana costs.
* Fixed some bugs where return to battlefield effects on end of turn could bring back cards, that should return first on next turn (e.g. Flickerwisp targets Flickerwisp).
* Fixed a problem with not from hand castable cards that were cast before from an opponent e.g. from exile.
* Fixed that a spell that becomes a permanent didn't had the colors of the spell (e.g. Ersatz Gnomes).
* Fixed a bug with tokens using the optional EntersBattlefieldEffect (e.g. Clone with Mimic Vat).

**CARD FIXES**

* Aquitect's Will - Fixed a bug that the target land lost other abilities.
* Daretti, Ingenious Iconoclast - Fixed that the -1 ability targeted an artifact creature instead of artifact or creature.
* Doubling Season - Fixed that tokens were not doubled because they were put onto the battlefield on Doubling Seasons controller's side but wrongly only if Doubling Seasons controller did controll the effect that put the tokens onto the battlefield.
* Glint-Next Crane - Fixed that it was not optional to reveal an artifact.
* Gonti, Lord of Luxury - Fixed the not working "look at the face down card" ability.
* Phyrexian Metamorph - Fixed that the enteres battlefield effect was not optional.
* Midnight Oil - Fixed that also one remaning counter was removed it from it's own effect.
* Order of Succession - Fixed that the choosing of creatures was wrongly targeted.
* Padeem, Consul of Inovation - Fixed Legendary supertype.
* Vesuvan Doppelganger - Fixed a bug that the enter the battlefield effect did not work.

[Star Wars custom set]
* Fixed some wrong rarities.
* Fixed some Sorceries that were implemnted as Instants.
* Sabacc Game - Fixed a null pointer exception while the Sabacc Game effect resolved.
* Repair - Fixed reminder text in popup.
* Dark Decision: Fixed that one can’t cast the exiled card.
* Force Adapt: Fixed that can’t be cast.
* Cloaking Device: Fixed that the life loss did not happen as it is supposed to.
* Capture: Fixed wrong cost in-game.
* Gungan Captain: Cost in-game is (3)(U) instead of the actual (2)(U).
* Trade Federation Battleship: Is treated in-game as a 2/2 instead of 0/6.
* Force Scream: Fixed that it was implemented as Instant despite being a Sorcery.
* Force Lightning: Fixed that it was implemented as Instant despite being a Sorcery.
* Battle Tactics: Fixed that it was implemented as Instant despite being a Sorcery.
* Sith Marauder: Fixed the hate ability not always working.

**Added cards (???)** 
* To be added.