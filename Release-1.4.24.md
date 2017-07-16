### Release 1.4.24v3 (2017-07-16)

**FIXES**

* Fixed that the information what mana was payed to pay the mana cost of a spell or ability were not correct if "spend mana as though" abilities were involved in the payment (fixes #3604).
* Fixed a problem that you can see the second card from top of libraray while able to cancel the cast of the top card (fixes #3196).
* Fixed that Persist did not working with Hapatra, Vizier of Poisons and Obelisk Spider (fixes #3679).

**CARD FIXES**

* Flameshadow Conjuring - Fixed that the {R} could not be paid during resolution (fixes #3559).
* Fraying Sanity - Fixed wrong rarity (was set to uncommon and is chnaged to rare now).
* Gate to the Afterlife - Fixed its activated ability wrong effect.
* Sand Strangler - Fixed that the triggered ability was not optional.
* Terastodon - Fixed that destroying Parallel Lives still doubled the tokens (fixes #3651).
Abandoned Sarcophagus now works correctly with New Perspectives.
* Fixed "Play land/Put land on battlefield" issue that affected some cards.
* Mogis, God of Slaughter - Fixed damage that could not be prevented.
* Kalonian Twingrove - Fixed token P/T static ability.
* Chronozoa - Fixed its trigger.
* Doubling Season/Gemstone Mine - Now work correctly together.
* Grinning Ingus - Now has sorcery speed.
* Elvish Harbinger - Fixed subtype bug.
* Abandoned Sarcophagus - Fixed issue when more than one player was using it.
* Solemnity - Fixed various issues related to Undying/Persist.

[b]ADDED CARDS[/b]

    Lorwyn set is now 100%.

    Nettlevine Blight
    Twinning Glass
    Hunt Down
    Captivating Glance
    Memory Crystal
    Breathstealer's Crypt
    Temporal Aperture
    Reverent Mantra


### Release 1.4.24v2 (2017-07-09)

**FIXES**

* Ninth Edition Box - Fixed error in card spelling of Coral Eel (was Corel Eel).
* Planechase Antology - Fixed wrong card name of card #151 Mountain instead of Forest.
* Fixed wrong card number of Flux in the Weatherlight set (fixes #3628).
* Fixed some problems that searching for split cards did not always work (e.g. Surgical Extraction).

**CARD FIXES**

* Instill Energy - Fixed that the enchanted creature could not attack (but should be able) the turn it came into play.
* Port Town - Fixed that it did no longer work with basic Plains (fixes #3633).
* Pride Sovereign - Fixed still wrong boost calculation.
* Raving Dead - Fixed that the damage from the triggered ability was rounded up instead of rounded down.
* Rhonas's Stalwart - Fixed that it is incorrectly able to be blocked after exerting it.
* Sinuous Striker - Fixed its missing discard cost on eternalize ability,
* Steward of Solidarity - Fixed its wrong activated ability cost.
* Stinkdrinker Bandit - Fixed that it applies boost more than once in multiplayer games (fixes #3542).
* The Scarab God - Fixed that the delayed zone change was triggering at upkeep instead of end step.
* Tragic Arrogance - Fixed a problem with permanents selecting (fixes #3617).
* Suq'Ata Firewalker - Fixed that it was incorrectly put into set VIS instead of MIR.
* Unesh, Criosphinx Sovereign - Fixed that it did not trigger if a token of it came into play without the subtype Sphinx.

### Release 1.4.24v2 (2017-07-09)

**FIXES**

* Fixed some problems with Historical Type 2 tornament type (#3417). Shards of Alara had an incorrect release date. Nemisis had the wrong set code in the hardcoded standards.

**CARD FIXES**

* Abandoned Sarcophagus - Fixed infinite loop when a creature with cycling dies during combat with Abandoned Sarcophagus on the battlefield (fixes #3619).
* Grind // Dust - Fixed wrong tooltip text of Dust.
* Feral Prowler - Fixed wrong casting cost.
* Fraying Sanity - Fixed possible null pointer exception.
* Imaginary Threats - Fixed that the creatures of the target player were not forced to attack.
* Mana Vapor - Fixed a possible problem that not only the lands of target player were not untapped.
* Nimble Obstructionist - Fixed that the Cycle ability blocked the game if no valid target to counter is on the stack (fixes +3615)
* Pride Sovereign - Fixed that it also boosted for the Pride Sovereign itself. Fixed tooltip text.
* Solemnity Fix for (tested with Dark Depths, Ichor Rats, Sunset Pyramid, Crystalline Crawler, Infect combat damage)
* Sunset Pyramid - Fixed second activated ability not using correctly the Scry effect.
* Tenacious Hunter - Fixed that -1/-1 counters on creatures of other players did not activate the ability.
* Torment of Scarabs - Some fixes to try to solve a problem in games beyond the first in a match.
* Vizier of the True - Fixed that the triggered ability wrongly also triggered for all players exerting a creature.

### Release 1.4.24v0 (2017-07-08)

**NEW FEATURES**

* Add emblems into the Deck/Token viewer
* Add scryfall.com as a source for card images (closes #3496).
* Added Aetherworks Marvel to the Standard banned list.
* Adding scroll to clipboard import in deck builder
* Ban ignored users from watching
* Macro Based Infinite Engine for Xmage (M-BIEX)
* Adam Styborski's Pauper Cube through Amonkhet.
* Commander Anthology (CMA)
* Eighth Edition box set
* Ninth Edition Box fixed Ninth Edition
* Welcome Deck 2017 (W17)
* Added names of upcoming sets (Ixalan, Explorers of Ixalan, Rivals of Ixalan, Dominaria, Core 2019, DD: Merfolk vs Goblins, FTV: Transform, Masters 25, Unstable)

**FIXES**

* Update Australian 7pt Highlander rules (to 24th April 2017) and with vintage banned list http://www.auseternal.com/7-point-highlander/
* Update Canadian 7pt Highlander rules
* Updated (MIR) to include card Natural Balance
* Updated Masterpiece Series Amonkhet. (MPS-AKH)
* Updated Media Inserts and Judge Promos
* Updated odd apostrophes (could have multiple Lion's Eye Diamonds in a vintage deck).
* Updated tokens for CMA and E01.
* Added check if the deck was modified during sideboarding.
* Fixed a problem that watcher added from cards are not reset between games of a match (fixes #3228).
* Improved game is infinite loop check to ask players only if some kind of iteration is recognized.
* Owner of controlled cards now shown again in the card tooltip.
* Populate does not target anymore (#3501)
* Popup window not being hidden if another frame is shown.
* Some clean up to skip handling (related to #2924).
* Transform - Fixed that a transform effect did only resolve, if the related permanent to transform was the same as the ability was put to stack (fixes #2912).

**CARD FIXES**

* Angelic Arbiter - Fixed that the dont't cast spell if you already attacked ability did not working properly (fixes #3339).
* Bruna, Light of Alabester - Fixed that the auras could not be moved to Bruna if it had shroud. (fixes #3484).
* Cankerous Thirst - Fixed not fully working target handling (fixes #3500).
* Chandra, Pyromancer ultimate did not cast all 3 copies correctly
* Cho Manno's Blessing - Fixed that it did remove itself sometimes (fixes #3382).
* Dark Intimations : You are now able to draw a card at end of turn when in a multiplayer game (#3539)
* Decimator Beetle - Fixed a problem of target handling (probably fixes #3423).
* Desertion - Fixed that the countered spell was wrongly moved to battlefield under owner control instad of Desertion caster control (fixed #3467).
* Doubling Season now copies mana with restrictions, such as Eldrazi Temple (#3443)
* Eternal Thirst - Was handled as may option.   
* Giedon of the Trials emblem - A problem was fixed.
* Gonti's Machinations - Fixed a problem.
* Kamahal grants creatures, not all permanents trample
* Lambholt Pacifist vehicles interaction
* Magewright's Stone can now untap a creature with mana abilities, like Rosheen Wanderer (fixes #3537)
* Nomad Mythmaker.
* Norn's Annex - Fixed a bug with the payment of phyrexian mana (fixes #3178).
* Oblivion Sower - Fixed that it can grab face-down cards if they're lands (fixes #3410).
* Planar Chaos - Fixed that the flip of the second ability was always done from the Planar Chaos controller instead of the spell caster.
* Shattering Spree fix
* Spirit Mirror subtype problem.
* Storm Cauldron - Fixed that it wrongly also returned cards to hand that already left the battlefield (fixes #3487).
* Swans of Bryn Argoll and damage from Chandra, Torch of Defiance's emblem
* Swords to Plowshares - Fixed a problem that static effects of the exiled target were still applied as the gain life effect resolved (fixes #3290).
* Ulvenwald Hydra should be a may ability
* Vesuvan Shapeshifter - Fixed that copying creatures with morph and a turn face up trigger did not work correctly (fixes #2864).
* Vesuvan Shapeshifter turn face up bug.
* Viashivan Dragon subtype
* Ward Sliver

**ADDED CARDS**

* Full Hour of Devastation implementation
* Bull Elephant (VIS)
* Chaosphere (MIR)
* Goblin Shrine (DRK)
* Heat of Battle (STH)
* Invigorating Boon (ONS)
* Kaervek's Spite (VIS)
* Kudzu (LEB)
* O-Kagachi, Vengeful Kami (C17)
* Parallectric Feedback (GPT)
* Planechase Anthology (PCA)
* Ramos, Dragon Engine (C17)
* Suq'Ata Firewalker (MIR)
* Taigam, Ojutai Master (C17)
* Viashivan Dragon (VIS)
* Wasitora, Nekoru Queen (C17)
* Well of Knowledge (WTH)
* Wicked Reward (VIS)

