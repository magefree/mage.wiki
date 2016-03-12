### Release 1.4.9v2 (2016-03-12)

**FIXES**
* Fixed some problems with the tooltip window.
* Fix lands highlighting on the non-main phases.
* Fixed some problems with can't cast effects and morph ability (related to Reflector Mage, Exclusion Ritual and Alhammarret High Arbiter).
* Prevented execution of repeated conceding after the first one.
* Disrupting Shoal - Fixed that the converted mana costs of split cards were not handled correctly.
* Dragonstorm - Fixed wrong rarity.
* Fixed that the storm counter was no shown on the game panel.
* Fixed that the tooltip was not shown the first time it should be visible.
* Fixed possible exception when planswalker were removed from battlefield.
* Fixed a problem with tokens copied by the CopyEffect (e.g. with Essence of the Wild and Back from the Brink in play).
* Flashback - Fixed that exile effect was not removed after applied.
* Fixed a bug were copied abilites (e.g. by Progenitor Mimic) did not use the correct controller after the control of the copying permanent changed (e.g. by Capitivating Vampire).
* Fixed that dies trigger were not always handled correctly if the creature with the triggered ability was sacrificed for paying a cost.
* Fix images download from magiccards.info.
* Some refactoring of the audio manager, add line pool.
* Some more gui size handling (not finished yet) and fixing.

**CARD FIXES**

* Cease-Fire - Fixed possible cast exception.
* Crib Swap - Fixed that the created token was ehite instead of colorless.
* Instill Energy - Fixed that the untap enchanted creature ability did not work.
* Manor Gargoyle - Fixed that the lose of defender ability did not stop it having indestructibility.
* Molten Psyche - Fixed that the damage was wrongly also dealt to the spell controller.
* Nantuko Mentor - Fixed not correctly working activated boost ability.
* Sakura-Tribe Scout - Removed unused land target during declaration.
* Scion of Vitu-Ghazi - Fixed that conditional trigger was not handled correctly.
* Skyclaw Thrash - Added missing ability.
* Undead Alchemist - Fixed that the second ability was handled optional.
* Widespread Panic - Fixed that it also triggered if the library was shuffled by an ability controlled by another player (e.g. Knowledge Exploitation).

