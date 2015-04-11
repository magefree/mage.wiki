[[All release notes|Changes-of-dev-releases]]

### Release 1.3.dev 2015-03-14v6 (2015-04-11)
* Added Tempest Remastered Set
* Added a deck hash code that is shown in the game log for each deck so you can verify if a deck is changed.

**FIXES**
* Fixed some problems with order selection of triggered abilities not showing the card images.
* Exploit - Fixed that Exploit also triggered if the creature with Exploit left the battlefield before the first ability of Exploit resolved.
* Morph/Megamorph - Fixed that morph cards that where manifested could only be turned face up for its morphcosts. They can now also be turned face up for the manifest turn face up costs.
* Fixed some problems with transform triggering on the wrong card side.
* Fixed that continuous effects of copied cards with limited duration stop to work as the copied card stops to exist.
* Fixed that to allow watchers of a game to see the hand cards of players did not work correctly.
* Fixed that modes (if more than one was selected) did not resolve in the order they are written on the card but in order of selection by user.


* Arashin Sovereign - Fixed that the player had no option to let the card go to the graveyard.
* Chained Throatseeker - Fixed that it could not attack if defending player hat a poison counter.
* Chord of Calling - Fixed that it was mandatory to find a card if it did exist.
* Deadeye Navigator - Fixed that the return effect was always done independant from zone changes that happended.
* Eyes of the Wisent - Fixed that the triggered effect was not optional.
* Feldon of the Third Path - Fixed that to the token was no Artifact card type added.
* Fleetfoot Panther - Fixed filter condition for creature to return.
* Foul Renewal - Fixed that the value  was added instead of subtracted to taget's power/toughness.
* Frontier Siege - Fixed the dragon ability did not fire the fighting event.
* Harabaz Druid - FIxed allowing any combinations of colors instead of any one color.
* Humble Defector - Fixed that if its activated ability is on the stack and the Humble Defector left battlefield and returned before resolving the control of it changed regardless.
* Lightkeeper of Emeria - Fixed that the lifegain was not multiplied by two.
* Loyal Cathar - Fixed that dies triggered ability also triggered for the night side card.
* Obscuring AEther - Fixed that the turn face down ability did not work.
* Orator of Ojutai - Fixed that triggered ability did not work if Orator of Ojutai was destroyed before resolution.
* Orator of Ojutai - Fixed that the card draw did not work always as expected.
* Necropotence - Fixed that the name of the exiled cards was shown in the log.
* Nether Traitor - Fixed that the last ability did not trigger if a Token creature died.
* Polymorphous Rush - Fixed missing filter (controlled creatures).
* Rise // Fall - Fixed a bug that the discard of Fall did not work correctly.
* Ruinous Minotaur - Fixed that the sacrifice was optional.
* Scaleguard Sentinels - Fixed that triggered ability did not work if Scaleguard Sentinels was destroyed before resolution.
* Self-Inflicted Wound - Fixed that controller instead of target opponent got damage.
* Shorecrasher Elemental - Fixed that the creature was not correctly exiled and returned face down to battlefield.
* Skyshroud Cutter - Fixed wrong live gain from 6 to correctly 5.
* Wirewood Channeler - Fixed allowing any combinations of colors instead of any one color.
* Worldgorger Dragon - Fixed that the exiled permanents did not return after Worldgorger Dragon left the battlefield.
* Yomiji, Who Bars the Way - Fixed that the return effect did not work.

**Added cards ()**


