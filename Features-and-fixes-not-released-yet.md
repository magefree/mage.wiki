## New cards, sets and game modes
### Sets (Complete since last release, fully new, or partially implemented)
* [C19] Commander 2019
* [AFR] Adventure in the Forgotten Realms
* [AFC] Forgotten Realms Commander
* [MID] Innistrad: Midnight Hunt
* [MIC] Midnight Hunt Commander
* [DBL] Innistrad: Double Feature
* [VOW] Innistrad: Crimson Vow
* [VOC] Crimson Vow Commander
* [NEO] Kamigawa Neon Dynasty
* [NEC] Neon Dynasty Commander
* [SNC] Streets of New Capenna
* WIP [NCC] New Capenna Commander
* WIP [CLB] Commander Legends: Battle for Baldru's Gate
* WIP [UNF] Unglued
* WIP [Y22] Alchemy (only some of the Midnight Hunt Cards)
* WIP [40K] Warhammer 40,000
* WIP [SLD] Secret Layer Drop

### Cards
* Kjeldoran Elite Guard
* Graxiplon
* Grave Consequences
* Serene Sunset
* Wormfang Behemoth
* The Prismatic Piper
* Fracture Powerstone
* Captain's Maneuver
* Aeon Engine

## Game modes
* Feb 2022 vintage cube
* MTGO Khans Expanded Cube (#8780)

## Abilities fixes
* Abilities which count the number of attackers now trigger for the correct number (was off by one before), E.g. Ranger class, Alibou, Gallia, Augusta, Tide Skimmer, etc. (#8228)
* Fixed the interaction between effect that let you play from outside your hand and effects like Evoke so that you can use the evoke cost even if you are not the original owner of the card (#8230)
* Return to hand effects still on the stack will no longer work if their target is phased out before they resolve (#8213)
* Cascade and similar abilities that move multiple cards into the graveyard now do it sequencially so that each one causes a move to exile trigger, e.g. for Laelia the Blade Reforged (#8165)
* Fixed an issue allowing cards cast for free to use their alternative cost (#6925, #7410, #7741, #6342)
* Creatures with an ability that triggers on another creature dying now properly triggers if the creature with the ability dies at the time as the on triggering the ability (#8293)
* Exploit ability - Now properly allows the controller of the creature, rather than the owner, to draw the card (#8317)
* Foretell - Casting a card with Foretell from exile now only registers as foretelling only if it was put into exile by its Foretell ability (#8334)
* Ward - Fixed it countering the wrong ability (top of stack) (#8378)
* Reworked text generation of effects which boost P/T (#8421)
* Face down Morphed cards no longer leak information about their power and toughness (#8337)
* Kicker costs are now properly reset internally so they don't carry over between cards (#8495)
* Bestow: No longer automatically reattaches to creature that left the battlefield (#5806, #8157)
* Improved text generation for effects that allow you to damage multiple targets at once
* Scry, Menace, Fight a target, Ward, Equip - Made hint text optional to match cards 
* Changling Commanders now work properly register as all types (e.g. #8135, #7822, #8589, #7547)
* Transmute - Can no longer be done at instant speed (#8305)
* Intimidate - Added hint text
* Conspire - Reworked ability to function better
* Fixed tribal cards to look at all permanents of a specified type, not just creatures
* Changeling - Changeling tokens will not properly trigger ETB and "enters the battlefield with" effects (#8766)
* Exile card from opponents hand of a certain type - Hand is now shown even if no cards of the given type are present (#8840)
* "When you cycle {this} or it dies" effects no longer cause null pointer exceptions when on the sideboard (#8864)
* Abilities that let you pick multiple cards from a single player's graveyard now change the highlighting of cards based on which player you pick for the first choice

## Cards fixes
* Minimus Containment - Now works (#8319)
* Headonist Trove - Cards can now be cast properly (#8231)
* Kaldra Compleat - No longer exiles creature that is dealt lethal damage (#8226)
* Paladin Class - Fixed the amount it increases spell costs by (#8244)
- Obosh, the Preypiercer - Now properly doubling damage from odd mana value cards (#8257)
- Nils, Discipline Enforcer - Now properly places counters on targets during end step (#8237)
- Screeching Bat - No longer stays a 5/5 when transforming back into a bat (#8185)
- The Deck of Many Things - Fixed so that the card is chosen at random (#8254)
- Sheltered Valley - No longer triggers if you have 4+ lands, (#8265)
- Spare Dagger - Properly deals 1 damage when sacrifices (#8273)
- Calix, Destiny's Hand - -3 loyalty ability provides more information about the chosen targets (#8125)
- Maddening Hex - Now properly attaches to another opponent on each trigger (#8284)
- Clockwork Swarm - Now works properly (#8292)
- Dauthi Voidwalker - Placing counters and exiling now works reliably (#8141)
- Bold Defense - Now works if not kicked (#8294)
- Veyran, Voice of Duality - Now only triggers from your own spells (#8287)
- Vengeful Strange & Accursed Witch - Fixed issues related to rollback
- Out of Time - Creatures phased out by it did not phase in immediately if it Out of Time was flickerd (#8295)
- Kelpie Guide - Can now only untap another creature (#8291)
- Tibalt, Cosmic Impostor - +1 ability no longer triggers a Null Pointer Exception
- Strength of the Tajuru - Now gives the correct number of +1/+1 counters (#8321)
- Monk Class - Can now properly cast exiled card (#8318)
- Skeletal Scrying - Correctly lose life instead of gaining it
- Flameshot & Ignite Disorder - Corrected rule text (#8108)
- Yasharn, Implacable Earth - No longer blocks sacrificing a creature as part of a triggered ability (#8329)
- Gisa, Glorious Resurrector - Now properly returns creatures to the battlefield (#8344)
- Praetor's Grasp - Works properly if copied (#8352)
- Willbreaker - No longer continues to target a creature that was flickered (#8304)
- Opposition Agent - No longer gives you control of an opponent if that opponent is searching someone else library (#8299)
- Teysa, Envoy of Ghosts - Protection from creatures now works properly (#8285)
- Fractal Harness - Now properly attaches to the token it creates (#8376)
- Fractal Harness - No longer 4x the number of counters (#8377)
- Danse Macabre - Creatures are now properly sacrifices (#8367)
- Faceless Agent - Fixed toughness
- Treetop Bracers - Fixed null pointer exception (#8388)
- Heronblade Elite - Now correctly adds {X} mana (#8393)
- Veyran, Voice of Duality - Copying ability not working properly (#8389)
- Harvest Season - You can no longer search for any land if you have no tapped creatures (#8396)
- Restore Balance - When the lowest number of lands is 0, everyone else now correctly has to sacrifice all of their lands (#7950)
- Syr Konrad, the Grim - No longer triggers when caused to "lose all abilities" (#8401)
- Belt of Giant Strength - Cost reduction working properly (#8347)
- Yixlid Jailer - Now works properly (#8402)
- Razor Hippogriff - ETB now properly causes life gain (#8403, #8404)
- Illuminated Folio - Now properly calculates if colors are shared (#8111)
- Clone Shell - Fixed interaction with Panharmonicon (#5790)
- Niko Defies Destiny - Now properly causes life gain (#7630)
- Flame Channeler - Fixed to no longer transform from damage not caused by a spell (# #8418)
- Teferi, Who Slows the Sunset - Fixed +1 ability. It incorrectly required one of each targets, rather than up to one of each targets (#8423)
- Isareth the Awakener - Now correctly adds corpse counters
- Nihiloor - Can no longer take control of opponent's land, and the life loss/gain ability triggers under the correct circumstances (#8420)
- Virulent Wound - Fixed text
- Loyal Apprentice - No longer creatures two tokens (#8430)
- Scour the Desert - Now works (#8435)
- Stern Judge - Tap ability now functions (#8438)
- Charmbreaker Devils, Cinderheart Giant, Ghoulraiser, Haunted Fengraf, Make A Wish, and Radiant Scrollwielder - Now correctly return a random card rather than one the controller chooses (#8439)
- Sefris of the Hidden Ways - Fixed the first ability triggering multiple times per turn and also trigger when it dies (#8442)
- Ochre Jelly - Token generated now comes in with the correct number of +1/+1 counters on it (#8436)
- Metamorphic Alteration - Now copies the P/T of the correct side of a face-down card (#8456)
- Custody Battle - Fix exception (#8449)
- Mantle of the Ancients - Now correctly boosts equipped creature (#8458)
- Sludge Monster - Fixed ability which was only applying to one creature at a time (#8459)
- Gyruda, Doom of Depths - Fixed interaction with effects that exile the milled cards (#8461)
- Sword of Hours - Fixed calculation for triggered ability
- Psychic Vortex - No longer targets the land you have to sacrifice (#8460)
- Quest for Ula's Temple - Reimplemented
- Bottled Cloister - Fixed null pointer exception (#8451)
- Master of the Hunt - Fixed text
- Moonveil Regent - Fixed not drawing cards (#8479)
- War's Toll - Improved implementation
- Thalia, Heretic Cathar - Fixed to only affect opponents (#8492)
- Alpha Brawl - Fixed to correctly deal damage to other creatures (#8494)
- Arcum Dagsson - Sacrificing the creature now properly triggers any abilities (#8501)
- Open Titan - They are now playable (#8519)
- Cephalid Snitch - Correctly removes protection from black (#8520)
- Homicidal Seclusion - Now only provides lifelink to the single creature (#8505)
- Nivix Cyclops - Fixed its triggered ability to work properly
- Pillardrop Rescuer - Fixed so it can only return a creature card from the graveyard
- Laelia, Bladereforged - Fixed null pointer exception on attack (#8531)
- Bell Borca - Fixed null pointer exception (#8528)
- Oko, Thief of Crown - +1 ability correctly replaces type (#8535)
- Regna's Sanction - No longer taps your own creatures (#8514)
- Wildwood Rebirth - Can no longer return non-creature card from graveyard
- Ground Assault - Added hint for the number of lands you control
- Slate Street Ruffian & similar cards - Fixed discard ability
- Zombie Boa - Effect now works properly and informs others of color choice
- Arvinox, the Mind Flail - No longer lets you cast non-permanent spells (#8538)
- Primordial Mist - No longer allows playing of cards from anywhere (#8536)
- Bell Borca - Power calculation fixed (#8532)
- Magus of the Order - Can no longer sacrifice a green planeswalker (#8542)
- Necromantic Selection - Destroying the creatures not correctly triggers Meren of Clan Nel Toth (#8515)
* Odric, Master Tactician - Fixed a null pointer exception (#8497)
* Sefris of the Hidden Ways - No longer triggers when not in play (#8511)
* Mogg Infestation - No longer triggers ETB abilities of the sacrificed creatures when creating the Goblin tokens (#8548)
* Oracle's Insight - Improved AI handling of the card
* Blind Obedience - Enters tapped ability now works properly (#8556)
* Goblin Welder - Now causes death triggers for the artifacts sacrificed with it (#7672)
* Dermotaxi - Properly copies the card exiled (#8591)
* Thieving Sprite - Fixed incorrect behaviour when X=0 (#8601)
* Lukka, Wayward Bonder - Emblem now properly damages player
* Aegis Angel - Granting of indestructible fixes (#8617)
* Muse Vortex - Fixed not being able to cast certain spells (#8629)
* Glimpse the Cosmos - Now exiles under the correct conditions (#8624) 
* Willbreaker - Ability no longer resolves if Willbreaker removed while ability on stack (#8642)
* Void Mirror - No longer counters spells that can't be countered (#8604)
* Reinterpret - No longer counters spells that can't be countered
* Bazaar of Wonder - No longer counters spells that can't be countered
* Orcish Spy - Cards are not revealed in the correct order (#4198)
* Animate Dead - Fixed a bug causing it to generate too many triggers (#8670)
* Heart of Kiran - Implementation re-worked
* Knowledge Pool - fixed that it exile with wrong controller (#8688)
* The Wandering Emperor - Can no longer activate ability at instant speed outside your turn (#8692)
* Phyrexian Metamorph - Now correctly remains an artifact when it enters as a copy (#8679)
* Death-Mask Duplicant - Fixed null pointer exception (#8694)
* Veteran's Armaments - +1/+1 bonus now correctly lasts until end of turn (#8714)
* Soldevi Steam Beast - Fixed Regenerate cost
* Mentor's Guidance - Fixed ability not triggering on cast
* Armix, Filigree Thrasher - No longer counts all players for X
* Robber of the Rich - Now properly able to cast cards exiled even after Robber left the battlefield (#8675)
* Gift of the Woods - Fixed implementation
* Repel Intruders - Can now be cast without a target for the counter part of its ability (#8715)
* Sealock Monster - Fixed duration of effect
* Flourishing Defenses - Fixed to trigger of creatures entering the bettlefield with -1/-1 coutners (#8112)
* Tormentor's Helm - Not correctly triggers off multiple blockers
* Navigator's Compass - Ability can now be activated while casting a spell
* Gargoyle Sentinel - Fix implementation
* Ethereal Valkyrie - Cards foretold can now be properly copied (#8673)
* Waxmane Baku - Fixed ability so that target is chosen on activation not on resolution
* Triton Tactics - Now properly untaps creatures (#8708)
* Animate Dead - Fixed to not generate infinite triggers with Horobi (#7772)
* Rakdos Riteknife - Fixed blood counters not boosting correction
* Rocket Launcher - Now properly checks if you've had control of it
* Hankyu - Fixed null pointer exception
* Dollhouse of Horror - Fixed to count Constructs not Artifacts
* Hatchery Spider - Now correctly reveals the cards to everyone (#8750)
* Kaya, Ghost Assassin - Added missing foil variant
* Explosion of Riches - Actually damages opponents now (#8760)
* Legion's Initiative - Properly returns creatures to owner's control (#8761)
* Utopia Sprawl - Now correctly listed as a Common (#8167)
* Dauthi Voidwalker - No longer triggers on tokens (#8768)
* Rafiq of the Many - Fixed to grant double strike (#8769)
* Altar of the Goyf - Ability for lone attacker works properly now
* Angelic Exaltation - Ability for lone attacker works properly now
* Battlegrace Angel - Ability for lone attacker works properly now
* Sovereigns of Lost Alara - Ability for lone attacker works properly now
* All Hallow's Eve - Fixed to work (#8728)
* Aetherspouts - Now affects only players in range
* Bear Umbra - Enchanted creature is actually boosted
* Geistlight Snare - Fixed missing ability
* Gorgon Flail - Fixed missing ability
* Landscaper Colos - Fixed missing ability
* Shield of the Righteous - Fixed missing ability
* Tovolar's Packleader - Fixed missing ability
* Unscythe Killer of Kings - Fixed missing ability
* Webspinner Cuff - Fixed missing ability
* Jerren, Corrupted Bishop - Fixed to not trigger infinitely (#8787)
* Gift of Granite - Fixed buff amount
* Aquamorph Entity - Now enters the battlefield correctly (#8027)
* Weatherseed Totem - Fixed implementation
* Quicksmith Spy - Fixed to give artifact the correct ability (#8794)
* "Enters tapped unless you have two or more opponents" Lands - Fixed counting (#8796)
* Luminate Primordial - Now gives life when exiling creature (#8798)
* Liliana of the Veil - Ultimate no longer lets you select permanents not controller by target player (#8807)
* Geist-Fueled Scarecrow - Fixed interaction with Bestow (#8811)
* Syr Konrad the Grim - No longer triggers when reanimated out of a graveyard (#8812)
* Condemn - Fixed card's hint for AI
* Living Lore - Fixed death trigger
* Cryptic Gateway - Several fixed (#7022)
* Reality Spasm - Fixed so target are chosen on casting and not on resolution
* Tameshi, Reality Architect - Fixed to trigger properly (#8819)
* Press into Service - Fixed text
* Death Baron - No longer grants boost to non-Zombie, non-Skeleton creatures (#8822)
* Palliation Accord - counters renamed to palliation counters
* Hive of the Eye Tyrant - Now triggers when attacking planeswalkers (#8569)
* Gloom Surgeon - Fixed effect
* Strangling Grasp - Leaving the battlefield no longer causes a rollback (#8859)
* Gruesome Fate - Fixed text and added hint about number of creatures (#8757)
* Diabolic Revelation - Fixed behaviour for X=0 (#8533)
* Mairsil, the Pretender - Fixed sometimes not exiling (#8862)
* Jegantha, the Wellspring - WUBRG mana can no longer be used for anything (#8844)
* Dream Devourer - Now only triggers off of foretelling a card (#8876)
* Essence Sliver - Fixed who gains life when a Sliver deal damage (#8903)
* Essence Pulse - -X/-X debuff no longer updates after spell is cast (#8898)
* Strict Proctor - Now works (#8839)
* Nykthos Paragon - Ability now works (#8923)
* Oubliette - Fixed several issues (#6916)
* Hand of Emraku - Fixed alternative cost
* Component Pouch - Fixed mana calculation for highlighting spells as castable (#6702)
* Firemind Vessel - Fixed mana calculation for highlighting spells as castable (#6702)
* Guild Globe - Fixed mana calculation for highlighting spells as castable (#6702)
* Selvala, Explorer Returned - Fixed mana calculation, allowing you to begin casting a spell and activate the reveal ability (#6698)
* Rhystic Cave - Changed so that it cannot be tapped for mana using paying for a spells cost (#6702)
* Dueling Grounds - fixed text (#8915)
* Metalwork Colossus - Added hint for cost reduction amount
* Morbid Opportunist - No longer triggers on own death (#8959)
* Bloodstone Goblin - No longer triggers of opponent's kicked spells (#8974)
* Ashiok, Nightmare Muse - Can no longer cast your own cards from exile (#9871)
* Skeleton Key - Fixed equip cost (#8995)
* 

## Other
* Updates to EDH power level database
* Updates to several ban lists
* Permanent on battlefield are no longer marked as playable (happened in some instances)
* Added paper like collations to many boosters
* Fixed an issue when modal dialogs of triggered abilities could not be interacted with using the mouse in certain circumstances (#8225)
* Fixed an issue where phased out creatures could be the target of exile effects (#8286)
* Several fixed for effects to work with modal dual-faced cards (#8202, #8222, #8335, #8474, #8563, #8560, #8913)
* AI no longer targets illegal targets, and is no longer able to cast a spell with an illegal target (#5630)
* Fixed Booster collation to be more random and be independent between tables (#8179)
* Fixes to the AI for targeting triggers and targeting choices
* GUI: connection dialog box improved to freeze less
* Fixed the creation of boosters for small sets (e.g. Oath of the Gatewatch) (#8173)
* The Add Land dialog no longer shows sets which do not have basic lands (#8357)
* Legions boosters now properly contains Rares (#8361)
* Large assortment of text fixes across several abilities and cards
* Several cards have been fixed to respect range of influence, e.g. DuskmantleSeer, (#8348)
* Improved booster generation algorithm for boosters without collation to get a better distribution of colored and colorless cards (#8177)
* GUI fixes for transforming and double sided cards (#8448)
* Fixes to the wording of Exile all graveyards effects
* Fixes to the text for Fight effect
* Fixes of titles for exile windows (#8359, #8455, #8468)
* Fixed image downloader so that tokens can be filtered by sets (#8443)
* Allow partner commanders to be properly used (#8482)
* Mono Blue cube author now listed
* Several dependencies have been update (junit-jupiter, jaxb-impl, com.google.protobuf, google-oauth-client-jetty, google-oauth-client-java6, protobuf-java)
* Changed serialization from jboss to java
* Deck importer now works with modal dual-faced cards, flip cards, etc. (#7723)
* Under the hood: Fixed Abilities not copying their mana Costs, resulting in several bugs (e.g. #6671)
* Spells on stack targeting other spells on the stack now indicate their target
* GUI: Fixed the displaying of starting loyalty amount for mock cards (e.g. deck builder)
* GUI: Split cards no longer have blank text boxes in the deck editor
* GUI: Fixed rendering of multicolor split cards
* GUI: Modal selection window properly displays max number of modes
* Tokens renamed to include token in their name following rule change (#8429)
* Fixed several null pointer exceptions with related to targeting
* GUI: Random pack selector window has been resized to fit all sets (#8888)
* GUI: Alternative cost texts fixed (#8943)
* Fixes to the Star Wars set
* GUI: Bringing multiple aura's out of the graveyard at once now provides you with info about which aura you are being asked to provide a target for (#8936)
* Fixed importing of cards with ö in name (#8803)
* Large number of fixed related to tokens for several sets (#8946, #9000)