### Release 1.4.22v0 (2017-03-11)

**NEW FEATURES**

* Added complete MM3 spoiler.***
* Add Canadian Highlander Deck/Game implementation.  Also implements the double-mulligan-on-6,5,4,3,2,1 rule.
* Add client-side user ignore list
* Allow color restriction + updates to edh power in EDH Power Level
* Allow lands with AnyColorManaAbility to have automatic payments done
* Allow limiting a colour in edh
* Added MTGO modern cube 2017

**FIXES**

* Limit deck to 1000 cards to prevent server abusing.
* Limit messages to 500 characters to prevent server abusing.
* Phyrexian mana now correctly a payment choice.
* Extra check to verify a player is in game.
* Fix CMC for flashbacked cards.
* Fixed a bug of delve ability.
* Fix target defender cases that don't target.
* Fixed a bug that fizzling spell copies let also wrongly fizzle the original spell on the stack the copy was made from.

**CARD FIXES**

* Fix Ashling's Prerogative effects were not correctly copied.
* Fix Dack Fayden Emblem.
* Fix Everflame Eidolon when it's an aura. 
* Fix Ichorid to set notTarget flag.
* Fix Omniscience effect for colorless mana.
* Fix Unified Will text
* Fix {Q} and Thousand year elixir. 
* Fixed Bloodbond March
* Fixed Canopy Cover - FIxed possible NPE
* Fixed Chandra, Torch Of Defiance 
* Fixed Declaration in Stone - Fixed that the target permanent was not exiled 
* Fixed Ephara, God of the Polis.
* Fixed Essence Flux
* Fixed Goblin King
* Fixed Gonti's Machinations 
* Fixed Grasp of Fate.  It will now return exiled permanents if it leaves the battlefield.
* Fixed Gratuitous Violence - FIxed that if the damage of a creature with lifelink was doubeled only the non doubled amount was added to life.
* Fixed Island of Wak Wak.
* Fixed Nacatl War-Pride
* Fixed Phyrexian Tyranny
* Fixed Possibility Storm.
* Fixed Selvala, Heart of the Wilds.
* Fixed Shining Shoal will now work with spells.  (More work on this needs to be done)
* Fixed Silvergill Douser - Fixed counting of Merfolk and Faeries to wrongly not taking tribal non creature permanets into account.
* Fixed Spellskite dealing with a targeted source spell/ability that has multiple targets.
* Fixed Stone Haven Outfitter
* Fixed Sunforger - Fixed activated unattach ability.
* Fixed Uba Mask.
* Fixed an issue with copy of a copy, i.e. Stunt Double copying Dimir Doppleganger and Lazav, Dimir Mastermind
* Fixed crewing staying if the object changed zones.
* Fixed type on Solemn Recruit

**Added cards (37)** 

* Aura Extraction
* Auratouched Mage
* Battlefield Scrounger
* Blanket of Night
* Bloodbond March
* Buoyancy
* Clutch of Undeath
* Coalhauler Swine
* Death Spark
* Death Watch
* Fledgling Osprey
* Flowstone Thopter
* Furious Assault
* Ghost Hounds
* Hivestone
* Intimidation
* Land Equilibrium
* Menacing Ogre
* Mistform Ultimus
* Morale
* Muraganda Petroglyphs
* New Frontiers
* Noble Stand
* Overabundance
* Parallax Nexus
* Phyrexian Purge
* Planar Void
* Powerstone Minefield
* Rasputin Dreamweaver
* Scythe Specter
* Soul Barrier
* Spirit Shackle
* Stronghold Machinist
* Trade Secrets
* Venomspout Brackus
* Wall of Lava
* Wall of Opposition