### Release 1.4.13v3 (2016-07-24)

**NEW FEATURES**

* Added MTGO Vintage Cube June 2016 to built-in cubes.
* New option to set the number of threads used to download images (1-10).

**FIXES**

* Updated Duel Commander banlist.

**CARD FIXES**

* Abu Ja'far - Fixed ability so it is not optional and regeneration is not allowed.
* Act Of Aggression - Fixed target to only be opponent's creatures
* Agonizing Demise - Fixed so regeneration is prevented.
* Alexi, Zephyr Mage - Fixed mana cost
* Arashin War Beast - Fixed so ability is not optional
* Awakening Zone - Fixed so triggered ability is optional
* Borborygmos - Fixed so only applies to combat damage to player.
* Cemetery Recruitment - Fixed that it was wrongly up to one target.
* Crosis's Charm - Fixed so does not prevent regeneration.
* Dwarven Blastminer, Uncontrolled Infestation, Encroaching Wastes - Fixed so can only applies to non-basic lands.
* Foul Tongue Shriek - Fixed so only counts attacking creatures you control.
* Infectious Curse - Fixed color identity
* Inner Struggle, Clear Shot - Fixed so the creature is the damage source
* Lost in the Woods - Fixed so effect is not optional.
* Lovisa Coldeyes - Fixed so affects all players' creatures.
* Lunge - Fixed so deals 2 damage to each target
* Mad Auntie, Baron Sengir - Fixed that the regeneration ability targeted.
* Selfless Spirit, Wharf Infiltrator, Turtleshell Changeling, Falkenrath Gorger, Inexorable Blob - Fixed subtype
* Spreading Flames - Fixed targetting issues.
* Stromkirk Condemned - Fixed so only buffs vampires you control.
* Tamiyo, Field Researcher - Fixed so +1 effect only persists until next turn.
* The Great Aurora - Fixed null pointer exception.

