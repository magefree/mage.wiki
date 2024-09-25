# Release 1.4.54V3 (2024-09-25)

## Duskmourn cards, commander bans and fixes
New release contains ~116 new cards, most from Duskmourn: House of Horror with new mechanics like Impending.
Also, it includes commander bans update new cards from BLB, CLB, ACR, WHO, TMP and other sets. Improved support of Dungeon and Ring abilities.
And of course it has many fixes for abilities and cards.

## Dungeon and Ring improves
* GUI: added dungeon name hint to room's game log and choices (#12274);
* GUI: added card hints about current dungeon and room for all cards with "Venture into" abilities (#12274);
* images: fixed miss images for dungeons in command zone, game logs and choice dialogs;
* images: fixed miss dungeon image in choose dungeon dialog (#12274);
* images: added The Ring image support (#12274, #12899);

## Other fixes
* game: updated commander bans list;
* GUI, game: added card popup hints support in feedback panel (yes/no choices);
* GUI, game: improved player panel icons for better look in dark theme;
* app: improved compatibility to run client and server under any java versions like java 21 (#12768);
* connection: added error message for failed connection on wrongly configured server (#12768, #6197);

## Ability fixes
* Copied spells on stack - fixed that some targeting effects doesn't work with copied spells (example: Swan Song do not create tokens, #12883);
* Emerge - fixed that it doesn't work on full cost reduce (example: Herigast, Erupting Nullkite, #12841);
* Lose abilities - fixed that some effects was longer than end of turn (Barbed Foliage, Rebel Salvo, Fear of Falling, Smite the Deathless);
* Pain lands - improved UX with less choose dialogs (example: Cavern of Souls, Eldrazi Temple, #12661, #12871);
* Target spell abilities - fixed that it was playable in some non-playable use cases (example: Goblin Artisans);

## Card fixes
* Apex Observatory - fixed that it works on first turn only, improved support with blink effects (#12620);
* Balustrade Wurm - fixed miss protection ability;
* Bamboozle - fixed that it put cards in random order instead player defined;
* Boxing Ring - fixed that it allow to select own permanents;
* Bruna, Light of Alabaster - fixed that it can't be attached in some use cases (#12874);
* Cursed Recording - fixed that trigger is optional;
* Cynical Loner - fixed that survivor ability isn't optional;
* Devouring Hellion - improved combo support with dies triggers (#12867);
* Impostor Mech - fixed that ability isn't optional (#12840);
* Indomitable Creativity - fixed that it causes Marionette Master to trigger off the artefacts that have already been destroyed (#4207);
* Leonardo Da Vinci - fixed game error on usage (#12774);
* Party Thrasher - fixed that it allow to cast both cards instead one (#12836);
* Roshan, Hidden Magister - fixed that it affect itself;
* Tergrid's Lantern - fixed that it use wrong controller to sacrifice permanent (#12809);
* Untimely Malfunction - fixed that it works with spells, but not with abilities;
* Zenith Chronicler - fixed that it can trigger multiple times in some use cases;

# New cards
* Duskmourn: House of Horror - added 97 new cards;
* Duskmourn: House of Horror Commander:
  * Convert to Slime
  * Deluge of Doom
  * Demolisher Spawn
  * Gleeful Arsonist
  * Metamorphosis Fanatic
  * Persistent Constrictor
* Alchemy: Innistrad:
  * Forsaken Crossroads
  * Hollowhenge Wrangler
* Assassin's Creed:
  * Adrestia
  * Aveline de Grandpre
  * Roshan, Hidden Magister
  * Staff of Eden, Vault's Key
* Bloomburrow:
  * Portent of Calamity
  * Season of Weaving
  * Season of the Bold
* Doctor Who:
  * Nardole, Resourceful Cyborg
* Tempest - added 1 new cards:
  * Phyrexian Splicer
* Unfinity - added 1 new cards:
  * Strength-Testing Hammer
* Mystery Booster 2:
  * Wowzer, the Aspirational


# Release 1.4.54V2 (2024-09-09)

## Hotfix for cards and server stability
New release contains hotfixes for some newly added cards. Also it includes 3 new cards from BLB and CLB.

## Other fixes
* server: improved `/fix` chat command to correctly support idle response timeout;

## Ability fixes
* Manifest dread - fixed game freeze on card selection;
* Target cards with total mana value - fixed target selection and wrong fizzling (example: Call of the Death-Dweller, #12806, #12808);

## Card fixes
* Adewale, Breaker of Chains - fixed that it was optional;
* Baseball Bat - fixed that it trigger on any attack instead equipped only;
* Caduceus, Staff of Hermes - fixed miss ability;
* Eivor, Wolf-Kissed - fixed that it trigger on any damage instead player only;
* Gev, Scaled Scorch - fixed wrong boost effect;
* Lunar Convocation - fixed game error on usage;
* The Raven's Warning - fixed wrong trigger;

## New cards
* Bloomburrow:
  * Coiling Rebirth
  * Parting Gust
* Commander Legends: Battle for Baldur's Gate:
  * Tlincalli Hunter

Full change history available on GitHub as [commits history](https://github.com/magefree/mage/commits/)
or as [wiki page](https://github.com/magefree/mage/wiki/Release-changes)
If you find any bugs or has ideas on new features or changes then report it on [github](https://github.com/magefree/mage/issues).


# Release 1.4.54V1 (2024-09-08)

## Non-blocking GUI, ~170 new cards and other

New release contains ~170 newly implemented cards from DSK, YNEO, ACR, BLB, BLC and other new and old sets. It also include stability fixes for macOS systems, new non-blocking GUI, new dark theme, scryfall images fix and other improves.

**Warning** for server admins - if you are using custom `config.xml` then it must be manually updated with Remixed -> Reshuffled replacement. See full release notes for detailed migration instruction.

## New non-blocking GUI
- added non-blocking UI to almost all app and game dialogs;
- it allows to switch between UI dialogs and use any UI elements at any moment;
- it allows to use chat, card popup, battlefield, concede and other features while choosing (#12670);
- it allows to download images while playing (experimental feature, #4160);
- example use case: before choose a card name you want to research battlefield and other zones;

## New GUI theme
* added new dark theme named Carbon Fiber (see Preferences -> GUI theme, #12733);
* ![shot_240908_194948](https://github.com/user-attachments/assets/451c0ff2-1453-494e-ba49-85ffb0f44128)

## Other fixes
* app: fixed freezes on macOS systems in some use cases (related to #12431, #11292, #9300, #4920);
* game: update bans list from August 26th 2024 (#12739);
* game: renamed Chaos Remixed Draft to Chaos Reshuffled Draft (#12755);
* download: fixed broken images download from scryfall (#12817); 
* download: improved cancel stability and fixes that it can't stop preparing/downloading process in some use cases;
* download: added Mystery Booster 2;
* connection: added wrong connection message for wrong java versions;
* connection: auto-connect visible in main menu on startup instead app freeze;
* connection: added <ESC> button to close connection dialog;
* GUI, game: fixed wrong number of targets in stack ability for some use cases (example: cumulative upkeep, #12824);

## Ability fixes
* Attach to permanent - fixed that aura with non-legal target was able to move to battlefield and back to graveyard (303.4g, #12098);
* Attach to permanent - improved combo support with prevention and other effects (example: Unfinished Business and Shroud ability, #12098);
* Create token effects - improved combo support with copy effects and multiple tokens (#12704);

## Card fixes
* Alchemist's Talent - fixed wrong usage of class 3 effects;
* Coram, The Undertaker- fixed that it doesn't allow to play lands and instances (#12691);
* Corrosive Ooze - fixed that it does not destroy Equipment (#11766);
* Dazzling Denial - fixed miss target to counter;
* Dewdrop Cure - fixed that it return to hand instead battlefield;
* Dracoplasm - fixed wrong sacrifice;
* Empty the Laboratory - fixed wrong processing of death triggers (#12770);
* Everquill Phoenix - fixed missing target in the token;
* Keen-Eyed Curator - fixed game error on usage in deck (also fixed Gustha's Scepter, Eater of Virtue, Death-Mask Duplicant);
* Maskwood Nexus - improved combo support with modal double-faced cards (#12554, #10607);
* Nearby Planet - fixed that it doesn't appear to be able to tap for mana (#12743);
* Phyrexian Negator - reworked implementation;
* Scythe of the Wretched - fixed not working trigger (#12657);
* Sergeant at Arms - fixed that it triggers all the time instead on kicker only (#12705);
* Sontaran General - fixed that it goaded first opponent instead all (#12666);
* Stargaze - fixed wrong effect on small library;
* Teferi's Ageless Insight - improved combo support with "for each card drawn this way" effects (#12616);
* Tempt with Bunnies - fixed wrong tokens count, improved combo support in multiplayer (#12708, #12702);
* Tempt with Vengeance - fixed wrong tokens count, improved combo support in multiplayer  (#12708);
* The Fourteenth Doctor - fixed game error on usage (#12689);
* Thornvault Forager - fixed wrong mana amount;
* Unbound Flourishing - improved combo support with copy and other effects, X doubling now a triggered ability (#12597);
* Verdant Succession - improved combo support with multiple triggers (#12695);
* Warren Warleader  - fixed miss boost effect;
* Wicked Slumber - fixed game error on usage, improved choice dialog (#12665);

## Server config migration
Due Remixed -> Reshuffled renaming new config must contain follow lines (search old config by `Remixed`):
```
<tournamentType name="Booster Draft Elimination (Reshuffled)" jar="mage-tournament-boosterdraft-1.4.54.jar" className="mage.tournament.ReshuffledBoosterDraftEliminationTournament" typeName="mage.tournament.ReshuffledBoosterDraftEliminationTournamentType"/>
...
<tournamentType name="Booster Draft Swiss (Reshuffled)" jar="mage-tournament-boosterdraft-1.4.54.jar" className="mage.tournament.ReshuffledBoosterDraftSwissTournament" typeName="mage.tournament.ReshuffledBoosterDraftSwissTournamentType"/>
```

## New cards
* Duskmourn: House of Horror - added 104 new cards;
* Duskmourn: House of Horror Commander:
  * They Came from the Pipes
* Alchemy: Kamigawa
  * Boseiju Pathlighter
  * Dragonfly Pilot
  * Experimental Pilot
  * Jukai Liberator
  * Kami of Bamboo Groves
  * Swarm Saboteur
* Assassin's Creed
  * Adewale, Breaker of Chains
  * Assassin Initiate
  * Bleeding Effect
  * Caduceus, Staff of Hermes
  * Edward Kenway
  * Eivor, Wolf-Kissed
  * Mjolnir, Storm Hammer
  * The Capitoline Triad
  * Yggdrasil, Rebirth Engine
* Bloomburrow
  * Camellia, the Seedmiser
  * Fireglass Mentor
  * Gev, Scaled Scorch
  * Helga, Skittish Seer
  * Kastral, the Windcrested
  * Long River Lurker
  * Mockingbird
  * Osteomancer Adept
  * Pawpatch Recruit
  * Rottenmouth Viper
  * Season of Loss
  * Season of the Burrow
  * Starfall Invocation
  * Sugar Coat
  * Three Tree City
  * Valley Floodcaller
  * Valley Questcaller
* Bloomburrow Commander
  * Alchemist's Talent
  * Arthur, Marigold Knight
  * Bello, Bard of the Brambles
  * Gourmand's Talent
  * Hazel of the Rootbloom
  * Mr. Foxglove
  * Ms. Bumbleflower
  * Swarmyard Massacre
  * Tempt with Bunnies
  * The Odd Acorn Gang
* Doctor Who
  * River Song
* Fallout
  * Animal Friend
  * Codsworth, Handy Helper
* Foundations
  * Felidar Savior
  * Helpful Hunter
  * Prideful Parent
  * Vengeful Bloodwitch
* Jumpstart: Historic Horizons
  * Kiora, the Tide's Fury
  * Subversive Acolyte
* Mirage
  * Reflect Damage
  * Yare
* Modern Horizons 3 Commander
  * Blaster Hulk
  * Wonderscape Sage
* Murders at Karlov Manor Commander
  * Panoptic Projektor
* Tales of Middle-earth Commander
  * Courageous Resolve
* Unfinity
  * Atomwheel Acrobats
  * Six-Sided Die
* Unglued
  * Team Spirit
* Visions
  * Forbidden Ritual
* Warhammer 40,000
  * Seeker of Slaanesh
  * The Ruinous Powers

Full change history available on GitHub as [commits history](https://github.com/magefree/mage/commits/)
or as [wiki page](https://github.com/magefree/mage/wiki/Release-changes)
If you find any bugs or has ideas on new features or changes then report it on [github](https://github.com/magefree/mage/issues).