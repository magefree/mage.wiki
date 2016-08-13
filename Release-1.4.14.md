### Release 1.4.14v0 (2016-08-13)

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

**Added cards (151)** 
Some added cards with different images are not shown in the list:
 * 5ED: [Shrink](http://magiccards.info/query?q=Shrink)
 * 8ED: [Murderous Betrayal](http://magiccards.info/query?q=Murderous Betrayal)
 * ARN: [Guardian Beast](http://magiccards.info/query?q=Guardian Beast)
 * CMD: [Syphon Flesh](http://magiccards.info/query?q=Syphon Flesh)
 * CN2: [Kaya, Ghost Assassin](http://magiccards.info/query?q=Kaya, Ghost Assassin)
 * DDR: [Abundance](http://magiccards.info/query?q=Abundance); [Altar's Reap](http://magiccards.info/query?q=Altar's Reap); [Ambition's Cost](http://magiccards.info/query?q=Ambition's Cost); [Bala Ged Scorpion](http://magiccards.info/query?q=Bala Ged Scorpion); [Blistergrub](http://magiccards.info/query?q=Blistergrub); [Briarhorn](http://magiccards.info/query?q=Briarhorn); [Cadaver Imp](http://magiccards.info/query?q=Cadaver Imp); [Carrier Thrall](http://magiccards.info/query?q=Carrier Thrall); [Citanul Woodreaders](http://magiccards.info/query?q=Citanul Woodreaders); [Civic Wayfinder](http://magiccards.info/query?q=Civic Wayfinder); [Cloudthresher](http://magiccards.info/query?q=Cloudthresher); [Crop Rotation](http://magiccards.info/query?q=Crop Rotation); [Demon's Grasp](http://magiccards.info/query?q=Demon's Grasp); [Desecration Demon](http://magiccards.info/query?q=Desecration Demon); [Despoiler of Souls](http://magiccards.info/query?q=Despoiler of Souls); [Disfigure](http://magiccards.info/query?q=Disfigure); [Doom Blade](http://magiccards.info/query?q=Doom Blade); [Elvish Visionary](http://magiccards.info/query?q=Elvish Visionary); [Fertile Thicket](http://magiccards.info/query?q=Fertile Thicket); [Fertilid](http://magiccards.info/query?q=Fertilid); [Fetid Imp](http://magiccards.info/query?q=Fetid Imp); [Foul Imp](http://magiccards.info/query?q=Foul Imp); [Gaea's Blessing](http://magiccards.info/query?q=Gaea's Blessing); [Giant Scorpion](http://magiccards.info/query?q=Giant Scorpion); [Gilt-Leaf Seer](http://magiccards.info/query?q=Gilt-Leaf Seer); [Grim Discovery](http://magiccards.info/query?q=Grim Discovery); [Hideous End](http://magiccards.info/query?q=Hideous End); [Indulgent Tormentor](http://magiccards.info/query?q=Indulgent Tormentor); [Innocent Blood](http://magiccards.info/query?q=Innocent Blood); [Jaddi Lifestrider](http://magiccards.info/query?q=Jaddi Lifestrider); [Khalni Garden](http://magiccards.info/query?q=Khalni Garden); [Leechridden Swamp](http://magiccards.info/query?q=Leechridden Swamp); [Mire's Toll](http://magiccards.info/query?q=Mire's Toll); [Mosswort Bridge](http://magiccards.info/query?q=Mosswort Bridge); [Natural Connection](http://magiccards.info/query?q=Natural Connection); [Nissa, Voice of Zendikar](http://magiccards.info/query?q=Nissa, Voice of Zendikar); [Nissa's Chosen](http://magiccards.info/query?q=Nissa's Chosen); [Oakgnarl Warrior](http://magiccards.info/query?q=Oakgnarl Warrior); [Ob Nixilis Reignited](http://magiccards.info/query?q=Ob Nixilis Reignited); [Oran-Rief Hydra](http://magiccards.info/query?q=Oran-Rief Hydra); [Oran-Rief Invoker](http://magiccards.info/query?q=Oran-Rief Invoker); [Pestilence Demon](http://magiccards.info/query?q=Pestilence Demon); [Priest of the Blood Rite](http://magiccards.info/query?q=Priest of the Blood Rite); [Quest for the Gravelord](http://magiccards.info/query?q=Quest for the Gravelord); [Renegade Demon](http://magiccards.info/query?q=Renegade Demon); [Saddleback Lagac](http://magiccards.info/query?q=Saddleback Lagac); [Scythe Leopard](http://magiccards.info/query?q=Scythe Leopard); [Seek the Horizon](http://magiccards.info/query?q=Seek the Horizon); [Shadows of the Past](http://magiccards.info/query?q=Shadows of the Past); [Smallpox](http://magiccards.info/query?q=Smallpox); [Squelching Leeches](http://magiccards.info/query?q=Squelching Leeches); [Tendrils of Corruption](http://magiccards.info/query?q=Tendrils of Corruption); [Thicket Elemental](http://magiccards.info/query?q=Thicket Elemental); [Thornweald Archer](http://magiccards.info/query?q=Thornweald Archer); [Treetop Village](http://magiccards.info/query?q=Treetop Village); [Unhallowed Pact](http://magiccards.info/query?q=Unhallowed Pact); [Vines of the Recluse](http://magiccards.info/query?q=Vines of the Recluse); [Walker of the Grove](http://magiccards.info/query?q=Walker of the Grove); [Wood Elves](http://magiccards.info/query?q=Wood Elves); [Woodborn Behemoth](http://magiccards.info/query?q=Woodborn Behemoth)
 * DIS: [Simic Guildmage](http://magiccards.info/query?q=Simic Guildmage)
 * DRK: [Festival](http://magiccards.info/query?q=Festival)
 * FNMP: [Rise from the Tides](http://magiccards.info/query?q=Rise from the Tides)
 * GPT: [Bloodscale Prowler](http://magiccards.info/query?q=Bloodscale Prowler); [Burning-Tree Bloodscale](http://magiccards.info/query?q=Burning-Tree Bloodscale); [Gristleback](http://magiccards.info/query?q=Gristleback); [Martyred Rusalka](http://magiccards.info/query?q=Martyred Rusalka)
 * HML: [Shrink](http://magiccards.info/query?q=Shrink)
 * HOP: [Tribal Unity](http://magiccards.info/query?q=Tribal Unity)
 * ICE: [Celestial Sword](http://magiccards.info/query?q=Celestial Sword)
 * ME2: [Shrink](http://magiccards.info/query?q=Shrink)
 * ME4: [Celestial Sword](http://magiccards.info/query?q=Celestial Sword); [Guardian Beast](http://magiccards.info/query?q=Guardian Beast)
 * MMQ: [Moment of Silence](http://magiccards.info/query?q=Moment of Silence)
 * NEM: [Murderous Betrayal](http://magiccards.info/query?q=Murderous Betrayal); [Netter en-Dal](http://magiccards.info/query?q=Netter en-Dal)
 * ODY: [Gravestorm](http://magiccards.info/query?q=Gravestorm)
 * ONS: [Gravespawn Sovereign](http://magiccards.info/query?q=Gravespawn Sovereign); [Tribal Unity](http://magiccards.info/query?q=Tribal Unity)
 * POR: [False Peace](http://magiccards.info/query?q=False Peace)
 * PTK: [Empty City Ruse](http://magiccards.info/query?q=Empty City Ruse)
 * S99: [False Peace](http://magiccards.info/query?q=False Peace)
 * TMP: [Cold Storage](http://magiccards.info/query?q=Cold Storage); [Elven Warhounds](http://magiccards.info/query?q=Elven Warhounds); [Excavator](http://magiccards.info/query?q=Excavator); [Phyrexian Grimoire](http://magiccards.info/query?q=Phyrexian Grimoire); [Watchdog](http://magiccards.info/query?q=Watchdog)
 * USG: [Umbilicus](http://magiccards.info/query?q=Umbilicus)
 * V16: [Beseech the Queen](http://magiccards.info/query?q=Beseech the Queen); [Cabal Ritual](http://magiccards.info/query?q=Cabal Ritual); [Conflux](http://magiccards.info/query?q=Conflux); [Dark Depths](http://magiccards.info/query?q=Dark Depths); [Glissa, the Traitor](http://magiccards.info/query?q=Glissa, the Traitor); [Helvault](http://magiccards.info/query?q=Helvault); [Memnarch](http://magiccards.info/query?q=Memnarch); [Mind's Desire](http://magiccards.info/query?q=Mind's Desire); [Momir Vig, Simic Visionary](http://magiccards.info/query?q=Momir Vig, Simic Visionary); [Near-Death Experience](http://magiccards.info/query?q=Near-Death Experience); [Obliterate](http://magiccards.info/query?q=Obliterate); [Phyrexian Processor](http://magiccards.info/query?q=Phyrexian Processor); [Tolaria West](http://magiccards.info/query?q=Tolaria West); [Umezawa's Jitte](http://magiccards.info/query?q=Umezawa's Jitte); [Unmask](http://magiccards.info/query?q=Unmask)
 
