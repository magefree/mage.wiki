# Features and fixes not released yet

Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## NEW FEATURES
* 247 new cards from War of the Spark
* 13 new cards from old sets

### Cards

* Improved connects and disconnects processing:
 * fixed app freeze on broken server;
 * fixed app freeze on cancel button clicks;
 * fixed wrong still connected dialogs on app close or connect;
 * fixed missing wrong versions message;
 * improved error logs and messages;
 * fixed wrong server reconnect on multiple apps runs (#5495); 

### User interface (UI)
* Fixed that cards from Masterpiece Series don't draw selectable frames (#5505);
* Added support to import deck without card amount numbers (txt-format and clipboard);
* Added import xmage and mtgo draft logs as decks in deck editor (#5711);
* Fixed non closable card popup hints, fixed memory leaks (#4983, #2803);
* Fixed infinite popup messages about illegal action while skip button activated (#4685);
* Fixed that it possible to auto-submit 40 cards deck instead 60 in constructed formats (#5579);

* UI: improved hotkeys:
  * Added CTRL/SHIFT/ALT supports for hotkeys (#2042);
  * Added F12 hotkey to go in or out from game chat (can be changed in preferences);
  * Added support for characters keys (no more skip hits in chat or search windows while typing, #4676);
  * Fixed that user can activate skip button in choose dialogs;
  * Fixed that mouse clicks outside from chat fields can't reset the focus;
![shot_190406_072611](https://user-images.githubusercontent.com/8344157/55664425-69567080-583e-11e9-8944-a2f242c82125.png)
![shot_190406_074752](https://user-images.githubusercontent.com/8344157/55664563-f6022e00-5840-11e9-9592-412797000191.png)


* Rich man mode
 * Increased rich man draft time limits from 75->25 to 70->40 (#5672); 
 * Fixed non random packs in rich man mode (#5672);
 * Added save/load packs list in random/rich man mode (#5672);
 * Fixed empty packs pool by default in random/rich men mode;

### Images

### Deck editor

### Gameplay


### Other

## FIXES ----------------------------

### User interface (UI)
* Look at card abilities -- improved dialog (now it's shown that card have extra abilities to call on "no" button);
* Fixed that sideboarding load side cards without user's sorting;
* Fixed that server messages and tables list is not refresh after re-connect (#4194);
* Fixed client crush on old systems without JavaFX supports like MacOS 10.9;

### Images

### Deck editor

### Viewer

### AI
* Fixed game freeze on choose new targets (#5023); 
* Fixed game freeze on put cards to library (#5023);
* Fixed errors in cards with "copy the spell for each";
* Fixed game freeze on random targets selection (#5023); 
* Fixed game freezes for cards with different human/computer logic (#5023);

### Other
* Fixed that Freeform Commander not allowing multiples of cards like Persistent Petitioners (#5721);

### SET FIXES

### ABILITY FIXES
* Copy effects - fixed that it copy current P/T values (e.g. after effects applied) instead printed/selected values;
* Delve ability - improved text;
* Choose card in a graveyard - fixed that some cards uses target instead choose mode and was affected by other effects (Silent Gravestone, Dawnbreak Reclaimer, Gruesome Menagerie and Tariel, Reckoner of Souls, see #5686).

### CARD FIXES
* Mind's Desire - improved exile windows (now it's have one window and auto-hide it);
* Temporal Aperture - fixed work with land cards;
* Firemind Vessel - fixed AI game freeze, improved choose logic (#5023);
* Meteor Blast - fixed that not allowed to choose targets (#5722);
* Runechanter's Pike - fixed wrong text;
* Privileged Position - fixed wrong text;
* Etali, Primal Storm - fixed AI game freeze (#5023);
* Jaya Ballard - fixed ultimate emblem that it can't exile cards (#5697);
* Dawnbreak Reclaimer - fixed choosing bug that allows to selects more cards (#5695);
* Taigam, Sidisi's Hand - fixed that it can dig cards too deep (#5682);
* The Big Idea - fixed that two dice effect activated until end of turn instead until next usage (#4501);
* Forgotten Ancient - fixed AI game freeze, improved dialog logic (#5023);
* Karador, Ghost Chieftain - fixed error (#5673);
* Regna's Sanction - fixed wrong choose;
* Jace's Archivist - fixed AI freeze the game (#5023); 
* Orim's Prayer - fixed that it don't check attackers count;

## ADDED CARDS
* Elvish House Party
* Everythingamajig
* Gift of the Woods in Alliances
* Infernal Spawn of Evil
* Kjeldoran Pride in Alliances
* Kyscu Drake in Visions
* Miss Demeanor in Unglued
* Quirion Druid in Visions
* Rod of Spanking
* Rogue Skycaptain in Masters Edition II
* Soldevi Sentry in Alliances
* Soulshriek in Mirage
* Urborg Panther in Mirage
* Ahn-Crop Invader in War of the Spark
* Aid the Fallen in War of the Spark
* Ajani, the Greathearted in War of the Spark
* Angrath's Rampage in War of the Spark
* Angrath, Captain of Chaos in War of the Spark
* Arboreal Grazer in War of the Spark
* Arlinn's Wolf in War of the Spark
* Arlinn, Voice of the Pack in War of the Spark
* Ashiok's Skulker in War of the Spark
* Ashiok, Dream Render in War of the Spark
* Aven Eternal in War of the Spark
* Awakening of Vitu-Ghazi in War of the Spark
* Band Together in War of the Spark
* Banehound in War of the Spark
* Battlefield Promotion in War of the Spark
* Bioessence Hydra in War of the Spark
* Blast Zone in War of the Spark
* Bleeding Edge in War of the Spark
* Blindblast in War of the Spark
* Bloom Hulk in War of the Spark
* Bolas's Citadel in War of the Spark
* Bolt Bend in War of the Spark
* Bond of Discipline in War of the Spark
* Bond of Flourishing in War of the Spark
* Bond of Insight in War of the Spark
* Bond of Passion in War of the Spark
* Bond of Revival in War of the Spark
* Bulwark Giant in War of the Spark
* Burning Prophet in War of the Spark
* Callous Dismissal in War of the Spark
* Casualties of War in War of the Spark
* Centaur Nurturer in War of the Spark
* Chainwhip Cyclops in War of the Spark
* Challenger Troll in War of the Spark
* Chandra's Triumph in War of the Spark
* Chandra, Fire Artisan in War of the Spark
* Charity Extractor in War of the Spark
* Charmed Stray in War of the Spark
* Command the Dreadhorde in War of the Spark
* Commence the Endgame in War of the Spark
* Contentious Plan in War of the Spark
* Courage in Crisis in War of the Spark
* Cruel Celebrant in War of the Spark
* Crush Dissent in War of the Spark
* Cyclops Electromancer in War of the Spark
* Davriel's Shadowfugue in War of the Spark
* Davriel, Rogue Shadowmage in War of the Spark
* Deathsprout in War of the Spark
* Deliver Unto Evil in War of the Spark
* Despark in War of the Spark
* Desperate Lunge in War of the Spark
* Devouring Hellion in War of the Spark
* Divine Arrow in War of the Spark
* Domri's Ambush in War of the Spark
* Domri, Anarch of Bolas in War of the Spark
* Dovin's Veto in War of the Spark
* Dovin, Hand of Control in War of the Spark
* Dreadhorde Arcanist in War of the Spark
* Dreadhorde Butcher in War of the Spark
* Dreadhorde Invasion in War of the Spark
* Dreadhorde Twins in War of the Spark
* Dreadmalkin in War of the Spark
* Duskmantle Operative in War of the Spark
* Elite Guardmage in War of the Spark
* Emergence Zone in War of the Spark
* Enforcer Griffin in War of the Spark
* Enter the God-Eternals in War of the Spark
* Erratic Visionary in War of the Spark
* Eternal Skylord in War of the Spark
* Eternal Taskmaster in War of the Spark
* Evolution Sage in War of the Spark
* Fblthp, the Lost in War of the Spark
* Feather, the Redeemed in War of the Spark
* Finale of Devastation in War of the Spark
* Finale of Eternity in War of the Spark
* Finale of Glory in War of the Spark
* Finale of Promise in War of the Spark
* Finale of Revelation in War of the Spark
* Firemind Vessel in War of the Spark
* Flux Channeler in War of the Spark
* Forced Landing in War of the Spark
* Gideon Blackblade in War of the Spark
* Gideon's Battle Cry in War of the Spark
* Gideon's Company in War of the Spark
* Gideon's Sacrifice in War of the Spark
* Gideon's Triumph in War of the Spark
* Gideon, the Oathsworn in War of the Spark
* Gleaming Overseer in War of the Spark
* Goblin Assailant in War of the Spark
* Goblin Assault Team in War of the Spark
* God-Eternal Bontu in War of the Spark
* God-Eternal Kefnet in War of the Spark
* God-Eternal Oketra in War of the Spark
* God-Eternal Rhonas in War of the Spark
* God-Pharaoh's Statue in War of the Spark
* Grateful Apparition in War of the Spark
* Grim Initiate in War of the Spark
* Guild Globe in War of the Spark
* Guildpact Informant in War of the Spark
* Heartfire in War of the Spark
* Heartwarming Redemption in War of the Spark
* Herald of the Dreadhorde in War of the Spark
* Honor the God-Pharaoh in War of the Spark
* Huatli's Raptor in War of the Spark
* Huatli, the Sun's Heart in War of the Spark
* Ignite the Beacon in War of the Spark
* Ilharg, the Raze-Boar in War of the Spark
* 
* 
* Interplanar Beacon in War of the Spark
* Invade the City in War of the Spark
* Invading Manticore in War of the Spark
* Iron Bully in War of the Spark
* Ironclad Krovod in War of the Spark
* Jace's Projection in War of the Spark
* Jace's Ruse in War of the Spark
* Jace's Triumph in War of the Spark
* Jace, Arcane Strategist in War of the Spark
* Jace, Wielder of Mysteries in War of the Spark
* Jaya's Greeting in War of the Spark
* Jaya, Venerated Firemage in War of the Spark
* Jiang Yanggu, Wildcrafter in War of the Spark
* Karn's Bastion in War of the Spark
* Karn, the Great Creator in War of the Spark
* Kasmina's Transmutation in War of the Spark
* Kasmina, Enigmatic Mentor in War of the Spark
* Kaya's Ghostform in War of the Spark
* Kaya, Bane of the Dead in War of the Spark
* Kiora's Dambreaker in War of the Spark
* Kiora, Behemoth Beckoner in War of the Spark
* Kraul Stinger in War of the Spark
* Krenko, Tin Street Kingpin in War of the Spark
* Kronch Wrangler in War of the Spark
* Law-Rune Enforcer in War of the Spark
* Lazotep Behemoth in War of the Spark
* Lazotep Plating in War of the Spark
* Lazotep Reaver in War of the Spark
* Leyline Prowler in War of the Spark
* Liliana's Triumph in War of the Spark
* Liliana, Dreadhorde General in War of the Spark
* Living Twister in War of the Spark
* Loxodon Sergeant in War of the Spark
* Makeshift Battalion in War of the Spark
* Mana Geode in War of the Spark
* Martyr for the Cause in War of the Spark
* Massacre Girl in War of the Spark
* Mayhem Devil in War of the Spark
* Merfolk Skydiver in War of the Spark
* Mizzium Tank in War of the Spark
* Mobilized District in War of the Spark
* Mowu, Loyal Companion in War of the Spark
* Naga Eternal in War of the Spark
* Nahiri's Stoneblades in War of the Spark
* Nahiri, Storm of Stone in War of the Spark
* Narset's Reversal in War of the Spark
* Narset, Parter of Veils in War of the Spark
* Neheb, Dreadhorde Champion in War of the Spark
* Neoform in War of the Spark
* Nicol Bolas, Dragon-God in War of the Spark
* Nissa's Triumph in War of the Spark
* Nissa, Who Shakes the World in War of the Spark
* Niv-Mizzet Reborn in War of the Spark
* No Escape in War of the Spark
* Oath of Kaya in War of the Spark
* Ob Nixilis's Cruelty in War of the Spark
* Ob Nixilis, the Hate-Twisted in War of the Spark
* Paradise Druid in War of the Spark
* Parhelion II in War of the Spark
* Planewide Celebration in War of the Spark
* Pledge of Unity in War of the Spark
* Pollenbright Druid in War of the Spark
* Pouncing Lynx in War of the Spark
* Price of Betrayal in War of the Spark
* Prismite in War of the Spark
* Prison Realm in War of the Spark
* Raging Kronch in War of the Spark
* Ral's Outburst in War of the Spark
* Ral, Storm Conduit in War of the Spark
* Rally of Wings in War of the Spark
* Ravnica at War in War of the Spark
* Relentless Advance in War of the Spark
* Rescuer Sphinx in War of the Spark
* Return to Nature in War of the Spark
* Rising Populace in War of the Spark
* Roalesk, Apex Hybrid in War of the Spark
* Role Reversal in War of the Spark
* Rubblebelt Rioters in War of the Spark
* Saheeli's Silverwing in War of the Spark
* Saheeli, Sublime Artificer in War of the Spark
* Samut's Sprint in War of the Spark
* Samut, Tyrant Smasher in War of the Spark
* Sarkhan the Masterless in War of the Spark
* Sarkhan's Catharsis in War of the Spark
* Shriekdiver in War of the Spark
* Silent Submersible in War of the Spark
* Single Combat in War of the Spark
* Sky Theater Strix in War of the Spark
* Snarespinner in War of the Spark
* Solar Blaze in War of the Spark
* Sorin, Vengeful Bloodlord in War of the Spark
* Soul Diviner in War of the Spark
* Spark Double in War of the Spark
* Spark Harvest in War of the Spark
* Spark Reaper in War of the Spark
* Spellgorger Weird in War of the Spark
* Spellkeeper Weird in War of the Spark
* Steady Aim in War of the Spark
* Stealth Mission in War of the Spark
* Storm the Citadel in War of the Spark
* Storrev, Devkarin Lich in War of the Spark
* Sunblade Angel in War of the Spark
* Tamiyo's Epiphany in War of the Spark
* Tamiyo, Collector of Tales in War of the Spark
* Teferi's Time Twist in War of the Spark
* Teferi, Time Raveler in War of the Spark
* Tenth District Legionnaire in War of the Spark
* Teyo's Lightshield in War of the Spark
* Teyo, the Shieldmage in War of the Spark
* Tezzeret, Master of the Bridge in War of the Spark
* The Elderspell in War of the Spark
* The Wanderer in War of the Spark
* Thunder Drake in War of the Spark
* Thundering Ceratok in War of the Spark
* Tibalt's Rager in War of the Spark
* Tibalt, Rakish Instigator in War of the Spark
* Time Wipe in War of the Spark
* Tithebearer Giant in War of the Spark
* Toll of the Invasion in War of the Spark
* Tolsimir, Friend to Wolves in War of the Spark
* Tomik, Distinguished Advokist in War of the Spark
* Topple the Statue in War of the Spark
* Trusted Pegasus in War of the Spark
* Turret Ogre in War of the Spark
* Tyrant's Scorn in War of the Spark
* Ugin's Conjurant in War of the Spark
* Ugin, the Ineffable in War of the Spark
* Unlikely Aid in War of the Spark
* Vampire Opportunist in War of the Spark
* Vivien's Arkbow in War of the Spark
* Vivien's Grizzly in War of the Spark
* Vivien, Champion of the Wilds in War of the Spark
* Vizier of the Scorpion in War of the Spark
* Vraska's Finisher in War of the Spark
* Vraska, Swarm's Eminence in War of the Spark
* Wall of Runes in War of the Spark
* Wanderer's Strike in War of the Spark
* War Screecher in War of the Spark
* Wardscale Crocodile in War of the Spark
* Widespread Brutality in War of the Spark