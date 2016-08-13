### Release 1.4.13v3 (2016-07-24)

**NEW FEATURES**

* Size of the enlarged card view is now sizeable in the preferences GUI settings.

**FIXES**

* Fixed CMC for spells (Escalate is not calculated correctly when more than 1 mode is chosen)
* Fixed zone handling of meld cards that have left the battlefield (fixes that continuous effects of meld cards didn't stop to be applied after the meld card left the battlefield).
* Fixed some problems if a creature has multiple madness abilities.
* Icefall Regent, Monastery Siege, Elderwood Scion, Accursed Witch, Infectious Curse - Fixed target check not working for multi modal spells and flashback spells.
* Meld - Fixed a bug that produced an exception if while the meld ability was on the stack, one of the permanents to meld left the battlefield meanwhile.
* Fixed a bug that if a copy token creature of a transformed creature was created (e.g. Mirror Mockery), the front side instead of the transformed side was copied.

**CARD FIXES**

* Blinkmoth Urn - Fixed that the created mana was not removed at the steps end.
* Blood Feud, Bioshift - Fixed the way the second target is chosen to prevent impossible game states.
* Brood Sliver - Fixed so controller of sliver dealing damage chooses whether to create the token or not.
* Deadly Tempest, Starlit Sanctum - Fixed so causes loss of life, not damage.
* Emrakul, The Promised End - Fixed taking over opponent's turn ability and granting extra turn. Only works in player vs player, not player vs AI at the moment.
* Eye of the Storm - Fixed that the exiled spells could only always be cast by the controller of the Eye of the Storm.
* Genesis - Fixed ability cost.
* Ghost-Lit Nourisher - Fixed activated ability to allow targetting other creatures.
* Goblin Gaveleer - Added missing Trample ability.
* Grafted Wargear - Fixed that the sacrifice effect did not work.
* Hearthcage Giant - Fixed so 2 tokens enter the battlefield instead of 1.
* Identity Thief - Fixed the copying of cards to only copy the information it should.
* Imprisoned In the Moon - Fixed so does not remove subtypes from lands.
* Ink-Eyes, Servant of Oni - Fixed a bug of how the card was moved to the battlefield by the triggered effect.
* Identity Thief - FIxed that copying creature with +1/+1 counter gets P/T boost from it, but not the counter(s).
* Kalitas, Traitor of Ghet - Fixed interactions with wrath effects.
* Kusari-Gama - Fixed trigger occurs but no damage is dealt.
* Leech Bonder - Fixed that the moved -1/-1 counters did not unboost P/T.
* Liliana, Defiant Necromancer - Fixed -X ability.
* Mind Shatter - Fixed so when cast with X=0 does not discard any cards from an opponent having exactly one card in hand.
* Mortis Dogs - Fixed on death triggered ability.
* Naya Soulbeast - Fixed so enters battlefield with counters as it should.
* Nephalia Academy - Fixed so only discard spells/abilities by opponents triggers it.
* Pariah's Shield - Fixed so must be equipped to creature to have damage replacement effect occur
* Permeating Mass - Fixed that the copy effect only worked if Permeating Mass did not die from combat damage.
* Polymorphous Rush - Fixed wrong target description.
* Postmortem Lunge - Fixed that the exile effect were not applied correctly.
* Pulmonic Sliver - Fixed so trigger properly occurs on allowing returning slivers to top of library
* Sigarda, Host of Herons - Fixed cannot be sacrificed.
* Silent Skimmer - Fixed that the lose life effect did not work if a planeswalker was attacked.
* Spell Queller - Fixed fatal exceptions from occurring if exiled spell is processed and Queller later leaves battlefield.
* Spreading Flames - Fixed the damage applying issue.
* Stitcher's Graft - Fixed that the sacrifice effect did not work.
* Thirsting Axe - Fixed the sacrifice clause.
* Tree of Perdition - Fixed that changed toughness value did not change back after it left battlefield.
* Trigon of Mending - Fixed so can target any player.
* Unbreathing Horde - Fixed that the creature came onto battlefield with one counter less than intended.
* Urza's Incubator - Fixed the not working cost reduction.

**Added cards (?)**