**Added cards (4)**

 * ARN: Support of multiple images (Army of Allah, Oubliette, Nafs Asp) 
 * CHR: [Beasts of Bogardan](http://magiccards.info/query?q=Beasts of Bogardan), Support of multiple images (Urza's Mine, Urza's Power Plant, Urza's Tower)
 * DST: [Spellbinder](http://magiccards.info/query?q=Spellbinder)
 * FEM: Support of multiple images (Dwarven Soldier, Initiates of the Ebon Hand, Necrite)
 * LEG: [Beasts of Bogardan](http://magiccards.info/query?q=Beasts of Bogardan)
 * LGN: [Infernal Caretaker](http://magiccards.info/query?q=Infernal Caretaker)

### Release 1.4.13v2 (2016-07-15)

**CARD FIXES**

* Bloodbriar - fixed so sacrifice detection is only done when this card is on the battlefield.
* Crop Sigil - Fixed that it can't be activated without both a creature and land in the graveyard.
* Dark Salvation - fixed -X/-X ability not working.
* Devils' Playground - Fixed name spelling bug.
* Distemper of the Blood - fixed so no longer draws a card
* Emrakul's Evangel - added missing Tap cost.
* Gideon, Champion of Justice - Fixed a bug that Gideon dies if its ability to make it a creature was used.
* Gisela, the Broken Blade - Fixed wrong tool tip text.
* Grave Scrabbler - fixed madness ability.
* Mirrorwing Dragon - Fixed wrong target handling.
* Spreading Flames - fixed that it wrongly targeted creatures or players.
* Stensia Banquet - fixed subtype filter.
* Stromkirk Condemned - fixed wrong collector number.
* Tamiyo, Field Researcher - Fixed that only one card was drawn from +1 ability if both target creatures did combat damage.


### Release 1.4.13v1 (2016-07-12)

**FIXES**

- Meld cards with only 1 part in play crash when checking meld trigger
- Card art for double-faced cards not downloading from MythicSpoiler.com

**CARD FIXES**

- Fortune's Favor only allowed the opponent to look at 1 card
- Alchemist's Greeting wrongly targeted creature or player instead of creature only
- Fixed Selfless Spirit card name
- Fixed Sinuous Predator card name
- Borrowed Hostility buffed all controlled creatures instead of target creature
- Succumb to Temptation was missing the Instant card type
- Spontaneous Mutation was wrongly counting only creature cards in the graveyard
- Bloodbriar: fixed so sacrificed permanent triggered ability is detected properly

### Release 1.4.13v0 (2016-07-11)

**NEW FEATURES**

* Added complete Eldrich Moon set.
* Custom Cube support loaded from a deck file.
* Battlefield row order changed. Creature towards creature.
* Minimum size for permanents on the battlefield is now adjustable in GUI preferences.
* Added filter for password games
* Rich man draft from cube.

**FIXES**

Awaken - Fixed a problem with the rule text of cards with Awaken.

**CARD FIXES**

* Angelic Skirmisher - Fixed that the ability choice caused error.
* Braids, Cabal Minion - Fixed tooltip rule text.
* Cleansing Beam - Fixed that the target creature was damaged twice.
* Curse of the Pierced Heart - Fixed that the ability triggered wrongly in the draw instead of the upkeep step.
* Din of the Fireherd - Fixed that the created token was not counted for the sacrifice effect.
* Everglades - Fixed a bug that it produced colorless instead of black mana.
* Explosive Growth - Fixed continuous effect handling.
* Faerie Tauntings - Fixed typo in card name.
* Fireblast - Fixed that a wrong text was shown for the land sacrifice. Also that the spell was wrongly marked as castable also if only one mountain was on the battlefield.
* Glimmervoid - Fixed that the condition was not implemented as an “Intervening If” clause.
* Gryff's Boon - Fixed that the target was wrongly selected during resolution.
* Icatian Javelineers - Fixed rule text generation.
* Marsh Casualties - Fixed continuous effect handling.
* Noyan Dar, Roil Shaper - Fixed so ability is a may ability.
* Prismatic Strands - Added game log message with the color chosen.
* Qasali Ambusher - Fixed possible null pointer exception.
* Reflector Mage - Fixed so the owner of Reflector Mage can play a creature of the same name as the one returned to hand.
* Savage Offensive - Fixed continuous effect handling.
* Sylvan Might - Fixed that Trample was not given to target creature.
* Thopter Squadron - Fixed last ability so it can be used.
* Willbender - Fixed that target of abilities could not be changed.
* Wild Pair - Fixed wrong card number for PLC card.
* Winter Orb - Implemented errata 2016-06-08.
* Worldheart Phoenix - Fixed that if cast from graveyard the counters were not added.

**Added cards (257)**
 * ARC: [Synod Sanctum](http://magiccards.info/query?q=Synod Sanctum)
 * CMD: [Hour of Reckoning](http://magiccards.info/query?q=Hour of Reckoning)
 * CNS: [Custodi Squire](http://magiccards.info/query?q=Custodi Squire); [Ignition Team](http://magiccards.info/query?q=Ignition Team)
 * DIS: [Brain Pry](http://magiccards.info/query?q=Brain Pry); [Psychic Possession](http://magiccards.info/query?q=Psychic Possession); [Slithering Shade](http://magiccards.info/query?q=Slithering Shade)
 * DPA: [The Rack](http://magiccards.info/query?q=The Rack)
 * EMN: [Abandon Reason](http://magiccards.info/query?q=Abandon Reason); [Abolisher of Bloodlines](http://magiccards.info/query?q=Abolisher of Bloodlines); [Abundant Maw](http://magiccards.info/query?q=Abundant Maw); [Advanced Stitchwing](http://magiccards.info/query?q=Advanced Stitchwing); [Assembled Alphas](http://magiccards.info/query?q=Assembled Alphas); [Aurora of Emrakul](http://magiccards.info/query?q=Aurora of Emrakul); [Backwoods Survivalists](http://magiccards.info/query?q=Backwoods Survivalists); [Bedlam Reveler](http://magiccards.info/query?q=Bedlam Reveler); [Blessed Alliance](http://magiccards.info/query?q=Blessed Alliance); [Blood Mist](http://magiccards.info/query?q=Blood Mist); [Bloodbriar](http://magiccards.info/query?q=Bloodbriar); [Bloodhall Priest](http://magiccards.info/query?q=Bloodhall Priest); [Bold Impaler](http://magiccards.info/query?q=Bold Impaler); [Boon of Emrakul](http://magiccards.info/query?q=Boon of Emrakul); [Borrowed Grace](http://magiccards.info/query?q=Borrowed Grace); [Borrowed Hostility](http://magiccards.info/query?q=Borrowed Hostility); [Borrowed Malevolence](http://magiccards.info/query?q=Borrowed Malevolence); [Brazen Wolves](http://magiccards.info/query?q=Brazen Wolves); [Brisela, Voice of Nightmares](http://magiccards.info/query?q=Brisela, Voice of Nightmares); [Bruna, the Fading Light](http://magiccards.info/query?q=Bruna, the Fading Light); [Campaign of Vengeance](http://magiccards.info/query?q=Campaign of Vengeance); [Cathar's Shield](http://magiccards.info/query?q=Cathar's Shield); [Cemetery Recruitment](http://magiccards.info/query?q=Cemetery Recruitment); [Certain Death](http://magiccards.info/query?q=Certain Death); [Chilling Grasp](http://magiccards.info/query?q=Chilling Grasp); [Chittering Host](http://magiccards.info/query?q=Chittering Host); [Choking Restraints](http://magiccards.info/query?q=Choking Restraints); [Clear Shot](http://magiccards.info/query?q=Clear Shot); [Coax from the Blind Eternities](http://magiccards.info/query?q=Coax from the Blind Eternities); [Collective Brutality](http://magiccards.info/query?q=Collective Brutality); [Collective Defiance](http://magiccards.info/query?q=Collective Defiance); [Collective Effort](http://magiccards.info/query?q=Collective Effort); [Conduit of Emrakul](http://magiccards.info/query?q=Conduit of Emrakul); [Conduit of Storms](http://magiccards.info/query?q=Conduit of Storms); [Contingency Plan](http://magiccards.info/query?q=Contingency Plan); [Convolute](http://magiccards.info/query?q=Convolute); [Courageous Outrider](http://magiccards.info/query?q=Courageous Outrider); [Crop Sigil](http://magiccards.info/query?q=Crop Sigil); [Crossroads Consecrator](http://magiccards.info/query?q=Crossroads Consecrator); [Cryptbreaker](http://magiccards.info/query?q=Cryptbreaker); [Cryptolith Fragment](http://magiccards.info/query?q=Cryptolith Fragment); [Cultist's Staff](http://magiccards.info/query?q=Cultist's Staff); [Curious Homunculus](http://magiccards.info/query?q=Curious Homunculus); [Dark Salvation](http://magiccards.info/query?q=Dark Salvation); [Dawn Gryff](http://magiccards.info/query?q=Dawn Gryff); [Decimator of the Provinces](http://magiccards.info/query?q=Decimator of the Provinces); [Deploy the Gatewatch](http://magiccards.info/query?q=Deploy the Gatewatch); [Deranged Whelp](http://magiccards.info/query?q=Deranged Whelp); [Desperate Sentry](http://magiccards.info/query?q=Desperate Sentry); [Displace](http://magiccards.info/query?q=Displace); [Distended Mindbender](http://magiccards.info/query?q=Distended Mindbender); [Docent of Perfection](http://magiccards.info/query?q=Docent of Perfection); [Drag Under](http://magiccards.info/query?q=Drag Under); [Drogskol Shieldmate](http://magiccards.info/query?q=Drogskol Shieldmate); [Dronepack Kindred](http://magiccards.info/query?q=Dronepack Kindred); [Drownyard Behemoth](http://magiccards.info/query?q=Drownyard Behemoth); [Dusk Feaster](http://magiccards.info/query?q=Dusk Feaster); [Elder Deep-Fiend](http://magiccards.info/query?q=Elder Deep-Fiend); [Eldritch Evolution](http://magiccards.info/query?q=Eldritch Evolution); [Emrakul, the Promised End](http://magiccards.info/query?q=Emrakul, the Promised End); [Emrakul's Evangel](http://magiccards.info/query?q=Emrakul's Evangel); [Emrakul's Influence](http://magiccards.info/query?q=Emrakul's Influence); [Enlightened Maniac](http://magiccards.info/query?q=Enlightened Maniac); [Erupting Dreadwolf](http://magiccards.info/query?q=Erupting Dreadwolf); [Eternal Scourge](http://magiccards.info/query?q=Eternal Scourge); [Extricator of Flesh](http://magiccards.info/query?q=Extricator of Flesh); [Extricator of Sin](http://magiccards.info/query?q=Extricator of Sin); [Exultant Cultist](http://magiccards.info/query?q=Exultant Cultist); [Faith Unbroken](http://magiccards.info/query?q=Faith Unbroken); [Faithbearer Paladin](http://magiccards.info/query?q=Faithbearer Paladin); [Falkenrath Reaver](http://magiccards.info/query?q=Falkenrath Reaver); [Fibrous Entangler](http://magiccards.info/query?q=Fibrous Entangler); [Field Creeper](http://magiccards.info/query?q=Field Creeper); [Fiend Binder](http://magiccards.info/query?q=Fiend Binder); [Final Iteration](http://magiccards.info/query?q=Final Iteration); [Fogwalker](http://magiccards.info/query?q=Fogwalker); [Fortune's Favor](http://magiccards.info/query?q=Fortune's Favor); [Foul Emissary](http://magiccards.info/query?q=Foul Emissary); [Furyblade Vampire](http://magiccards.info/query?q=Furyblade Vampire); [Galvanic Bombardment](http://magiccards.info/query?q=Galvanic Bombardment); [Gavony Unhallowed](http://magiccards.info/query?q=Gavony Unhallowed); [Geier Reach Sanitarium](http://magiccards.info/query?q=Geier Reach Sanitarium); [Geist-Fueled Scarecrow](http://magiccards.info/query?q=Geist-Fueled Scarecrow); [Geist of the Archives](http://magiccards.info/query?q=Geist of the Archives); [Geist of the Lonely Vigil](http://magiccards.info/query?q=Geist of the Lonely Vigil); [Gisa and Geralf](http://magiccards.info/query?q=Gisa and Geralf); [Gisela, the Broken Blade](http://magiccards.info/query?q=Gisela, the Broken Blade); [Give No Ground](http://magiccards.info/query?q=Give No Ground); [Gnarlwood Dryad](http://magiccards.info/query?q=Gnarlwood Dryad); [Graf Harvest](http://magiccards.info/query?q=Graf Harvest); [Graf Rats](http://magiccards.info/query?q=Graf Rats); [Grapple with the Past](http://magiccards.info/query?q=Grapple with the Past); [Grim Flayer](http://magiccards.info/query?q=Grim Flayer); [Grisly Anglerfish](http://magiccards.info/query?q=Grisly Anglerfish); [Grizzled Angler](http://magiccards.info/query?q=Grizzled Angler); [Guardian of Pilgrims](http://magiccards.info/query?q=Guardian of Pilgrims); [Hamlet Captain](http://magiccards.info/query?q=Hamlet Captain); [Hanweir Battlements](http://magiccards.info/query?q=Hanweir Battlements); [Hanweir Garrison](http://magiccards.info/query?q=Hanweir Garrison); [Hanweir, the Writhing Township](http://magiccards.info/query?q=Hanweir, the Writhing Township); [Harmless Offering](http://magiccards.info/query?q=Harmless Offering); [Haunted Dead](http://magiccards.info/query?q=Haunted Dead); [Heron's Grace Champion](http://magiccards.info/query?q=Heron's Grace Champion); [Howling Chorus](http://magiccards.info/query?q=Howling Chorus); [Identity Thief](http://magiccards.info/query?q=Identity Thief); [Impetuous Devils](http://magiccards.info/query?q=Impetuous Devils); [Imprisoned in the Moon](http://magiccards.info/query?q=Imprisoned in the Moon); [Incendiary Flow](http://magiccards.info/query?q=Incendiary Flow); [Ingenious Skaab](http://magiccards.info/query?q=Ingenious Skaab); [Insatiable Gorgers](http://magiccards.info/query?q=Insatiable Gorgers); [Ironclad Slayer](http://magiccards.info/query?q=Ironclad Slayer); [Ironwright's Cleansing](http://magiccards.info/query?q=Ironwright's Cleansing); [Ishkanah, Grafwidow](http://magiccards.info/query?q=Ishkanah, Grafwidow); [It of the Horrid Swarm](http://magiccards.info/query?q=It of the Horrid Swarm); [It That Rides as One](http://magiccards.info/query?q=It That Rides as One); [Kessig Prowler](http://magiccards.info/query?q=Kessig Prowler); [Laboratory Brute](http://magiccards.info/query?q=Laboratory Brute); [Lashweed Lurker](http://magiccards.info/query?q=Lashweed Lurker); [Liliana, the Last Hope](http://magiccards.info/query?q=Liliana, the Last Hope); [Liliana's Elite](http://magiccards.info/query?q=Liliana's Elite); [Lone Rider](http://magiccards.info/query?q=Lone Rider); [Long Road Home](http://magiccards.info/query?q=Long Road Home); [Lunar Force](http://magiccards.info/query?q=Lunar Force); [Lunarch Mantle](http://magiccards.info/query?q=Lunarch Mantle); [Lupine Prototype](http://magiccards.info/query?q=Lupine Prototype); [Make Mischief](http://magiccards.info/query?q=Make Mischief); [Markov Crusader](http://magiccards.info/query?q=Markov Crusader); [Mausoleum Wanderer](http://magiccards.info/query?q=Mausoleum Wanderer); [Mercurial Geists](http://magiccards.info/query?q=Mercurial Geists); [Midnight Scavengers](http://magiccards.info/query?q=Midnight Scavengers); [Mind's Dilation](http://magiccards.info/query?q=Mind's Dilation); [Mirrorwing Dragon](http://magiccards.info/query?q=Mirrorwing Dragon); [Mockery of Nature](http://magiccards.info/query?q=Mockery of Nature); [Mournwillow](http://magiccards.info/query?q=Mournwillow); [Murder](http://magiccards.info/query?q=Murder); [Nahiri's Wrath](http://magiccards.info/query?q=Nahiri's Wrath); [Nebelgast Herald](http://magiccards.info/query?q=Nebelgast Herald); [Nephalia Academy](http://magiccards.info/query?q=Nephalia Academy); [Niblis of Frost](http://magiccards.info/query?q=Niblis of Frost); [Noose Constrictor](http://magiccards.info/query?q=Noose Constrictor); [Noosegraf Mob](http://magiccards.info/query?q=Noosegraf Mob); [Oath of Liliana](http://magiccards.info/query?q=Oath of Liliana); [Olivia's Dragoon](http://magiccards.info/query?q=Olivia's Dragoon); [Otherworldly Outburst](http://magiccards.info/query?q=Otherworldly Outburst); [Peace of Mind](http://magiccards.info/query?q=Peace of Mind); [Permeating Mass](http://magiccards.info/query?q=Permeating Mass); [Prey Upon](http://magiccards.info/query?q=Prey Upon); [Primal Druid](http://magiccards.info/query?q=Primal Druid); [Prophetic Ravings](http://magiccards.info/query?q=Prophetic Ravings); [Providence](http://magiccards.info/query?q=Providence); [Prying Questions](http://magiccards.info/query?q=Prying Questions); [Repel the Abominable](http://magiccards.info/query?q=Repel the Abominable); [Ride Down](http://magiccards.info/query?q=Ride Down); [Rise from the Grave](http://magiccards.info/query?q=Rise from the Grave); [Ruthless Disposal](http://magiccards.info/query?q=Ruthless Disposal); [Sanctifier of Souls](http://magiccards.info/query?q=Sanctifier of Souls); [Savage Alliance](http://magiccards.info/query?q=Savage Alliance); [Scour the Laboratory](http://magiccards.info/query?q=Scour the Laboratory); [Selfless Spirit](http://magiccards.info/query?q=Selfless Spirit); [Shreds of Sanity](http://magiccards.info/query?q=Shreds of Sanity); [Shrill Howler](http://magiccards.info/query?q=Shrill Howler); [Sigarda's Aid](http://magiccards.info/query?q=Sigarda's Aid); [Sigardian Priest](http://magiccards.info/query?q=Sigardian Priest); [Sinous Predator](http://magiccards.info/query?q=Sinous Predator); [Skirsdag Supplicant](http://magiccards.info/query?q=Skirsdag Supplicant); [Slayer's Cleaver](http://magiccards.info/query?q=Slayer's Cleaver); [Smoldering Werewolf](http://magiccards.info/query?q=Smoldering Werewolf); [Somberwald Stag](http://magiccards.info/query?q=Somberwald Stag); [Soul Separator](http://magiccards.info/query?q=Soul Separator); [Spectral Reserves](http://magiccards.info/query?q=Spectral Reserves); [Spell Queller](http://magiccards.info/query?q=Spell Queller); [Spirit of the Hunt](http://magiccards.info/query?q=Spirit of the Hunt); [Splendid Reclamation](http://magiccards.info/query?q=Splendid Reclamation); [Spontaneous Mutation](http://magiccards.info/query?q=Spontaneous Mutation); [Spreading Flames](http://magiccards.info/query?q=Spreading Flames); [Springsage Ritual](http://magiccards.info/query?q=Springsage Ritual); [Steadfast Cathar](http://magiccards.info/query?q=Steadfast Cathar); [Stensia Banquet](http://magiccards.info/query?q=Stensia Banquet); [Stensia Innkeeper](http://magiccards.info/query?q=Stensia Innkeeper); [Stitcher's Graft](http://magiccards.info/query?q=Stitcher's Graft); [Strange Augmentation](http://magiccards.info/query?q=Strange Augmentation); [Stromkirk Condemned](http://magiccards.info/query?q=Stromkirk Condemned); [Stromkirk Occultist](http://magiccards.info/query?q=Stromkirk Occultist); [Subjugator Angel](http://magiccards.info/query?q=Subjugator Angel); [Succumb to Temptation](http://magiccards.info/query?q=Succumb to Temptation); [Summary Dismissal](http://magiccards.info/query?q=Summary Dismissal); [Swift Spinner](http://magiccards.info/query?q=Swift Spinner); [Take Inventory](http://magiccards.info/query?q=Take Inventory); [Tamiyo, Field Researcher](http://magiccards.info/query?q=Tamiyo, Field Researcher); [Tangleclaw Werewolf](http://magiccards.info/query?q=Tangleclaw Werewolf); [Tattered Haunter](http://magiccards.info/query?q=Tattered Haunter); [Terrarion](http://magiccards.info/query?q=Terrarion); [Thalia, Heretic Cathar](http://magiccards.info/query?q=Thalia, Heretic Cathar); [Thalia's Lancers](http://magiccards.info/query?q=Thalia's Lancers); [Thermo-Alchemist](http://magiccards.info/query?q=Thermo-Alchemist); [Thirsting Axe](http://magiccards.info/query?q=Thirsting Axe); [Thraben Foulbloods](http://magiccards.info/query?q=Thraben Foulbloods); [Thraben Standard Bearer](http://magiccards.info/query?q=Thraben Standard Bearer); [Tree of Perdition](http://magiccards.info/query?q=Tree of Perdition); [Turn Aside](http://magiccards.info/query?q=Turn Aside); [Ulrich of the Krallenhorde](http://magiccards.info/query?q=Ulrich of the Krallenhorde); [Ulrich, Uncontested Alpha](http://magiccards.info/query?q=Ulrich, Uncontested Alpha); [Ulvenwald Abomination](http://magiccards.info/query?q=Ulvenwald Abomination); [Ulvenwald Captive](http://magiccards.info/query?q=Ulvenwald Captive); [Ulvenwald Observer](http://magiccards.info/query?q=Ulvenwald Observer); [Unsubstantiate](http://magiccards.info/query?q=Unsubstantiate); [Vampire Cutthroat](http://magiccards.info/query?q=Vampire Cutthroat); [Vexing Scuttler](http://magiccards.info/query?q=Vexing Scuttler); [Vildin-Pack Outcast](http://magiccards.info/query?q=Vildin-Pack Outcast); [Voldaren Pariah](http://magiccards.info/query?q=Voldaren Pariah); [Voracious Reader](http://magiccards.info/query?q=Voracious Reader); [Wailing Ghoul](http://magiccards.info/query?q=Wailing Ghoul); [Waxing Moon](http://magiccards.info/query?q=Waxing Moon); [Weaver of Lightning](http://magiccards.info/query?q=Weaver of Lightning); [Weirded Vampire](http://magiccards.info/query?q=Weirded Vampire); [Wharf Infiltrator](http://magiccards.info/query?q=Wharf Infiltrator); [Whispers of Emrakul](http://magiccards.info/query?q=Whispers of Emrakul); [Wolfkin Bond](http://magiccards.info/query?q=Wolfkin Bond); [Woodcutter's Grit](http://magiccards.info/query?q=Woodcutter's Grit); [Woodland Patrol](http://magiccards.info/query?q=Woodland Patrol); [Wretched Gryff](http://magiccards.info/query?q=Wretched Gryff)
 * FNMP: [Crumbling Vestige](http://magiccards.info/query?q=Crumbling Vestige)
 * GPT: [Earth Surge](http://magiccards.info/query?q=Earth Surge); [Gruul Scrapper](http://magiccards.info/query?q=Gruul Scrapper)
 * HOP: [Serum Tank](http://magiccards.info/query?q=Serum Tank)
 * LRW: [Faerie Tauntings](http://magiccards.info/query?q=Faerie Tauntings); [Heal the Scars](http://magiccards.info/query?q=Heal the Scars); [Hunter of Eyeblights](http://magiccards.info/query?q=Hunter of Eyeblights)
 * MBP: [Thalia, Heretical Cathar](http://magiccards.info/query?q=Thalia, Heretical Cathar)
 * MLP: [Identity Thief](http://magiccards.info/query?q=Identity Thief)
 * MRD: [Serum Tank](http://magiccards.info/query?q=Serum Tank); [Synod Sanctum](http://magiccards.info/query?q=Synod Sanctum)
 * ODY: [Liquid Fire](http://magiccards.info/query?q=Liquid Fire); [Seize the Day](http://magiccards.info/query?q=Seize the Day)
 * RAV: [Boros Fury-Shield](http://magiccards.info/query?q=Boros Fury-Shield); [Brightflame](http://magiccards.info/query?q=Brightflame); [Light of Sanction](http://magiccards.info/query?q=Light of Sanction); [Woodwraith Strangler](http://magiccards.info/query?q=Woodwraith Strangler)
 * TOR: [Insidious Dreams](http://magiccards.info/query?q=Insidious Dreams)
 * TSP: [Nightshade Assassin](http://magiccards.info/query?q=Nightshade Assassin)
 * WTH: [Debt of Loyalty](http://magiccards.info/query?q=Debt of Loyalty)