### Release 1.3.dev 2015-03-14v5 (2015-03-26)
**FIXES**
* Dynamic mana effects - Fixed that dynamic mana effects (e.g. Cabal Coffers, Elvish Archdruid) did not benefit from mana manipulation effects like Mana Reflection.
Fixed that to manifest an aura enchantments did not work correctly.
* Convoke - Fixed that it was not possible to pay with convoke mana costs containing no colorless mana.
* Fixed handling of singleton abilities gained to face down creatures (fixes Cloudform not giving Flying and Hexproof to enchanted permanent correctly).
* Combat - Fixed a bug that creatures that have to block were not forced to block.
* Fixed not working Raid condition.
* CantBeCounteredControlledEffect - Fixed a bug that the counter source was not cheched correctly (e.g. it was possible to counter spells with blue counters after Autumn's Veil).


* Ashcloud Phoenix - Fixed that the dies triggered abilitiy worked if he died face down.
* Blood-Chin Rager - Fixed that the can't be blocked effect did last until game end.
* Brutal Hordechief - Fixed a bug that prevented controller from making block decisions.
* Call the Skybreaker - Fixed wrong Retrace costs.
* Cavern of Souls - Fixed a bug of the can't be countered handling.
* Chorus of the Conclave - Fixed that the counter were not added to the creature cast.
* Den Protector - Fixed that the triggered ability was missing.
* Devout Witness - Fixed missing discard card cost.
* Diluvian Primordial - Fixed a bug that the game was stuck after casting a spell from opponents graveyard.
* Dragon-Scarred Bear - Fixed wrong sub- and supertype.
* Dragonlord Dromoka - Fixed that the can't cast ability did not work.
* Dromoka's Command - Fixed second mode that was not restricted to enchantments but permanents.
* Dromoka's Command - Fixed that mode 3 is applied before mode 4 resolves.
* Evershrike - Fixed wrong mana cost to cast.
* Fracturing Gust - Fixed that the life gain did not work if permanent with life gain preventing effect was destroyed.
* Foul Renewal - Fixed that the X value was set fix to 4 instead of toughness of the returned creature.
* Hardened Berserker - Fixed that the cost reduction did only work if no spell cast was canceled.
* Keeper of the Lens - Fixed wrong rarity (was uncommon instead of common).
* Leyline of Singularity - Fixed that also lands wrongly became legendary.
* Liliana of the Veil - Fixed that for the third ability permanents with hexproof could not be selected.
* Martyr of Sands - Fixed that a player got only a maximum of 3 life also if he tried to reveal more cards.
* Mikaeus, the Unhallowed - Fixed that the given undying ability did not trigger.
* Necropotence - Fixed that the face down card going to hand was revealed in game log.
* Path to Exile - Fixed that zone change replacement effects prevented the search effect to happen.
* Pyxis of Pandemonium - Fixed that the exiled permanents were not put to battlefield.
* Salt Road Quartermasters - Fixed missing cardType and wrong super/subtypes.
* Scroll of the Masters - Fixed activated ability (did add counter instaed of doing a boost until end of turn).
* Shorecrasher Elemental - Fixed that the choice how to boost was not made during resolutiuon.
* Silumgar's Command - Fixed tooltip text of first mode.
* Soulfire Grand Master - Fixed that lifegain did not work correctly.
* Spitting Image - Fixed wrong Retrace costs.
* The Abyss - Fixed wrong collectors number (number of Recall).
* Undiscovered Paradise - Fixed that the return to hand effect did wrongly use the stack.

**Added cards (66)**
 * 7ED: [Phyrexian Colossus](http://magiccards.info/query?q=Phyrexian Colossus)
 * 8ED: [Phyrexian Colossus](http://magiccards.info/query?q=Phyrexian Colossus)
 * APC: [Gerrard Capashen](http://magiccards.info/query?q=Gerrard Capashen)
 * ARC: [Skirk Marauder](http://magiccards.info/query?q=Skirk Marauder)
 * DDE: [Darigaaz, the Igniter](http://magiccards.info/query?q=Darigaaz, the Igniter); [Gerrard Capashen](http://magiccards.info/query?q=Gerrard Capashen); [Hornet Cannon](http://magiccards.info/query?q=Hornet Cannon); [Phyrexian Battleflies](http://magiccards.info/query?q=Phyrexian Battleflies); [Phyrexian Colossus](http://magiccards.info/query?q=Phyrexian Colossus); [Phyrexian Processor](http://magiccards.info/query?q=Phyrexian Processor); [Phyrexian Totem](http://magiccards.info/query?q=Phyrexian Totem); [Sanguine Guard](http://magiccards.info/query?q=Sanguine Guard); [Sunscape Battlemage](http://magiccards.info/query?q=Sunscape Battlemage); [Thornscape Apprentice](http://magiccards.info/query?q=Thornscape Apprentice); [Thornscape Battlemage](http://magiccards.info/query?q=Thornscape Battlemage)
 * DDH: [Agonizing Demise](http://magiccards.info/query?q=Agonizing Demise); [Fleetfoot Panther](http://magiccards.info/query?q=Fleetfoot Panther); [Morgue Toad](http://magiccards.info/query?q=Morgue Toad); [Ogre Savant](http://magiccards.info/query?q=Ogre Savant); [Steamcore Weird](http://magiccards.info/query?q=Steamcore Weird)
 * DDJ: [Ogre Savant](http://magiccards.info/query?q=Ogre Savant); [Steamcore Weird](http://magiccards.info/query?q=Steamcore Weird)
 * DIS: [Anthem of Rakdos](http://magiccards.info/query?q=Anthem of Rakdos)
 * DST: [Retract](http://magiccards.info/query?q=Retract)
 * EXO: [Slaughter](http://magiccards.info/query?q=Slaughter)
 * GPT: [Cry of Contrition](http://magiccards.info/query?q=Cry of Contrition); [Ogre Savant](http://magiccards.info/query?q=Ogre Savant); [Steamcore Weird](http://magiccards.info/query?q=Steamcore Weird)
 * ICE: [Wall of Pine Needles](http://magiccards.info/query?q=Wall of Pine Needles)
 * INV: [Agonizing Demise](http://magiccards.info/query?q=Agonizing Demise); [Darigaaz, the Igniter](http://magiccards.info/query?q=Darigaaz, the Igniter); [Phyrexian Battleflies](http://magiccards.info/query?q=Phyrexian Battleflies); [Thornscape Apprentice](http://magiccards.info/query?q=Thornscape Apprentice)
 * JUD: [Balthor the Defiled](http://magiccards.info/query?q=Balthor the Defiled); [Phantom Tiger](http://magiccards.info/query?q=Phantom Tiger); [Wormfang Drake](http://magiccards.info/query?q=Wormfang Drake)
 * LGN: [Lowland Tracker](http://magiccards.info/query?q=Lowland Tracker); [Skirk Marauder](http://magiccards.info/query?q=Skirk Marauder)
 * MRD: [Empyrial Plate](http://magiccards.info/query?q=Empyrial Plate); [Scythe of the Wretched](http://magiccards.info/query?q=Scythe of the Wretched)
 * ONS: [Broodhatch Nantuko](http://magiccards.info/query?q=Broodhatch Nantuko); [Death Pulse](http://magiccards.info/query?q=Death Pulse); [Haunted Cadaver](http://magiccards.info/query?q=Haunted Cadaver); [Symbiotic Beast](http://magiccards.info/query?q=Symbiotic Beast)
 * PLS: [Fleetfoot Panther](http://magiccards.info/query?q=Fleetfoot Panther); [Morgue Toad](http://magiccards.info/query?q=Morgue Toad); [Sunscape Battlemage](http://magiccards.info/query?q=Sunscape Battlemage); [Thornscape Battlemage](http://magiccards.info/query?q=Thornscape Battlemage)
 * PO2: [Coastal Wizard](http://magiccards.info/query?q=Coastal Wizard)
 * PTK: [Lady Sun](http://magiccards.info/query?q=Lady Sun)
 * SCG: [Treetop Scout](http://magiccards.info/query?q=Treetop Scout)
 * STH: [Hornet Cannon](http://magiccards.info/query?q=Hornet Cannon)
 * TMP: [Sadistic Glee](http://magiccards.info/query?q=Sadistic Glee)
 * TOR: [Faceless Butcher](http://magiccards.info/query?q=Faceless Butcher); [Shade's Form](http://magiccards.info/query?q=Shade's Form)
 * TSB: [Faceless Butcher](http://magiccards.info/query?q=Faceless Butcher); [Thornscape Battlemage](http://magiccards.info/query?q=Thornscape Battlemage)
 * TSP: [Phyrexian Totem](http://magiccards.info/query?q=Phyrexian Totem)
 * USG: [Phyrexian Colossus](http://magiccards.info/query?q=Phyrexian Colossus); [Phyrexian Processor](http://magiccards.info/query?q=Phyrexian Processor); [Treetop Rangers](http://magiccards.info/query?q=Treetop Rangers)

### Release 1.3.dev 2015-03-14v4 (2015-03-20)
**FIXES**
* Added option to set the order if multiple cards going to graveyard at the same time.
* Tiny Leaders Format - Fixed a bug that happened as you did not set the Leader name to the deck name.
* Manifest - Fixed that the name of the manifested card was shown in the game log.

* Arashin Foremost - Fixed that it wrongly targeted any warrior instead of another warrior.
* Deathmist Raptor - Fixed a bug that the ability to return it from graveyard did not trigger.
* Dragon Whisperer - Fixed that its firebreathing wrongly cost R instead of 1R.
* Dragonlord Kolaghan - Fixed wrong power (was 5 instead of 6).
* Elusive Spellfist - Fixed that the can't be block effect did not end on turns end.
* Ojutai's Summons - Fixed tooltip text ("with flying" was missing).
* Revealing Wind - Fixed that the selected card was not revealed.
* Scale Blessing - Fixed that the second effect was not applied.
* Scaleguard Sentinels - Fixed that the +1/+1 counter was not added if a dragon from hand was revealed.
* Surrak, the Hunt Caller - Fixed wrong tooltip.
* Savage Ventmaw - Fixed that it produced UUURRR instead of GGGRRR.
* The Chain Veil - Fixed that the activated ability did not only last until end of turn.

### Release 1.3.dev 2015-03-14v3 (2015-03-19)
**FIXES**
* Changed font for feedback area from "times" to logical java font "Dialog".
* Fixed a bug of Tiny Leaders format that user was disconnected as he submitted his deck after sideboarding.
* DTK 264/264 cards included.

* Grizzly Fate - Fixed that Beast instead of Bear tokens were created.
* Kaalia of the Vast - Fixed that the creature put into play was not tapped.
* Loyal Sentry - Fixed a bug that the blocked creature was not destroyed.

**Added cards (13)**
 * DTK: [Arashin Sovereign](http://magiccards.info/query?q=Arashin Sovereign); [Atarka's Command](http://magiccards.info/query?q=Atarka's Command); [Death Wind](http://magiccards.info/query?q=Death Wind); [Dragon Hunter](http://magiccards.info/query?q=Dragon Hunter); [Dragonlord Dromoka](http://magiccards.info/query?q=Dragonlord Dromoka); [Dragonlord Kolaghan](http://magiccards.info/query?q=Dragonlord Kolaghan); [Gleam of Authority](http://magiccards.info/query?q=Gleam of Authority); [Narset Transcendent](http://magiccards.info/query?q=Narset Transcendent); [Orator of Ojutai](http://magiccards.info/query?q=Orator of Ojutai); [Qarsi Deceiver](http://magiccards.info/query?q=Qarsi Deceiver); [Scale Blessing](http://magiccards.info/query?q=Scale Blessing)
 * HML: [Cemetery Gate](http://magiccards.info/query?q=Cemetery Gate)
 * SCG: [Dragonstalker](http://magiccards.info/query?q=Dragonstalker)

### Release 1.3.dev 2015-03-14v2 (2015-03-18)

* Added cards (81):
 * 10E: [Treetop Bracers](http://magiccards.info/query?q=Treetop Bracers)
 * 9ED: [Treetop Bracers](http://magiccards.info/query?q=Treetop Bracers)
 * DTK: [Ambuscade Shaman](http://magiccards.info/query?q=Ambuscade Shaman); [Ancestral Statue](http://magiccards.info/query?q=Ancestral Statue); [Atarka Efreet](http://magiccards.info/query?q=Atarka Efreet); [Atarka Pummeler](http://magiccards.info/query?q=Atarka Pummeler); [Berserkers' Onslaught](http://magiccards.info/query?q=Berserkers' Onslaught); [Blood-Chin Rager](http://magiccards.info/query?q=Blood-Chin Rager); [Butcher's Glee](http://magiccards.info/query?q=Butcher's Glee); [Coat with Venom](http://magiccards.info/query?q=Coat with Venom); [Corpseweft](http://magiccards.info/query?q=Corpseweft); [Deadly Wanderings](http://magiccards.info/query?q=Deadly Wanderings); [Defeat](http://magiccards.info/query?q=Defeat); [Draconic Roar](http://magiccards.info/query?q=Draconic Roar); [Dragonloft Idol](http://magiccards.info/query?q=Dragonloft Idol); [Dutiful Attendant](http://magiccards.info/query?q=Dutiful Attendant); [Flatten](http://magiccards.info/query?q=Flatten); [Foul Renewal](http://magiccards.info/query?q=Foul Renewal); [Foul-Tongue Invocation](http://magiccards.info/query?q=Foul-Tongue Invocation); [Foul-Tongue Shriek](http://magiccards.info/query?q=Foul-Tongue Shriek); [Gate Smasher](http://magiccards.info/query?q=Gate Smasher); [Hardened Berserker](http://magiccards.info/query?q=Hardened Berserker); [Hedonist's Trove](http://magiccards.info/query?q=Hedonist's Trove); [Impact Tremors](http://magiccards.info/query?q=Impact Tremors); [Keeper of the Lens](http://magiccards.info/query?q=Keeper of the Lens); [Kolaghan Aspirant](http://magiccards.info/query?q=Kolaghan Aspirant); [Kolaghan Forerunners](http://magiccards.info/query?q=Kolaghan Forerunners); [Kolaghan Stormsinger](http://magiccards.info/query?q=Kolaghan Stormsinger); [Living Lore](http://magiccards.info/query?q=Living Lore); [Lose Calm](http://magiccards.info/query?q=Lose Calm); [Magmatic Chasm](http://magiccards.info/query?q=Magmatic Chasm); [Marsh Hulk](http://magiccards.info/query?q=Marsh Hulk); [Minister of Pain](http://magiccards.info/query?q=Minister of Pain); [Mirror Mockery](http://magiccards.info/query?q=Mirror Mockery); [Monastery Loremaster](http://magiccards.info/query?q=Monastery Loremaster); [Mystic Meditation](http://magiccards.info/query?q=Mystic Meditation); [Ojutai Interceptor](http://magiccards.info/query?q=Ojutai Interceptor); [Ojutai's Breath](http://magiccards.info/query?q=Ojutai's Breath); [Palace Familiar](http://magiccards.info/query?q=Palace Familiar); [Profaner of the Dead](http://magiccards.info/query?q=Profaner of the Dead); [Qal Sisma Behemoth](http://magiccards.info/query?q=Qal Sisma Behemoth); [Qarsi Sadist](http://magiccards.info/query?q=Qarsi Sadist); [Rakshasa Gravecaller](http://magiccards.info/query?q=Rakshasa Gravecaller); [Reckless Imp](http://magiccards.info/query?q=Reckless Imp); [Reduce in Stature](http://magiccards.info/query?q=Reduce in Stature); [Risen Executioner](http://magiccards.info/query?q=Risen Executioner); [Sabertooth Outrider](http://magiccards.info/query?q=Sabertooth Outrider); [Sarkhan's Rage](http://magiccards.info/query?q=Sarkhan's Rage); [Scaleguard Sentinels](http://magiccards.info/query?q=Scaleguard Sentinels); [Seismic Rupture](http://magiccards.info/query?q=Seismic Rupture); [Self-Inflicted Wound](http://magiccards.info/query?q=Self-Inflicted Wound); [Shambling Goblin](http://magiccards.info/query?q=Shambling Goblin); [Sibsig Icebreakers](http://magiccards.info/query?q=Sibsig Icebreakers); [Sidisi's Faithful](http://magiccards.info/query?q=Sidisi's Faithful); [Sight Beyond Sight](http://magiccards.info/query?q=Sight Beyond Sight); [Silumgar Assassin](http://magiccards.info/query?q=Silumgar Assassin); [Silumgar Sorcerer](http://magiccards.info/query?q=Silumgar Sorcerer); [Silumgar Spell-Eater](http://magiccards.info/query?q=Silumgar Spell-Eater); [Silumgar's Scorn](http://magiccards.info/query?q=Silumgar's Scorn); [Skywise Teachings](http://magiccards.info/query?q=Skywise Teachings); [Stormrider Rig](http://magiccards.info/query?q=Stormrider Rig); [Taigam's Strike](http://magiccards.info/query?q=Taigam's Strike); [Tail Slash](http://magiccards.info/query?q=Tail Slash); [Tapestry of the Ages](http://magiccards.info/query?q=Tapestry of the Ages); [Thunderbreak Regent](http://magiccards.info/query?q=Thunderbreak Regent); [Twin Bolt](http://magiccards.info/query?q=Twin Bolt); [Ukud Cobra](http://magiccards.info/query?q=Ukud Cobra); [Vandalize](http://magiccards.info/query?q=Vandalize); [Virulent Plague](http://magiccards.info/query?q=Virulent Plague); [Void Squall](http://magiccards.info/query?q=Void Squall); [Volcanic Rush](http://magiccards.info/query?q=Volcanic Rush); [Volcanic Vision](http://magiccards.info/query?q=Volcanic Vision); [Vulturous Aven](http://magiccards.info/query?q=Vulturous Aven); [Warbringer](http://magiccards.info/query?q=Warbringer); [Youthful Scholar](http://magiccards.info/query?q=Youthful Scholar); [Zephyr Scribe](http://magiccards.info/query?q=Zephyr Scribe)
 * MGDC: [Scaleguard Sentinels](http://magiccards.info/query?q=Scaleguard Sentinels); [Thunderbreak Regent](http://magiccards.info/query?q=Thunderbreak Regent)
 * MOR: [Luminescent Rain](http://magiccards.info/query?q=Luminescent Rain); [Roar of the Crowd](http://magiccards.info/query?q=Roar of the Crowd)
 * NMS: [Treetop Bracers](http://magiccards.info/query?q=Treetop Bracers)



### Release 1.3.dev 2015-03-14v1

**New Features**
* Dragons of Tarkir Set (179 of 264 cards included)
* New Format - Tiny Leaders (you need to write the name of your Tiny Leader in the deck name!)
* MTGO Legacy Cube 2015
* You can switch on/off the spell counter for storm

**FIXES**
* Fixed a bug that replacemet effects did not work if the source object of the replacemet effect also changed zone.
* Storm counter - Moved the counter to hot key area to prevent area movement for small screen resolutions. Added an option in preferences to switch counter on/off.
* Storm - Fixed a bug that the number of copies for storm were calculated wrong if a card was cast multiple times in one turn (e.g. by Yawgmoth's Will).
* Bestow - Fixed handling of Bestow that left the bestow creature as ara on the battlefield after the enchanted creature died.
* Cascade - Fixed a bug that caused the controlling player to lose the game if all cards of the library were exiled with cascade although the cards were returned to library.
* Fixed a bug that could cause endless loop of applying replacement/prevention effects (e.g. prevent effect of Hedron-Field Purists) locking the UI.
* Suspend - Removed the use prompt for suspend spells that can't be cast without suspend (e.g. Ancestral Vision) because mana payment can't be undone at this point anyway.
* Convoke - Fixed a bug that for convoke was wrongly checked that a creature has to be in the graveyard of the controller.
* Fixed that manifested card wrongly went to exile face down.
* Fixed that exile costs were not applied if the exiled creature was not moved to the exile zone because of (e.g. commander) replacement effect. Exile costs are considered as paid now (117.11).


**CARD FIXES**
* AEtherspouts - Fixed a bug that could lead to endless loop if player left during resolution.
* Bant Charm - Fixed missing null pointer check.
* Epochrasite - Fixed the not working suspend handling.
* Comet Storm - Fixed wrong damage handling for target players.
* Cylian Elf - Fixed missing creature card type attribute.
* Daretti, Scrap Savant - Fixed a bug that the game is locked if multiple delayed triggered abilities from the emblem trigger.
* Extirpate - Fixed that non basic lands could not be selected.
* Geist of Saint Traft - Fixed that the Token was not exiled at end of combat.
* It That Betrayed - Fixed a bug that sacrificing controlled but not owned permanents came back to the battlefield of the controller of It That Betrayed
* Jhoira of the Ghitu - Fixed the not working suspend handling.
* Lobotomy - Fixed that non basic lands could not be selected.
* Natural Order - Fixed that it was possible to search for all green cards instead of only green creature cards.
* Nemesis of Mortals - Fixed that the cost reduction did not work for the monstrosity ability.
* Parallax Wave - Fixed a bug that always all exiled objects returned also if they were exiled by an earlier instance of Parallax Wave (combo with Opalescence).
* Suppression Field - Fixed that the effect was also applied to special actions (e.g. Convoke).
* Surgical Extraction - Fixed that non basic lands could not be selected.
* True-Name Nemesis - Fixed that the protection ability did not work correctly concerning abilities of cards of target player in graveyard (e.g. Vengeful Pharaoh).

**ADDED CARDS (335)**
 * 10E: [Stun](http://magiccards.info/query?q=Stun)
 * 4ED: [Sandstorm](http://magiccards.info/query?q=Sandstorm)
 * 5ED: [The Wretched](http://magiccards.info/query?q=The Wretched)
 * ARC: [Rakdos Guildmage](http://magiccards.info/query?q=Rakdos Guildmage)
 * ARN: [Sandstorm](http://magiccards.info/query?q=Sandstorm)
 * ATQ: [Power Artifact](http://magiccards.info/query?q=Power Artifact)
 * CMD: [Orzhov Guildmage](http://magiccards.info/query?q=Orzhov Guildmage); [Wrecking Ball](http://magiccards.info/query?q=Wrecking Ball)
 * DDG: [Jaws of Stone](http://magiccards.info/query?q=Jaws of Stone)
 * DDI: [Angelic Shield](http://magiccards.info/query?q=Angelic Shield); [Jaws of Stone](http://magiccards.info/query?q=Jaws of Stone)
 * DIS: [Rakdos Guildmage](http://magiccards.info/query?q=Rakdos Guildmage); [Wrecking Ball](http://magiccards.info/query?q=Wrecking Ball)
 * DST: [Tel-Jilad Outrider](http://magiccards.info/query?q=Tel-Jilad Outrider)
 * DTK: [Acid-Spewer Dragon](http://magiccards.info/query?q=Acid-Spewer Dragon); [Aerie Bowmasters](http://magiccards.info/query?q=Aerie Bowmasters); [Ainok Artillerist](http://magiccards.info/query?q=Ainok Artillerist); [Ainok Survivalist](http://magiccards.info/query?q=Ainok Survivalist); [Anafenza, Kin-Tree Spirit](http://magiccards.info/query?q=Anafenza, Kin-Tree Spirit); [Ancient Carp](http://magiccards.info/query?q=Ancient Carp); [Anticipate](http://magiccards.info/query?q=Anticipate); [Arashin Foremost](http://magiccards.info/query?q=Arashin Foremost); [Artful Maneuver](http://magiccards.info/query?q=Artful Maneuver); [Assault Formation](http://magiccards.info/query?q=Assault Formation); [Atarka Beastbreaker](http://magiccards.info/query?q=Atarka Beastbreaker); [Atarka Monument](http://magiccards.info/query?q=Atarka Monument); [Avatar of the Resolute](http://magiccards.info/query?q=Avatar of the Resolute); [Aven Sunstriker](http://magiccards.info/query?q=Aven Sunstriker); [Aven Tactician](http://magiccards.info/query?q=Aven Tactician); [Battle Mastery](http://magiccards.info/query?q=Battle Mastery); [Belltoll Dragon](http://magiccards.info/query?q=Belltoll Dragon); [Blessed Reincarnation](http://magiccards.info/query?q=Blessed Reincarnation); [Blood-Chin Fanatic](http://magiccards.info/query?q=Blood-Chin Fanatic); [Boltwing Marauder](http://magiccards.info/query?q=Boltwing Marauder); [Center Soul](http://magiccards.info/query?q=Center Soul); [Champion of Arashin](http://magiccards.info/query?q=Champion of Arashin); [Circle of Elders](http://magiccards.info/query?q=Circle of Elders); [Clone Legion](http://magiccards.info/query?q=Clone Legion); [Collected Company](http://magiccards.info/query?q=Collected Company); [Colossodon Yearling](http://magiccards.info/query?q=Colossodon Yearling); [Commune with Lava](http://magiccards.info/query?q=Commune with Lava); [Conifer Strider](http://magiccards.info/query?q=Conifer Strider); [Contradict](http://magiccards.info/query?q=Contradict); [Crater Elemental](http://magiccards.info/query?q=Crater Elemental); [Cunning Breezedancer](http://magiccards.info/query?q=Cunning Breezedancer); [Custodian of the Trove](http://magiccards.info/query?q=Custodian of the Trove); [Damnable Pact](http://magiccards.info/query?q=Damnable Pact); [Dance of the Skywise](http://magiccards.info/query?q=Dance of the Skywise); [Deathbringer Regent](http://magiccards.info/query?q=Deathbringer Regent); [Deathmist Raptor](http://magiccards.info/query?q=Deathmist Raptor); [Den Protector](http://magiccards.info/query?q=Den Protector); [Descent of the Dragons](http://magiccards.info/query?q=Descent of the Dragons); [Dirgur Nemesis](http://magiccards.info/query?q=Dirgur Nemesis); [Display of Dominance](http://magiccards.info/query?q=Display of Dominance); [Dragon Fodder](http://magiccards.info/query?q=Dragon Fodder); [Dragonlord Atarka](http://magiccards.info/query?q=Dragonlord Atarka); [Dragonlord Ojutai](http://magiccards.info/query?q=Dragonlord Ojutai); [Dragonlord Silumgar](http://magiccards.info/query?q=Dragonlord Silumgar); [Dragonlord's Prerogative](http://magiccards.info/query?q=Dragonlord's Prerogative); [Dragonlord's Servant](http://magiccards.info/query?q=Dragonlord's Servant); [Dragon-Scarred Bear](http://magiccards.info/query?q=Dragon-Scarred Bear); [Dragon's Eye Sentry](http://magiccards.info/query?q=Dragon's Eye Sentry); [Dragon Tempest](http://magiccards.info/query?q=Dragon Tempest); [Dragon Whisperer](http://magiccards.info/query?q=Dragon Whisperer); [Dromoka Captain](http://magiccards.info/query?q=Dromoka Captain); [Dromoka Dunecaster](http://magiccards.info/query?q=Dromoka Dunecaster); [Dromoka Monument](http://magiccards.info/query?q=Dromoka Monument); [Dromoka's Command](http://magiccards.info/query?q=Dromoka's Command); [Dromoka's Gift](http://magiccards.info/query?q=Dromoka's Gift); [Dromoka Warrior](http://magiccards.info/query?q=Dromoka Warrior); [Duress](http://magiccards.info/query?q=Duress); [Echoes of the Kin Tree](http://magiccards.info/query?q=Echoes of the Kin Tree); [Elusive Spellfist](http://magiccards.info/query?q=Elusive Spellfist); [Encase in Ice](http://magiccards.info/query?q=Encase in Ice); [Enduring Scalelord](http://magiccards.info/query?q=Enduring Scalelord); [Enduring Victory](http://magiccards.info/query?q=Enduring Victory); [Epic Confrontation](http://magiccards.info/query?q=Epic Confrontation); [Evolving Wilds](http://magiccards.info/query?q=Evolving Wilds); [Explosive Vegetation](http://magiccards.info/query?q=Explosive Vegetation); [Fate Forgotten](http://magiccards.info/query?q=Fate Forgotten); [Foe-Razer Regent](http://magiccards.info/query?q=Foe-Razer Regent); [Glade Watcher](http://magiccards.info/query?q=Glade Watcher); [Glaring Aegis](http://magiccards.info/query?q=Glaring Aegis); [Glint](http://magiccards.info/query?q=Glint); [Graceblade Artisan](http://magiccards.info/query?q=Graceblade Artisan); [Gravepurge](http://magiccards.info/query?q=Gravepurge); [Great Teacher's Decree](http://magiccards.info/query?q=Great Teacher's Decree); [Guardian Shield-Bearer](http://magiccards.info/query?q=Guardian Shield-Bearer); [Gudul Lurker](http://magiccards.info/query?q=Gudul Lurker); [Gurmag Drowner](http://magiccards.info/query?q=Gurmag Drowner); [Hand of Silumgar](http://magiccards.info/query?q=Hand of Silumgar); [Harbinger of the Hunt](http://magiccards.info/query?q=Harbinger of the Hunt); [Haven of the Spirit Dragon](http://magiccards.info/query?q=Haven of the Spirit Dragon); [Herald of Dromoka](http://magiccards.info/query?q=Herald of Dromoka); [Herdchaser Dragon](http://magiccards.info/query?q=Herdchaser Dragon); [Hidden Dragonslayer](http://magiccards.info/query?q=Hidden Dragonslayer); [Icefall Regent](http://magiccards.info/query?q=Icefall Regent); [Illusory Gains](http://magiccards.info/query?q=Illusory Gains); [Inspiring Call](http://magiccards.info/query?q=Inspiring Call); [Ire Shaman](http://magiccards.info/query?q=Ire Shaman); [Kindled Fury](http://magiccards.info/query?q=Kindled Fury); [Kolaghan Monument](http://magiccards.info/query?q=Kolaghan Monument); [Kolaghan's Command](http://magiccards.info/query?q=Kolaghan's Command); [Kolaghan Skirmisher](http://magiccards.info/query?q=Kolaghan Skirmisher); [Learn from the Past](http://magiccards.info/query?q=Learn from the Past); [Lightning Berserker](http://magiccards.info/query?q=Lightning Berserker); [Lightwalker](http://magiccards.info/query?q=Lightwalker); [Lurking Arynx](http://magiccards.info/query?q=Lurking Arynx); [Marang River Skeleton](http://magiccards.info/query?q=Marang River Skeleton); [Mind Rot](http://magiccards.info/query?q=Mind Rot); [Misthoof Kirin](http://magiccards.info/query?q=Misthoof Kirin); [Myth Realized](http://magiccards.info/query?q=Myth Realized); [Naturalize](http://magiccards.info/query?q=Naturalize); [Necromaster Dragon](http://magiccards.info/query?q=Necromaster Dragon); [Negate](http://magiccards.info/query?q=Negate); [Obscuring AEther](http://magiccards.info/query?q=Obscuring AEther); [Ojutai Exemplars](http://magiccards.info/query?q=Ojutai Exemplars); [Ojutai Monument](http://magiccards.info/query?q=Ojutai Monument); [Ojutai's Command](http://magiccards.info/query?q=Ojutai's Command); [Ojutai's Summons](http://magiccards.info/query?q=Ojutai's Summons); [Pacifism](http://magiccards.info/query?q=Pacifism); [Pinion Feast](http://magiccards.info/query?q=Pinion Feast); [Pitiless Horde](http://magiccards.info/query?q=Pitiless Horde); [Press the Advantage](http://magiccards.info/query?q=Press the Advantage); [Pristine Skywise](http://magiccards.info/query?q=Pristine Skywise); [Profound Journey](http://magiccards.info/query?q=Profound Journey); [Radiant Purge](http://magiccards.info/query?q=Radiant Purge); [Radiant Purge](http://magiccards.info/query?q=Radiant Purge); [Rending Volley](http://magiccards.info/query?q=Rending Volley); [Resupply](http://magiccards.info/query?q=Resupply); [Revealing Wind](http://magiccards.info/query?q=Revealing Wind); [Roast](http://magiccards.info/query?q=Roast); [Ruthless Deathfang](http://magiccards.info/query?q=Ruthless Deathfang); [Salt Road Ambushers](http://magiccards.info/query?q=Salt Road Ambushers); [Salt Road Quartermasters](http://magiccards.info/query?q=Salt Road Quartermasters); [Sandcrafter Mage](http://magiccards.info/query?q=Sandcrafter Mage); [Sandsteppe Scavenger](http://magiccards.info/query?q=Sandsteppe Scavenger); [Sandstorm Charger](http://magiccards.info/query?q=Sandstorm Charger); [Sarkhan's Triumph](http://magiccards.info/query?q=Sarkhan's Triumph); [Sarkhan Unbroken](http://magiccards.info/query?q=Sarkhan Unbroken); [Savage Ventmaw](http://magiccards.info/query?q=Savage Ventmaw); [Scaleguard Sentinels](http://magiccards.info/query?q=Scaleguard Sentinels); [Scion of Ugin](http://magiccards.info/query?q=Scion of Ugin); [Screamreach Brawler](http://magiccards.info/query?q=Screamreach Brawler); [Secure the Wastes](http://magiccards.info/query?q=Secure the Wastes); [Segmented Krotiq](http://magiccards.info/query?q=Segmented Krotiq); [Servant of the Scale](http://magiccards.info/query?q=Servant of the Scale); [Shaman of Forgotten Ways](http://magiccards.info/query?q=Shaman of Forgotten Ways); [Shape the Sands](http://magiccards.info/query?q=Shape the Sands); [Sheltered Aerie](http://magiccards.info/query?q=Sheltered Aerie); [Shieldhide Dragon](http://magiccards.info/query?q=Shieldhide Dragon); [Shorecrasher Elemental](http://magiccards.info/query?q=Shorecrasher Elemental); [Sidisi, Undead Vizier](http://magiccards.info/query?q=Sidisi, Undead Vizier); [Sight of the Scalelords](http://magiccards.info/query?q=Sight of the Scalelords); [Silkwrap](http://magiccards.info/query?q=Silkwrap); [Silumgar Butcher](http://magiccards.info/query?q=Silumgar Butcher); [Silumgar Monument](http://magiccards.info/query?q=Silumgar Monument); [Silumgar's Command](http://magiccards.info/query?q=Silumgar's Command); [Spidersilk Net](http://magiccards.info/query?q=Spidersilk Net); [Sprinting Warbrute](http://magiccards.info/query?q=Sprinting Warbrute); [Stampeding Elk Herd](http://magiccards.info/query?q=Stampeding Elk Herd); [Stormcrag Elemental](http://magiccards.info/query?q=Stormcrag Elemental); [Stormwing Dragon](http://magiccards.info/query?q=Stormwing Dragon); [Stratus Dancer](http://magiccards.info/query?q=Stratus Dancer); [Strongarm Monk](http://magiccards.info/query?q=Strongarm Monk); [Student of Ojutai](http://magiccards.info/query?q=Student of Ojutai); [Summit Prowler](http://magiccards.info/query?q=Summit Prowler); [Sunbringer's Touch](http://magiccards.info/query?q=Sunbringer's Touch); [Sunscorch Regent](http://magiccards.info/query?q=Sunscorch Regent); [Surge of Righteousness](http://magiccards.info/query?q=Surge of Righteousness); [Surrak, the Hunt Caller](http://magiccards.info/query?q=Surrak, the Hunt Caller); [Swift Warkite](http://magiccards.info/query?q=Swift Warkite); [Territorial Roc](http://magiccards.info/query?q=Territorial Roc); [Tormenting Voice](http://magiccards.info/query?q=Tormenting Voice); [Tread Upon](http://magiccards.info/query?q=Tread Upon); [Ultimate Price](http://magiccards.info/query?q=Ultimate Price); [Updraft Elemental](http://magiccards.info/query?q=Updraft Elemental); [Vial of Dragonfire](http://magiccards.info/query?q=Vial of Dragonfire); [Wandering Tombshell](http://magiccards.info/query?q=Wandering Tombshell); [Zurgo Bellstriker](http://magiccards.info/query?q=Zurgo Bellstriker)
 * EXO: [Cursed Flesh](http://magiccards.info/query?q=Cursed Flesh)
 * FUT: [Scourge of Kher Ridges](http://magiccards.info/query?q=Scourge of Kher Ridges)
 * GPT: [Orzhov Guildmage](http://magiccards.info/query?q=Orzhov Guildmage)
 * INV: [Angelic Shield](http://magiccards.info/query?q=Angelic Shield); [Backlash](http://magiccards.info/query?q=Backlash); [Capashen Unicorn](http://magiccards.info/query?q=Capashen Unicorn); [Cinder Shade](http://magiccards.info/query?q=Cinder Shade); [Crimson Acolyte](http://magiccards.info/query?q=Crimson Acolyte); [Crusading Knight](http://magiccards.info/query?q=Crusading Knight); [Cursed Flesh](http://magiccards.info/query?q=Cursed Flesh); [Duskwalker](http://magiccards.info/query?q=Duskwalker); [Explosive Growth](http://magiccards.info/query?q=Explosive Growth); [Firescreamer](http://magiccards.info/query?q=Firescreamer); [Galina's Knight](http://magiccards.info/query?q=Galina's Knight); [Goblin Spy](http://magiccards.info/query?q=Goblin Spy); [Llanowar Cavalry](http://magiccards.info/query?q=Llanowar Cavalry); [Llanowar Elite](http://magiccards.info/query?q=Llanowar Elite); [Llanowar Knight](http://magiccards.info/query?q=Llanowar Knight); [Marauding Knight](http://magiccards.info/query?q=Marauding Knight); [Mourning](http://magiccards.info/query?q=Mourning); [Nightscape Master](http://magiccards.info/query?q=Nightscape Master); [Pincer Spider](http://magiccards.info/query?q=Pincer Spider); [Scavenged Weaponry](http://magiccards.info/query?q=Scavenged Weaponry); [Scavenged Weaponry](http://magiccards.info/query?q=Scavenged Weaponry); [Serpentine Kavu](http://magiccards.info/query?q=Serpentine Kavu); [Stun](http://magiccards.info/query?q=Stun); [Sunscape Master](http://magiccards.info/query?q=Sunscape Master); [Trench Wurm](http://magiccards.info/query?q=Trench Wurm); [Vodalian Merchant](http://magiccards.info/query?q=Vodalian Merchant); [Yavimaya Kavu](http://magiccards.info/query?q=Yavimaya Kavu)
 * JR: [Xiahou Dun, the One-Eyed](http://magiccards.info/query?q=Xiahou Dun, the One-Eyed)
 * LEG: [The Wretched](http://magiccards.info/query?q=The Wretched)
 * MGDC: [Mardu Shadowspear](http://magiccards.info/query?q=Mardu Shadowspear); [Supplant Form](http://magiccards.info/query?q=Supplant Form)
 * MIR: [Sandstorm](http://magiccards.info/query?q=Sandstorm)
 * MMB: [Emrakul, the Aeons Torn](http://magiccards.info/query?q=Emrakul, the Aeons Torn); [Karn Liberated](http://magiccards.info/query?q=Karn Liberated); [Tarmogoyf](http://magiccards.info/query?q=Tarmogoyf)
 * MMQ: [Close Quarters](http://magiccards.info/query?q=Close Quarters); [Forced March](http://magiccards.info/query?q=Forced March)
 * MOR: [Declaration of Naught](http://magiccards.info/query?q=Declaration of Naught)
 * MRD: [Dream's Grip](http://magiccards.info/query?q=Dream's Grip); [Extraplanar Lens](http://magiccards.info/query?q=Extraplanar Lens); [Soul Foundry](http://magiccards.info/query?q=Soul Foundry); [Tel-Jilad Archers](http://magiccards.info/query?q=Tel-Jilad Archers); [Tel-Jilad Chosen](http://magiccards.info/query?q=Tel-Jilad Chosen)
 * ONS: [Gustcloak Harrier](http://magiccards.info/query?q=Gustcloak Harrier); [Gustcloak Runner](http://magiccards.info/query?q=Gustcloak Runner); [Gustcloak Skirmisher](http://magiccards.info/query?q=Gustcloak Skirmisher)
 * PLC: [Radha, Heir to Keld](http://magiccards.info/query?q=Radha, Heir to Keld)
 * PO2: [Alaborn Veteran](http://magiccards.info/query?q=Alaborn Veteran); [Apprentice Sorcerer](http://magiccards.info/query?q=Apprentice Sorcerer); [Goblin Firestarter](http://magiccards.info/query?q=Goblin Firestarter); [Norwood Priestess](http://magiccards.info/query?q=Norwood Priestess); [Steam Catapult](http://magiccards.info/query?q=Steam Catapult); [Talas Researcher](http://magiccards.info/query?q=Talas Researcher); [Temple Elder](http://magiccards.info/query?q=Temple Elder)
 * POR: [Capricious Sorcerer](http://magiccards.info/query?q=Capricious Sorcerer); [Cloud Spirit](http://magiccards.info/query?q=Cloud Spirit); [King's Assassin](http://magiccards.info/query?q=King's Assassin); [Stern Marshal](http://magiccards.info/query?q=Stern Marshal)
 * PTC: [Abhorrent Overlord](http://magiccards.info/query?q=Abhorrent Overlord); [Ajani Vengeant](http://magiccards.info/query?q=Ajani Vengeant); [Allosaurus Rider](http://magiccards.info/query?q=Allosaurus Rider); [Anthousa, Setessan Hero](http://magiccards.info/query?q=Anthousa, Setessan Hero); [Arbiter of the Ideal](http://magiccards.info/query?q=Arbiter of the Ideal); [Archdemon of Greed](http://magiccards.info/query?q=Archdemon of Greed); [Archon of the Triumvirate](http://magiccards.info/query?q=Archon of the Triumvirate); [Avatar of Discord](http://magiccards.info/query?q=Avatar of Discord); [Avatar of Hope](http://magiccards.info/query?q=Avatar of Hope); [Beast of Burden](http://magiccards.info/query?q=Beast of Burden); [Bloodlord of Vaasgoth](http://magiccards.info/query?q=Bloodlord of Vaasgoth); [Carnival Hellsteed](http://magiccards.info/query?q=Carnival Hellsteed); [Celestial Archon](http://magiccards.info/query?q=Celestial Archon); [Comet Storm](http://magiccards.info/query?q=Comet Storm); [Consuming Aberration](http://magiccards.info/query?q=Consuming Aberration); [Corpsejack Menace](http://magiccards.info/query?q=Corpsejack Menace); [Dawnbringer Charioteers](http://magiccards.info/query?q=Dawnbringer Charioteers); [Demigod of Revenge](http://magiccards.info/query?q=Demigod of Revenge); [Doomwake Giant](http://magiccards.info/query?q=Doomwake Giant); [Door of Destinies](http://magiccards.info/query?q=Door of Destinies); [Dragon Broodmother](http://magiccards.info/query?q=Dragon Broodmother); [Eater of Hope](http://magiccards.info/query?q=Eater of Hope); [Ember Swallower](http://magiccards.info/query?q=Ember Swallower); [Emrakul, the Aeons Torn](http://magiccards.info/query?q=Emrakul, the Aeons Torn); [Fathom Mage](http://magiccards.info/query?q=Fathom Mage); [Forgestoker Dragon](http://magiccards.info/query?q=Forgestoker Dragon); [Foundry Champion](http://magiccards.info/query?q=Foundry Champion); [Glissa, the Traitor](http://magiccards.info/query?q=Glissa, the Traitor); [Grove of the Guardian](http://magiccards.info/query?q=Grove of the Guardian); [Helm of Kaldra](http://magiccards.info/query?q=Helm of Kaldra); [Heroes' Bane](http://magiccards.info/query?q=Heroes' Bane); [Hero of Bladehold](http://magiccards.info/query?q=Hero of Bladehold); [Howlpack Alpha](http://magiccards.info/query?q=Howlpack Alpha); [Hypersonic Dragon](http://magiccards.info/query?q=Hypersonic Dragon); [Indulgent Tormentor](http://magiccards.info/query?q=Indulgent Tormentor); [Ink-Eyes, Servant of Oni](http://magiccards.info/query?q=Ink-Eyes, Servant of Oni); [Korlash, Heir to Blackblade](http://magiccards.info/query?q=Korlash, Heir to Blackblade); [Laquatus's Champion](http://magiccards.info/query?q=Laquatus's Champion); [Lotus Bloom](http://magiccards.info/query?q=Lotus Bloom); [Malfegor](http://magiccards.info/query?q=Malfegor); [Mayor of Avabruck](http://magiccards.info/query?q=Mayor of Avabruck); [Maze's End](http://magiccards.info/query?q=Maze's End); [Megantic Sliver](http://magiccards.info/query?q=Megantic Sliver); [Mercurial Pretender](http://magiccards.info/query?q=Mercurial Pretender); [Moonsilver Spear](http://magiccards.info/query?q=Moonsilver Spear); [Nessian Wilds Ravager](http://magiccards.info/query?q=Nessian Wilds Ravager); [Oros, the Avenger](http://magiccards.info/query?q=Oros, the Avenger); [Overbeing of Myth](http://magiccards.info/query?q=Overbeing of Myth); [Phytotitan](http://magiccards.info/query?q=Phytotitan); [Raging Kavu](http://magiccards.info/query?q=Raging Kavu); [Rampaging Baloths](http://magiccards.info/query?q=Rampaging Baloths); [Rathi Assassin](http://magiccards.info/query?q=Rathi Assassin); [Ravenous Demon](http://magiccards.info/query?q=Ravenous Demon); [Resolute Archangel](http://magiccards.info/query?q=Resolute Archangel); [Rubblehulk](http://magiccards.info/query?q=Rubblehulk); [Ryusei, the Falling Star](http://magiccards.info/query?q=Ryusei, the Falling Star); [Scourge of Fleets](http://magiccards.info/query?q=Scourge of Fleets); [Sheoldred, Whispering One](http://magiccards.info/query?q=Sheoldred, Whispering One); [Shield of Kaldra](http://magiccards.info/query?q=Shield of Kaldra); [Shipbreaker Kraken](http://magiccards.info/query?q=Shipbreaker Kraken); [Siege Dragon](http://magiccards.info/query?q=Siege Dragon); [Silent Sentinel](http://magiccards.info/query?q=Silent Sentinel); [Silent Specter](http://magiccards.info/query?q=Silent Specter); [Spawn of Thraxes](http://magiccards.info/query?q=Spawn of Thraxes); [Sun Titan](http://magiccards.info/query?q=Sun Titan); [Sword of Kaldra](http://magiccards.info/query?q=Sword of Kaldra); [Treasury Thrull](http://magiccards.info/query?q=Treasury Thrull); [Vampire Nocturnus](http://magiccards.info/query?q=Vampire Nocturnus); [Wren's Run Packmaster](http://magiccards.info/query?q=Wren's Run Packmaster); [Wurmcoil Engine](http://magiccards.info/query?q=Wurmcoil Engine); [Xathrid Gorgon](http://magiccards.info/query?q=Xathrid Gorgon)
 * PTK: [Cunning Advisor](http://magiccards.info/query?q=Cunning Advisor); [Fire Bowman](http://magiccards.info/query?q=Fire Bowman); [Lu Su, Wu Advisor](http://magiccards.info/query?q=Lu Su, Wu Advisor); [Pang Tong, 'Young Phoenix'](http://magiccards.info/query?q=Pang Tong, 'Young Phoenix'); [Shu Farmer](http://magiccards.info/query?q=Shu Farmer); [Stone Catapult](http://magiccards.info/query?q=Stone Catapult); [Wu Longbowman](http://magiccards.info/query?q=Wu Longbowman); [Xiahou Dun, the One-Eyed](http://magiccards.info/query?q=Xiahou Dun, the One-Eyed); [Xun Yu, Wei Advisor](http://magiccards.info/query?q=Xun Yu, Wei Advisor); [Zhuge Jin, Wu Strategist](http://magiccards.info/query?q=Zhuge Jin, Wu Strategist) 
 * SHM: [Intimidator Initiate](http://magiccards.info/query?q=Intimidator Initiate); [Jaws of Stone](http://magiccards.info/query?q=Jaws of Stone); [Knollspine Dragon](http://magiccards.info/query?q=Knollspine Dragon); [Wingrattle Scarecrow](http://magiccards.info/query?q=Wingrattle Scarecrow)
 * STH: [Cloud Spirit](http://magiccards.info/query?q=Cloud Spirit)
 * TMP: [Mana Severance](http://magiccards.info/query?q=Mana Severance); [Stun](http://magiccards.info/query?q=Stun)
 * TOR: [Balthor the Stout](http://magiccards.info/query?q=Balthor the Stout)
 * TSP: [Gustcloak Cavalier](http://magiccards.info/query?q=Gustcloak Cavalier); [Tivadar of Thorn](http://magiccards.info/query?q=Tivadar of Thorn)
 * USG: [Fire Ants](http://magiccards.info/query?q=Fire Ants)
 * VMA: [Gustcloak Harrier](http://magiccards.info/query?q=Gustcloak Harrier); [Norwood Priestess](http://magiccards.info/query?q=Norwood Priestess)