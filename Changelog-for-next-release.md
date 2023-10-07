Keeping a changelog since last version [1.4.52-V5-beta9](https://github.com/magefree/mage/releases/tag/1.4.52-V5-beta9), up to commit [a9fc](https://github.com/magefree/mage/commit/a9fce4b05e3794c85ee7a85e7c87f61eb8fc77a8):

***
**New Cards** [Scryfall view](https://scryfall.com/search?q=%21%22CourtOfLocthwain%22or%21%22LiberatedLivestock%22or%21%22GallifreyStands%22or%21%22IntoTheTimeVortex%22or%21%22AstridPeth%22or%21%22JennyFlint%22or%21%22MadameVastra%22or%21%22HeavenSent%22or%21%22BanishToAnotherUniverse%22or%21%22CrisisOfConscience%22or%21%22CybermanPatrol%22or%21%22CybermenSquadron%22or%21%22DalekSquadron%22or%21%22DalekDrone%22or%21%22Delete%22or%21%22DecayingTimeLoop%22or%21%22JennyGeneratedAnomaly%22or%21%22GhaltaStampedeTyrant%22)

- [WOC] [Court of Lochtwain](https://scryfall.com/card/woc/23/court-of-locthwain). [#10973](https://github.com/magefree/mage/pull/10973)
- [WOC] [Liberated Livestock](https://scryfall.com/card/woc/5/liberated-livestock). [#11196](https://github.com/magefree/mage/pull/11196)
- [WHO] [Gallifrey Stands](https://scryfall.com/card/who/132/gallifrey-stands). [9cc0](https://github.com/magefree/mage/commit/9cc0a8a9c24bede2b8d699189e5b21130fc943fd)
- [WHO] [Into the Time Vortex](https://scryfall.com/card/who/88/into-the-time-vortex). [#11264](https://github.com/magefree/mage/pull/11264)
- [WHO] [Astrid Peth](https://scryfall.com/card/who/11/astrid-peth). [#11265](https://github.com/magefree/mage/pull/11265)
- [WHO] [Jenny Flint](https://scryfall.com/card/who/136/jenny-flint). [#11265](https://github.com/magefree/mage/pull/11265)
- [WHO] [Madame Vastra](https://scryfall.com/card/who/142/madame-vastra). [#11265](https://github.com/magefree/mage/pull/11265)
- [WHO] [Heaven Sent](https://scryfall.com/card/who/134/heaven-sent). [#11266](https://github.com/magefree/mage/pull/11266)
- [WHO] [Banish to Another Universe](https://scryfall.com/card/who/13/banish-to-another-universe). [#11272](https://github.com/magefree/mage/pull/11272)
- [WHO] [Crisis of Conscience](https://scryfall.com/card/who/17/crisis-of-conscience). [#11272](https://github.com/magefree/mage/pull/11272)
- [WHO] [Cyberman Patrol](https://scryfall.com/card/who/174/cyberman-patrol). [#11272](https://github.com/magefree/mage/pull/11272)
- [WHO] [Cybermen Squadron](https://scryfall.com/card/who/176/cybermen-squadron). [#11272](https://github.com/magefree/mage/pull/11272)
- [WHO] [Dalek Squadron](https://scryfall.com/card/who/65/dalek-squadron). [#11272](https://github.com/magefree/mage/pull/11272)
- [WHO] [Dalek Drone](https://scryfall.com/card/who/64/dalek-drone). [#11273](https://github.com/magefree/mage/pull/11273)
- [WHO] [Delete](https://scryfall.com/card/who/81/delete). [#11273](https://github.com/magefree/mage/pull/11273)
- [WHO] [Decaying Time Loop](https://scryfall.com/card/who/80/decaying-time-loop). [#11273](https://github.com/magefree/mage/pull/11273)
- [WHO] [Jenny, Generated Anomaly](https://scryfall.com/card/who/137/jenny-generated-anomaly). [#11273](https://github.com/magefree/mage/pull/11273)
- [LCI] [Ghalta, Stampede Tyrant](https://scryfall.com/card/lci/185/ghalta-stampede-tyrant). [#11270](https://github.com/magefree/mage/pull/11270)

***
**Major Rework**
- Morph has been reworked. The ability to cast facedown from hand using Morph or Megamorph should now involve a lot less workarounds and weirdness. [#11178](https://github.com/magefree/mage/pull/11178)
- Effects that modify what is allowed to be cast/play have been reworked. The main noticeable change is that when two of them allow a card to be cast/play, the game will ask for which effect to use. [#11114](https://github.com/magefree/mage/pull/11114).

***
**Client improvements**
- Add notification (tray) message that a match has started. [2ec5](https://github.com/magefree/mage/commit/2ec532b1573418e943e7b962c043078b2c017b26)
- Game Timer should be easier to read when going low on time [4883](https://github.com/magefree/mage/commit/4883679cc7ab741afad51d675a9da304f14f4bfa)

***
**Fixes**
- Fix [Memory Crystal](https://scryfall.com/card/exo/134/memory-crystal), it was not symmetrical. [c2d2](https://github.com/magefree/mage/commit/c2d2088026f2d5913253dcf0e038b0adf3ddbc28)
- Fix [Shadow Prophecy](https://scryfall.com/card/dmu/105/shadow-prophecy) not allowing to choose less than 2 cards. [4d53](https://github.com/magefree/mage/commit/4d53ee0ea590d443e6daac9c9812a439489f9daa)
- Fix the "must target if able" effects like [Standard Bearer](https://scryfall.com/card/apc/18/standard-bearer) bad interaction with multi mode spells. [9d1a](https://github.com/magefree/mage/commit/9d1ad256a5edfe7fe1ebfe2aeb4aed702d24a4f4)
- Fix [Terraformer](https://scryfall.com/card/rav/70/terraformer) not working. [#11255](https://github.com/magefree/mage/pull/11255)
- Fix [Disorder in the Court]() returning the exiled permanents now instead of at end of turn. [bc9c](https://github.com/magefree/mage/commit/bc9cb7d24eca1e76575abb503d95ac3ce8961f58) [a516](https://github.com/magefree/mage/commit/a51610589999560ba32dba7bbee9106ee30d2395)

***
**Custom Magic**
- New custom options to override starting life total and/or starting hand size in game/tournament settings. [#11259](https://github.com/magefree/mage/pull/11259)

***
**Miscellaneous**
- Ongoing effort on card text & remainder texts. [2b53](https://github.com/magefree/mage/commit/2b53ff989559cf73571f77e82fff41132a948c9e) [718f](https://github.com/magefree/mage/commit/718fd80f5d2f1b60f566ec3399990f2ea9582bc0) [d9ca](https://github.com/magefree/mage/commit/d9ca387fadc3909dff1e63eae8fa69ab58ddc17d) [708e](https://github.com/magefree/mage/commit/708ec9b8e90209d1a69190ea16c31176897c8d88) [df23](https://github.com/magefree/mage/commit/df230654c6393b03abeb050615c960abe6e58887) [c8e2](https://github.com/magefree/mage/commit/c8e2282a7914448c6765a5f167460323913e7c6f)
- Update alternative printing & reprints for [LTR](https://github.com/magefree/mage/commit/88213e2c2bfedbe6ebb7cd9fb67d750bbe3a0813), [LTC](https://github.com/magefree/mage/commit/e87c27ff52c232080c0d1f00859efef9bac718e6), [WOC](https://github.com/magefree/mage/commit/53986a68fa9ed34ee34da6f63f9b03070ab34d36), [LCI](https://github.com/magefree/mage/commit/94e424ac67087fb3e30cf3ee734872011f926aa8), [LCC](https://github.com/magefree/mage/commit/0753f820bc9d26afac39615ea8671a0ad07e2603) and [WHO](https://github.com/magefree/mage/commit/075673aa69ad5088cf20305a360aeb72462d839b).
- Buffer Time dropdown now has 1/2/3s as choices [cad5](https://github.com/magefree/mage/commit/cad560c01606dcfa477fa26f4452a9810c4ddddb)
- AI difficulty settings is now 2 by default (from 6) [0baf](https://github.com/magefree/mage/commit/0baf89cb0d2fbc5e4c5144603078f1ad56664306)
- Code Refactor & Cleanup [78b5](https://github.com/magefree/mage/commit/78b5b8bdefe70dd37616cacd2e2dfa8e3d89b8d6) [2d24](https://github.com/magefree/mage/commit/2d24f067f3b2bc50f06b2dffd5016ebd5f19a922) [4273](https://github.com/magefree/mage/commit/4273d3b5ba29f6ccc4664344f25d4bd72d82c304) [ba13](https://github.com/magefree/mage/commit/ba135abc78adfec8423687ef78057c8a5f93b959) 
- Refactor together the effects preventing triggers (e.g. Torpor Orb) [bfbd](https://github.com/magefree/mage/commit/bfbdf6b10391270774e029dd7c226bfc1d922d93)
- Refactor together some effects exiling permanents and returning them end of turn [#11251](https://github.com/magefree/mage/pull/11251)
- Add hints to various cards. [c1b9](https://github.com/magefree/mage/commit/c1b9398785fb7837bdd81bb2795a9a075aca3256)
- Rebound no longer ask if you want to cast the spell twice [#11261](https://github.com/magefree/mage/pull/11261)
- Add tests (failing) relative to blinking permanents that had etb abilities suppressed not triggering them on re-entry. [c705](https://github.com/magefree/mage/commit/c7057598fe0ea7049f1deda427f42b5780ac28b9)

***
Thanks to JayDi85, xenohedron, theelk801, ssk97, Susucre, chesse20, PurpleCrowbar, Codermann63, [add more] for their contributions to this release.

***
Previous changelogs, starting from Sept 2023:
- [1.4.52‐V5‐beta8](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V5%E2%80%90beta8)
- [1.4.52‐V5‐beta9](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V5%E2%80%90beta9)