**Added cards (72)**

 * 10E: [Nomad Mythmaker](http://magiccards.info/query?q=Nomad Mythmaker)
 * CMD: [Dread Cacodemon](http://magiccards.info/query?q=Dread Cacodemon)
 * DDQ: [Eerie Interlude](http://magiccards.info/query?q=Eerie Interlude)
 * DIS: [Ragamuffyn](http://magiccards.info/query?q=Ragamuffyn)
 * DST: [Metal Fatigue](http://magiccards.info/query?q=Metal Fatigue); [Roaring Slagwurm](http://magiccards.info/query?q=Roaring Slagwurm)
 * EXO: [Pit Spawn](http://magiccards.info/query?q=Pit Spawn)
 * FNMP: [Blighted Fen](http://magiccards.info/query?q=Blighted Fen)
 * INV: [Spreading Plague](http://magiccards.info/query?q=Spreading Plague)
 * JUD: [Nomad Mythmaker](http://magiccards.info/query?q=Nomad Mythmaker)
 * LEG: [Aisling Leprechaun](http://magiccards.info/query?q=Aisling Leprechaun); [Divine Intervention](http://magiccards.info/query?q=Divine Intervention)
 * ME3: [Divine Intervention](http://magiccards.info/query?q=Divine Intervention)
 * MIR: [Fetid Horror](http://magiccards.info/query?q=Fetid Horror)
 * MOR: [Reins of the Vinesteed](http://magiccards.info/query?q=Reins of the Vinesteed)
 * ONS: [Screeching Buzzard](http://magiccards.info/query?q=Screeching Buzzard); [Words of Worship](http://magiccards.info/query?q=Words of Worship)
 * PDS: [Wild Pair](http://magiccards.info/query?q=Wild Pair); [Wild Pair](http://magiccards.info/query?q=Wild Pair)
 * PLC: [Circle of Affliction](http://magiccards.info/query?q=Circle of Affliction); [Wild Pair](http://magiccards.info/query?q=Wild Pair); [Wild Pair](http://magiccards.info/query?q=Wild Pair)
 * PTK: [Wu Spy](http://magiccards.info/query?q=Wu Spy)
 * RAV: [Drake Familiar](http://magiccards.info/query?q=Drake Familiar)
 * SOI: [Aberrant Researcher](http://magiccards.info/query?q=Aberrant Researcher); [Archangel Avacyn](http://magiccards.info/query?q=Archangel Avacyn); [Avacyn, the Purifier](http://magiccards.info/query?q=Avacyn, the Purifier); [Avacynian Missionaries](http://magiccards.info/query?q=Avacynian Missionaries); [Awoken Horror](http://magiccards.info/query?q=Awoken Horror); [Bygone Bishop](http://magiccards.info/query?q=Bygone Bishop); [Clip Wings](http://magiccards.info/query?q=Clip Wings); [Eerie Interlude](http://magiccards.info/query?q=Eerie Interlude); [Elusive Tormentor](http://magiccards.info/query?q=Elusive Tormentor); [Farbog Revenant](http://magiccards.info/query?q=Farbog Revenant); [Forsaken Sanctuary](http://magiccards.info/query?q=Forsaken Sanctuary); [Foul Orchard](http://magiccards.info/query?q=Foul Orchard); [Geralf's Masterpiece](http://magiccards.info/query?q=Geralf's Masterpiece); [Heir of Falkenrath](http://magiccards.info/query?q=Heir of Falkenrath); [Heir to the Night](http://magiccards.info/query?q=Heir to the Night); [Highland Lake](http://magiccards.info/query?q=Highland Lake); [Hinterland Logger](http://magiccards.info/query?q=Hinterland Logger); [Incorrigible Youths](http://magiccards.info/query?q=Incorrigible Youths); [Insidious Mist](http://magiccards.info/query?q=Insidious Mist); [Invasive Surgery](http://magiccards.info/query?q=Invasive Surgery); [Just the Wind](http://magiccards.info/query?q=Just the Wind); [Lunarch Inquisitors](http://magiccards.info/query?q=Lunarch Inquisitors); [Magnifying Glass](http://magiccards.info/query?q=Magnifying Glass); [Markov Dreadknight](http://magiccards.info/query?q=Markov Dreadknight); [Perfected Form](http://magiccards.info/query?q=Perfected Form); [Pious Evangel](http://magiccards.info/query?q=Pious Evangel); [Ravenous Bloodseeker](http://magiccards.info/query?q=Ravenous Bloodseeker); [Reaper of Flight Moonsilver](http://magiccards.info/query?q=Reaper of Flight Moonsilver); [Shard of Broken Glass](http://magiccards.info/query?q=Shard of Broken Glass); [Soul Swallower](http://magiccards.info/query?q=Soul Swallower); [Stone Quarry](http://magiccards.info/query?q=Stone Quarry); [Tamiyo's Journal](http://magiccards.info/query?q=Tamiyo's Journal); [Thing in the Ice](http://magiccards.info/query?q=Thing in the Ice); [Thraben Inspector](http://magiccards.info/query?q=Thraben Inspector); [Timber Shredder](http://magiccards.info/query?q=Timber Shredder); [Warped Landscape](http://magiccards.info/query?q=Warped Landscape); [Wayward Disciple](http://magiccards.info/query?q=Wayward Disciple); [Woodland Stream](http://magiccards.info/query?q=Woodland Stream)
 * TSP: [Clockspinning](http://magiccards.info/query?q=Clockspinning); [Liege of the Pit](http://magiccards.info/query?q=Liege of the Pit); [Vesuvan Shapeshifter](http://magiccards.info/query?q=Vesuvan Shapeshifter)


### Release 1.4.9v1 (2016-02-28)

**FIXES**

* Fixed a bug of the EntersBattlefieldAllTriggeredAbility class (this fixes the Eldrazi Mimic bug).
* Fixed Secluded Steppe card number in the "Wade into Battle" commander 2015 deck sample-decks directory.
* Fixed a bug that token permanents were not bounced to hand (related to Reduce to Dreams, Whelming Wave, Part the Veil, Retract, Inundate, AEtherize, Dromar, the Banisher, Thousand Winds, Crush of Tentacles, Upheaval, Waterspout Elemental, Kederekt Leviathan, Denizen of the Deep, Llawan, Cephalid Empress).
* Fixed a bug with time stamp order and change of basic land type (e.g. Blood Moon and Spreading Seas).
* Fixed that a planeswalker that left the battlefield was not correctly removed from combat.
* Removed the commander rule 4 (mana generation restriction).
* Fixed that the flag on avatar image could be too big.
* GUI Size - Fixed that table header lines were not horizontally moved.
* Fixed that watching games did not work correctly.
* Fixed some alternate costs handling of Trap cards (e.g. wrong Mindbreak Trap cost calculation with Defense Grid on the battlefield).

**CARD FIXES**

* Reviving Vapors - Fixed that the chosen card did not go to hand.
* Stonecloaker - Fixed that the return to hand ability was not mandatory.

**Added cards (14)**

 * GPT: [Beastmaster's Magemark](http://magiccards.info/query?q=Beastmaster's Magemark); [Fencer's Magemark](http://magiccards.info/query?q=Fencer's Magemark); [Guardian's Magemark](http://magiccards.info/query?q=Guardian's Magemark); [Necromancer's Magemark](http://magiccards.info/query?q=Necromancer's Magemark)
 * INV: [Dueling Grounds](http://magiccards.info/query?q=Dueling Grounds); [Elfhame Sanctuary](http://magiccards.info/query?q=Elfhame Sanctuary); [Global Ruin](http://magiccards.info/query?q=Global Ruin)
 * LRW: [Glen Elendra Pranksters](http://magiccards.info/query?q=Glen Elendra Pranksters)
 * MIR: [Dread Specter](http://magiccards.info/query?q=Dread Specter)
 * MMQ: [Blockade Runner](http://magiccards.info/query?q=Blockade Runner)
 * ONS: [Aphetto Dredging](http://magiccards.info/query?q=Aphetto Dredging); [Dawning Purist](http://magiccards.info/query?q=Dawning Purist)
 * PDS: [Aphetto Dredging](http://magiccards.info/query?q=Aphetto Dredging)
 * WTH: [Abjure](http://magiccards.info/query?q=Abjure)


### Release 1.4.9v0 (2016-02-21)

**NEW FUNCTIONS**

* You can specify a max % quit rate that players may not exceed to be able to join the table.
* Added possibility to size a lot of GUI elements in the preferences (new tab). Not finished yet, so still some elements (mainly buttons and icons) can't be sized.

**FIXES**

* Fixed a bug of CastOnlyDuringPhaseStepSourceEffect that allowed players to cast spells in not allowed phases/steps (e.g. Chaotic Strike and Aleatory).
* Prowl - Fixed that a Mutavault that did damage was not taken unto acount to fulfill the prowl condition.
* Flashback - Fixed that spells without mana costs (e.g. Ancestral Vision) wrongly could be cast by flashback.
* Overload - Fixed that cmc of spells cast with overload were calculated wrongly with the overload costs.
* Fixed that putting copies of a card to graveyard triggered abilities that should only trigger from cards (not copies of a card) to the graveyard.
* Improved mana source check (fixed that Simian Spirit Guide's mana could be used to cast Myr Superion).
* Fixed bug that request to show players hand did not work (thanks to derFeind for pointing out the cause).
* Fixed a bug of colorless mana (e.g. caused that Heartbeat of Spring did not work with Urza's lands).
* Fixed a bug of abilities that trigger if a player cycles a card causing a "Game exception occurred: java.util.NoSuchElementException" error.

**CARD FIXES**

* Containment Priest - Fixed that it also did exile permanents that entered the battlefield transformed and the transformed permanent was no creature (e.g. flipwalker).
* Despotic Scepter - Fixed tooltip text.
* Dust to Dust - Fixed tooltip text.
* Elder Mastery - Fixed that the triggered ability did only trigger for combat damage.
* Eldrazi Displacer - Fixed that there were not effect applied between exile and return effect.
* Eldrazi Mimic - Fixed that the P/T was not set if the triggering permanent left the battlefield meanwhile.
* Essence of the Wild - Fixed that the copy effect did not work correctly.
* Guilded Drake - Fixed that the sacrifice did not happen if the target creature for exchange is no longer a valid target during resolution.
* Holdout Settlement - Fixed that the second ability was not handled as mana ability.
* Joraga Auxiliary - Fixed that he could target itself with the support ability.
* Lymph Sliver - Fixed that the absorb ability was applied for every creature on the battlefield.
* Mayael's Aria - Fixed that only creatures with power 5 or greater got the +1/+1 counter.
* Nissa's Judgment - Fixed that the second ability was not handled targeted.
* Pemmin's Aura - Fixed wrong activation cost of last ability.
* Roiling Waters - Fixed tooltip text.
* Stinkdrinker Bandit - Fixed triggered ability only triggering for controlled creatures now
* Sweep Away - Fixed that it doesn't return to hand attacking creature..
* Sylvan Offering - Fixed that there were no tokens for the controller of the spell created.
* Willbender - Fixed that it wrongly could not target also abilities.

**Added cards (146)**
 * 4ED: [Energy Tap](http://magiccards.info/query?q=Energy Tap)
 * 7ED: [Okk](http://magiccards.info/query?q=Okk)
 * 8ED: [Okk](http://magiccards.info/query?q=Okk)
 * ALL: [Balduvian Dead](http://magiccards.info/query?q=Balduvian Dead)
 * DDQ: [Abattoir Ghoul](http://magiccards.info/query?q=Abattoir Ghoul); [Appetite for Brains](http://magiccards.info/query?q=Appetite for Brains); [Barter in Blood](http://magiccards.info/query?q=Barter in Blood); [Bonds of Faith](http://magiccards.info/query?q=Bonds of Faith); [Butcher Ghoul](http://magiccards.info/query?q=Butcher Ghoul); [Butcher's Cleaver](http://magiccards.info/query?q=Butcher's Cleaver); [Captain of the Mists](http://magiccards.info/query?q=Captain of the Mists); [Cathedral Sanctifier](http://magiccards.info/query?q=Cathedral Sanctifier); [Champion of the Parish](http://magiccards.info/query?q=Champion of the Parish); [Chapel Geist](http://magiccards.info/query?q=Chapel Geist); [Cobbled Wings](http://magiccards.info/query?q=Cobbled Wings); [Compelling Deterrence](http://magiccards.info/query?q=Compelling Deterrence); [Dearly Departed](http://magiccards.info/query?q=Dearly Departed); [Diregraf Captain](http://magiccards.info/query?q=Diregraf Captain); [Diregraf Ghoul](http://magiccards.info/query?q=Diregraf Ghoul); [Dismal Backwater](http://magiccards.info/query?q=Dismal Backwater); [Doomed Traveler](http://magiccards.info/query?q=Doomed Traveler); [Dread Return](http://magiccards.info/query?q=Dread Return); [Driver of the Dead](http://magiccards.info/query?q=Driver of the Dead); [Elder Cathar](http://magiccards.info/query?q=Elder Cathar); [Emancipation Angel](http://magiccards.info/query?q=Emancipation Angel); [Falkenrath Noble](http://magiccards.info/query?q=Falkenrath Noble); [Fiend Hunter](http://magiccards.info/query?q=Fiend Hunter); [Forbidden Alchemy](http://magiccards.info/query?q=Forbidden Alchemy); [Gather the Townsfolk](http://magiccards.info/query?q=Gather the Townsfolk); [Ghoulraiser](http://magiccards.info/query?q=Ghoulraiser); [Goldnight Redeemer](http://magiccards.info/query?q=Goldnight Redeemer); [Gravecrawler](http://magiccards.info/query?q=Gravecrawler); [Gryff Vanguard](http://magiccards.info/query?q=Gryff Vanguard); [Harvester of Souls](http://magiccards.info/query?q=Harvester of Souls); [Havengul Runebinder](http://magiccards.info/query?q=Havengul Runebinder); [Human Frailty](http://magiccards.info/query?q=Human Frailty); [Increasing Devotion](http://magiccards.info/query?q=Increasing Devotion); [Makeshift Mauler](http://magiccards.info/query?q=Makeshift Mauler); [Mindwrack Demon](http://magiccards.info/query?q=Mindwrack Demon); [Mist Raven](http://magiccards.info/query?q=Mist Raven); [Moan of the Unhallowed](http://magiccards.info/query?q=Moan of the Unhallowed); [Momentary Blink](http://magiccards.info/query?q=Momentary Blink); [Moorland Inquisitor](http://magiccards.info/query?q=Moorland Inquisitor); [Nephalia Smuggler](http://magiccards.info/query?q=Nephalia Smuggler); [Pore Over the Pages](http://magiccards.info/query?q=Pore Over the Pages); [Rebuke](http://magiccards.info/query?q=Rebuke); [Relentless Skaabs](http://magiccards.info/query?q=Relentless Skaabs); [Scrapskin Drake](http://magiccards.info/query?q=Scrapskin Drake); [Screeching Skaab](http://magiccards.info/query?q=Screeching Skaab); [Seraph Sanctuary](http://magiccards.info/query?q=Seraph Sanctuary); [Sever the Bloodline](http://magiccards.info/query?q=Sever the Bloodline); [Sharpened Pitchfork](http://magiccards.info/query?q=Sharpened Pitchfork); [Slayer of the Wicked](http://magiccards.info/query?q=Slayer of the Wicked); [Spectral Gateguards](http://magiccards.info/query?q=Spectral Gateguards); [Stitched Drake](http://magiccards.info/query?q=Stitched Drake); [Tandem Lookout](http://magiccards.info/query?q=Tandem Lookout); [Thraben Heretic](http://magiccards.info/query?q=Thraben Heretic); [Tooth Collector](http://magiccards.info/query?q=Tooth Collector); [Topplegeist](http://magiccards.info/query?q=Topplegeist); [Tower Geist](http://magiccards.info/query?q=Tower Geist); [Tranquil Cove](http://magiccards.info/query?q=Tranquil Cove); [Tribute to Hunger](http://magiccards.info/query?q=Tribute to Hunger); [Unbreathing Horde](http://magiccards.info/query?q=Unbreathing Horde); [Victim of Night](http://magiccards.info/query?q=Victim of Night); [Village Bell-Ringer](http://magiccards.info/query?q=Village Bell-Ringer); [Voice of the Provinces](http://magiccards.info/query?q=Voice of the Provinces)
 * DIS: [Gnat Alley Creeper](http://magiccards.info/query?q=Gnat Alley Creeper)
 * DRK: [Gaea's Touch](http://magiccards.info/query?q=Gaea's Touch)
 * DST: [Inflame](http://magiccards.info/query?q=Inflame)
 * EMA: [Force of Will](http://magiccards.info/query?q=Force of Will); [Wasteland](http://magiccards.info/query?q=Wasteland)
 * EXO: [Fade Away](http://magiccards.info/query?q=Fade Away); [Plaguebearer](http://magiccards.info/query?q=Plaguebearer)
 * FUT: [Lost Auramancers](http://magiccards.info/query?q=Lost Auramancers); [Nacatl War-Pride](http://magiccards.info/query?q=Nacatl War-Pride); [Storm Entity](http://magiccards.info/query?q=Storm Entity)
 * INV: [Cauldron Dance](http://magiccards.info/query?q=Cauldron Dance)
 * LEG: [Energy Tap](http://magiccards.info/query?q=Energy Tap)
 * LRW: [Needle Drop](http://magiccards.info/query?q=Needle Drop)
 * ME2: [Balduvian Dead](http://magiccards.info/query?q=Balduvian Dead)
 * ME3: [Gaea's Touch](http://magiccards.info/query?q=Gaea's Touch)
 * MOR: [Graceful Reprieve](http://magiccards.info/query?q=Graceful Reprieve); [Sunflare Shaman](http://magiccards.info/query?q=Sunflare Shaman)
 * ONS: [Ixidor's Will](http://magiccards.info/query?q=Ixidor's Will); [Skittish Valesk](http://magiccards.info/query?q=Skittish Valesk); [Tephraderm](http://magiccards.info/query?q=Tephraderm); [Wirewood Pride](http://magiccards.info/query?q=Wirewood Pride)
 * PCY: [Inflame](http://magiccards.info/query?q=Inflame); [Overburden](http://magiccards.info/query?q=Overburden); [Rhystic Circle](http://magiccards.info/query?q=Rhystic Circle)
 * PLC: [Hunting Wilds](http://magiccards.info/query?q=Hunting Wilds)
 * RAV: [Leashling](http://magiccards.info/query?q=Leashling); [Wojek Embermage](http://magiccards.info/query?q=Wojek Embermage)
 * SCG: [Bladewing's Thrall](http://magiccards.info/query?q=Bladewing's Thrall)
 * SOI: [Compelling Deterrence](http://magiccards.info/query?q=Compelling Deterrence); [Crow of Dark Tidings](http://magiccards.info/query?q=Crow of Dark Tidings); [Dance with Devils](http://magiccards.info/query?q=Dance with Devils); [Dead Weight](http://magiccards.info/query?q=Dead Weight); [Devil's Playground](http://magiccards.info/query?q=Devil's Playground); [Duskwatch Recruiter](http://magiccards.info/query?q=Duskwatch Recruiter); [Ember-Eye Wolf](http://magiccards.info/query?q=Ember-Eye Wolf); [Explosive Apparatus](http://magiccards.info/query?q=Explosive Apparatus); [Expose Evil](http://magiccards.info/query?q=Expose Evil); [Fiery Temper](http://magiccards.info/query?q=Fiery Temper); [Furtive Homunculus](http://magiccards.info/query?q=Furtive Homunculus); [Hound of the Farbogs](http://magiccards.info/query?q=Hound of the Farbogs); [Krallenhorde Howler](http://magiccards.info/query?q=Krallenhorde Howler); [Lamplighter of Selhoff](http://magiccards.info/query?q=Lamplighter of Selhoff); [Lightning Axe](http://magiccards.info/query?q=Lightning Axe); [Magmatic Chasm](http://magiccards.info/query?q=Magmatic Chasm); [Mindwrack Demon](http://magiccards.info/query?q=Mindwrack Demon); [Niblis of Dusk](http://magiccards.info/query?q=Niblis of Dusk); [Pack Guardian](http://magiccards.info/query?q=Pack Guardian); [Pieces of the Puzzle](http://magiccards.info/query?q=Pieces of the Puzzle); [Pore Over the Pages](http://magiccards.info/query?q=Pore Over the Pages); [Quilled Wolf](http://magiccards.info/query?q=Quilled Wolf); [Sanguinary Mage](http://magiccards.info/query?q=Sanguinary Mage); [Shamble Back](http://magiccards.info/query?q=Shamble Back); [Stoic Builder](http://magiccards.info/query?q=Stoic Builder); [Structural Distortion](http://magiccards.info/query?q=Structural Distortion); [Tooth Collector](http://magiccards.info/query?q=Tooth Collector); [Topplegeist](http://magiccards.info/query?q=Topplegeist); [Voldaren Duelist](http://magiccards.info/query?q=Voldaren Duelist); [Watcher in the Web](http://magiccards.info/query?q=Watcher in the Web)
 * TOR: [Cleansing Meditation](http://magiccards.info/query?q=Cleansing Meditation)
 * TSP: [Knight of the Holy Nimbus](http://magiccards.info/query?q=Knight of the Holy Nimbus)
 * UDS: [Bubbling Muck](http://magiccards.info/query?q=Bubbling Muck)
 * USG: [Okk](http://magiccards.info/query?q=Okk)
 * WTH: [Mana Web](http://magiccards.info/query?q=Mana Web)