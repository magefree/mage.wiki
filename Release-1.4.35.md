# Release 1.4.35V6 (2019-05-19)

### Commander improves
* Added support of instant/sourcery/enchantment cast from commander zone (available in freeform mode, #5795);

### Abilities fixes
* Ascend ability - added card hint with permanents count;
* Planeswalker abilities - fixed that cost counters is not affected by replacement effects (#5802, example combo: Planeswalker + Pir, Imaginative Rascal + Doubling Season);

### Cards fixes
* Armory Automaton - fixed infinite AI choose (#5023);
* Detection Tower - fixed that ability does not removes hexproof from player with Witchbane Orb (#5796);
* Sower of Discord - fixed not working triggered ability;
* Teferi, Time Raveler - fixed that it uses one target instead up to one;
* Ugin, the Ineffable - improved +1 ability (one window for all exiled cards, card's id in lookup window);
* Vraska, Swarm's Eminence - fixed that ability did not trigger on attacked Planeswalker, fixed filter;


# Release 1.4.35V5 (2019-05-11)

### New cards appearance
* Added colorized PT values (boosted is green, unboosted is red);
* Added toughness with damage calcs (damaged is red);
* Image render: now title and PT texts are readable/big in small cards;
* MTGO render: improved image quality (less pixelated now);
* MTGO render: improved PT font (bold, centered and auto-sizeable now);

Colorized and damaged PT values:

![shot_190510_100934](https://user-images.githubusercontent.com/8344157/57506057-bcbf5100-730b-11e9-886e-30753f618693.png)

Readable small cards:

![shot_190510_100729](https://user-images.githubusercontent.com/8344157/57505965-70741100-730b-11e9-993f-f00eca254a60.png)

### New cards
* Bosium Strip in Weatherlight;

### Other fixes
* Fixed wrong deck export to MTGA format for DOM's cards;

### Abilities fixes
* During other player's untap step - fixed wrong plays on last end turn;

### Cards fixes
* Gonti, Lord of Luxury - fixed rollback's error;
* Guided Strike - fixed that it required up to one target instead one;
* Niv-Mizzet Reborn - added inform message about chosen cards;
* Standard Bearer - fixed that it can broke spells on false Flagbearer checks (#5784);
* The Wanderer - fixed that it doesn't prevent noncombat damage to the controller;
* Tidehollow Sculler - fixed wrong triggered second ability after leaves the battlefield (#5788);
* Ugin, the Ineffable - fixed that face down name was visible in card's referenced objects list;


# Hotfix 1.4.35V4a (2019-05-04)

### Cards fixes
* Bolas's Citadel - fixed error on land play from library's top;

# Release 1.4.35V4 (2019-05-03)

### New cards
 * Fylgja in Ice Age;

### Abilities fixes
* Add counters - fixed that some cards doesn't trigger add counter events (affected cards: Crovax the Cursed, Entrails Feaster, Nature's Blessing);
* Deals combat damage to player or planeswalker - fixed that it doesn't triggers for planeswalkers damage (affected cards: Grateful Apparition, Dreadhorde Butcher, Neheb, Dreadhorde Champion, Guildpact Informant, Storrev, Devkarin Lich, Silent Submersible, and Storm the Citadel);
* Proliferate - fixed that it highlights all permanents instead with counters only;
* Threshold - fixed that restriction part of ability is not apply in some cards (#5738);

### Cards fixes
* Ashiok, Dream Render - fixed that it allows to target two players instead one;
* Bolas's Citadel - fixed wrong handles of additional costs;
* Bridge from Below - fixed that it doesn't triggers when opponents control our creature (#5777);
* Chandra, Fire Artisan - fixed that it doesn't triggers on own damage;
* Feather, the Redeemed - fixed that it returns to hand re-casted/blinked cards;
* Gideon Blackblade - fixed that it can't prevent damage (#5738);
* Jace's Sentinel - fixed that can't be block effect doesn't work (#4468, #5738);
* Martyrs of Korlis - fixed that redirect damage effect doesn't work (#5738);
* Nahiri, Storm of Stone - fixed not working reduce cost ability (#5738);
* Orim's Prayer - fixed that it triggers on any attacks instead attacks on you (#5776);
* Terentatek Cub - fixed that attacks if able effect doesn't work (#5738);
* Ugin the Ineffable - fixed that controller can't see exiled tokens (#5772);
* Veteran Bodyguard - fixed that redirect damage effect doesn't work (#5738);


# Release 1.4.35V3 (2019-04-30)

### New
 * Added game type: Freeform Commander Two Player Duel (#5771);

### Other fixes
* Fixed empty hand on startup (different versions compatibility issue);
* Fixed AI error on cards with target player or planeswalker;

### Abilities fixes
* Adapt - fixed wrong works with blinked permanents;

### Cards fixes
* Awakening of Vitu-Ghazi - fixed that it creates non legendary tokens;
* Dovin, Hand of Control - fixed that can cause error (#5758);
* God-Eternal Rhonas - fixed that it gives Vigilance itself (#5770);

P.S. Public server's owners must add new game type settings in `config.xml` to enable new Freeform Commander:
```
<gameType name="Freeform Commander Two Player Duel" jar="mage-game-freeformcommanderduel-1.4.35.jar" className="mage.game.FreeformCommanderDuelMatch" typeName="mage.game.FreeformCommanderDuelType"/>
```

# Release 1.4.35V2 (2019-04-29)

### New
* No more continuous effects stays on battlefield after player leave the game;
* Until end of your turn - fixed that effects discarded too early in multiplayer games (#5759, #5676);

### Other fixes
* Improved AI work with "must attack" player effects, with pay to attack blockers (#5435);
* Fixed Freeform Commander that it not allowing "Freeform Commander Free for All" as a game type (#5755);

### Cards fixes
* Bolt Bend - fixed that it only works with spells, not abilities ;
* Huatli, the Sun's Heart - fixed text;
* Melee - fixed that it don't triggers on unblocked attacks and don't untap it;
* Tomik, Distinguished Advokist - fixed that it restricts all card types instead lands;


# Release 1.4.35V1 (2019-04-24)

### New cards
* Sylvan Hierophant in Weatherlight

### Cards fixes
* Ashiok, Dream Renderer - fixed that it not milling correctly (#5737);
* Bolas's Citadel - fixed error (#5749);
* Chandra's Triumph - fixed that it always deals 5 damage;
* Dovin, Hand of Control - fixed that it's static ability not applying;
* Neoform - fixed that it search wrong cmc and don't add counter (#5751);
* Niv-Mizzet Reborn allowing players to select cards that aren't exactly two colors;
* Oath of Kaya - fixed that it doesn't triggers on attacks;
* Paupers' Cage - fixed that counts controllers cards in hand instead opponents;
* Protective Sphere - fixed error (#5746);
* Ugin, the Ineffable - fixed that it putting cards into hand incorrectly and don't apply with multiple tokens are created like Doubling Season;
* Vivien, Champion of the Wilds - fixed that doesn't put cards to bottom of the library;


# Release 1.4.35V0 (2019-04-24)

## NEW FEATURES

### New cards
* 247 new cards from **War of the Spark** set;
* 13 new cards from old sets.

### New hotkeys:
  * Added CTRL/SHIFT/ALT supports for hotkeys (#2042);
  * Added F12 hotkey to go in or out from game chat (can be changed in preferences);
  * Added support for characters keys (no more skip hits in chat or search windows while typing, #4676);
  * Fixed that user can activate skip button in choose dialogs;
  * Fixed that mouse clicks outside from chat fields can't reset the focus;

![shot_190406_072611](https://user-images.githubusercontent.com/8344157/55664425-69567080-583e-11e9-8944-a2f242c82125.png)
![shot_190406_074752](https://user-images.githubusercontent.com/8344157/55664563-f6022e00-5840-11e9-9592-412797000191.png)

### Improved connects and disconnects processing
 * Fixed app freeze on broken server;
 * Fixed app freeze on cancel button clicks;
 * Fixed wrong still connected dialogs on app close or connect;
 * Fixed missing wrong versions message;
 * Fixed wrong server reconnect on multiple apps runs (#5495); 
 * Improved error logs and messages;
 * Fixed that server messages and tables list is not refresh after re-connect (#4194);

### Rich man and random mode improvements
 * Added save/load packs list in random/rich man mode (#5672);
 * Increased rich man draft time limits from 75->25 to 70->40 (#5672); 
 * Fixed non random packs in rich man mode (#5672);
 * Fixed empty packs pool by default in random/rich men mode;

### UI new features
* Added import xmage and mtgo draft logs as decks in deck editor (#5711);
* Added support to import decks/cards without card amount numbers, default is 1 (txt-format and clipboard);

### UI improvements
#### Battle
* Fixed non closable card popup hints, fixed memory leaks (#4983, #2803);
* Fixed infinite popup messages about illegal action while skip button activated (#4685);
* Look at card abilities -- improved dialog (now it's shown that card have extra abilities to call on "no" button);
* Fixed that cards from Masterpiece Series doesn't draw selectable frames (#5505);
#### Sideboarding
* Fixed that it possible to auto-submit 40 cards deck instead 60 in constructed formats (#5579);
* Fixed that sideboarding load side cards without user's sorting;
#### Other
* Fixed client crush on old systems without JavaFX supports like MacOS 10.9;
* Fixed that Freeform Commander not allowing multiples of cards like Persistent Petitioners (#5721);

### AI fixes (for local and beta servers)
* Fixed errors in cards with "copy the spell for each";
* Fixed game freeze on choose new targets (#5023); 
* Fixed game freeze on put cards to library (#5023);
* Fixed game freeze on random targets selection (#5023); 
* Fixed game freezes for cards with different human/computer logic (#5023);

### Abilities fixes
* Choose card in a graveyard - fixed that some cards uses target instead choose mode and was affected by other effects (Silent Gravestone, Dawnbreak Reclaimer, Gruesome Menagerie and Tariel, Reckoner of Souls, see #5686).
* Copy effects - fixed that it copy current P/T values (e.g. after effects applied) instead printed/selected values;
* Delve ability - improved text;

### Cards fixes
* Dawnbreak Reclaimer - fixed choosing bug that allows to selects more cards (#5695);
* Etali, Primal Storm - fixed AI game freeze (#5023);
* Firemind Vessel - fixed AI game freeze, improved choose logic (#5023);
* Forgotten Ancient - fixed AI game freeze, improved dialog logic (#5023);
* Jace's Archivist - fixed AI freeze the game (#5023); 
* Jaya Ballard - fixed ultimate emblem that it can't exile cards (#5697);
* Karador, Ghost Chieftain - fixed error (#5673);
* Meteor Blast - fixed that not allowed to choose targets (#5722);
* Mind's Desire - improved exile windows (now it's have one window and auto-hide it);
* Orim's Prayer - fixed that it don't check attackers count;
* Privileged Position - fixed wrong text;
* Regna's Sanction - fixed wrong choose;
* Runechanter's Pike - fixed wrong text;
* Taigam, Sidisi's Hand - fixed that it can dig cards too deep (#5682);
* Temporal Aperture - fixed work with land cards;
* The Big Idea - fixed that two dice effect activated until end of turn instead until next usage (#4501);

### ADDED CARDS

### From old sets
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

### From War of the Spark set
* Ahn-Crop Invader 
* Aid the Fallen 
* Ajani, the Greathearted 
* Angrath's Rampage 
* Angrath, Captain of Chaos 
* Arboreal Grazer 
* Arlinn's Wolf 
* Arlinn, Voice of the Pack 
* Ashiok's Skulker 
* Ashiok, Dream Render 
* Aven Eternal 
* Awakening of Vitu-Ghazi 
* Band Together 
* Banehound 
* Battlefield Promotion 
* Bioessence Hydra 
* Blast Zone 
* Bleeding Edge 
* Blindblast 
* Bloom Hulk 
* Bolas's Citadel 
* Bolt Bend 
* Bond of Discipline 
* Bond of Flourishing 
* Bond of Insight 
* Bond of Passion 
* Bond of Revival 
* Bulwark Giant 
* Burning Prophet 
* Callous Dismissal 
* Casualties of War 
* Centaur Nurturer 
* Chainwhip Cyclops 
* Challenger Troll 
* Chandra's Triumph 
* Chandra, Fire Artisan 
* Charity Extractor 
* Charmed Stray 
* Command the Dreadhorde 
* Commence the Endgame 
* Contentious Plan 
* Courage in Crisis 
* Cruel Celebrant 
* Crush Dissent 
* Cyclops Electromancer 
* Davriel's Shadowfugue 
* Davriel, Rogue Shadowmage 
* Deathsprout 
* Deliver Unto Evil 
* Despark 
* Desperate Lunge 
* Devouring Hellion 
* Divine Arrow 
* Domri's Ambush 
* Domri, Anarch of Bolas 
* Dovin's Veto 
* Dovin, Hand of Control 
* Dreadhorde Arcanist 
* Dreadhorde Butcher 
* Dreadhorde Invasion 
* Dreadhorde Twins 
* Dreadmalkin 
* Duskmantle Operative 
* Elite Guardmage 
* Emergence Zone 
* Enforcer Griffin 
* Enter the God-Eternals 
* Erratic Visionary 
* Eternal Skylord 
* Eternal Taskmaster 
* Evolution Sage 
* Fblthp, the Lost 
* Feather, the Redeemed 
* Finale of Devastation 
* Finale of Eternity 
* Finale of Glory 
* Finale of Promise 
* Finale of Revelation 
* Firemind Vessel 
* Flux Channeler 
* Forced Landing 
* Gideon Blackblade 
* Gideon's Battle Cry 
* Gideon's Company 
* Gideon's Sacrifice 
* Gideon's Triumph 
* Gideon, the Oathsworn 
* Gleaming Overseer 
* Goblin Assailant 
* Goblin Assault Team 
* God-Eternal Bontu 
* God-Eternal Kefnet 
* God-Eternal Oketra 
* God-Eternal Rhonas 
* God-Pharaoh's Statue 
* Grateful Apparition 
* Grim Initiate 
* Guild Globe 
* Guildpact Informant 
* Heartfire 
* Heartwarming Redemption 
* Herald of the Dreadhorde 
* Honor the God-Pharaoh 
* Huatli's Raptor 
* Huatli, the Sun's Heart 
* Ignite the Beacon 
* Ilharg, the Raze-Boar 
* Interplanar Beacon 
* Invade the City 
* Invading Manticore 
* Iron Bully 
* Ironclad Krovod 
* Jace's Projection 
* Jace's Ruse 
* Jace's Triumph 
* Jace, Arcane Strategist 
* Jace, Wielder of Mysteries 
* Jaya's Greeting 
* Jaya, Venerated Firemage 
* Jiang Yanggu, Wildcrafter 
* Karn's Bastion 
* Karn, the Great Creator 
* Kasmina's Transmutation 
* Kasmina, Enigmatic Mentor 
* Kaya's Ghostform 
* Kaya, Bane of the Dead 
* Kiora's Dambreaker 
* Kiora, Behemoth Beckoner 
* Kraul Stinger 
* Krenko, Tin Street Kingpin 
* Kronch Wrangler 
* Law-Rune Enforcer 
* Lazotep Behemoth 
* Lazotep Plating 
* Lazotep Reaver 
* Leyline Prowler 
* Liliana's Triumph 
* Liliana, Dreadhorde General 
* Living Twister 
* Loxodon Sergeant 
* Makeshift Battalion 
* Mana Geode 
* Martyr for the Cause 
* Massacre Girl 
* Mayhem Devil 
* Merfolk Skydiver 
* Mizzium Tank 
* Mobilized District 
* Mowu, Loyal Companion 
* Naga Eternal 
* Nahiri's Stoneblades 
* Nahiri, Storm of Stone 
* Narset's Reversal 
* Narset, Parter of Veils 
* Neheb, Dreadhorde Champion 
* Neoform 
* Nicol Bolas, Dragon-God 
* Nissa's Triumph 
* Nissa, Who Shakes the World 
* Niv-Mizzet Reborn 
* No Escape 
* Oath of Kaya 
* Ob Nixilis's Cruelty 
* Ob Nixilis, the Hate-Twisted 
* Paradise Druid 
* Parhelion II 
* Planewide Celebration 
* Pledge of Unity 
* Pollenbright Druid 
* Pouncing Lynx 
* Price of Betrayal 
* Prismite 
* Prison Realm 
* Raging Kronch 
* Ral's Outburst 
* Ral, Storm Conduit 
* Rally of Wings 
* Ravnica at War 
* Relentless Advance 
* Rescuer Sphinx 
* Return to Nature 
* Rising Populace 
* Roalesk, Apex Hybrid 
* Role Reversal 
* Rubblebelt Rioters 
* Saheeli's Silverwing 
* Saheeli, Sublime Artificer 
* Samut's Sprint 
* Samut, Tyrant Smasher 
* Sarkhan the Masterless 
* Sarkhan's Catharsis 
* Shriekdiver 
* Silent Submersible 
* Single Combat 
* Sky Theater Strix 
* Snarespinner 
* Solar Blaze 
* Sorin, Vengeful Bloodlord 
* Soul Diviner 
* Spark Double 
* Spark Harvest 
* Spark Reaper 
* Spellgorger Weird 
* Spellkeeper Weird 
* Steady Aim 
* Stealth Mission 
* Storm the Citadel 
* Storrev, Devkarin Lich 
* Sunblade Angel 
* Tamiyo's Epiphany 
* Tamiyo, Collector of Tales 
* Teferi's Time Twist 
* Teferi, Time Raveler 
* Tenth District Legionnaire 
* Teyo's Lightshield 
* Teyo, the Shieldmage 
* Tezzeret, Master of the Bridge 
* The Elderspell 
* The Wanderer 
* Thunder Drake 
* Thundering Ceratok 
* Tibalt's Rager 
* Tibalt, Rakish Instigator 
* Time Wipe 
* Tithebearer Giant 
* Toll of the Invasion 
* Tolsimir, Friend to Wolves 
* Tomik, Distinguished Advokist 
* Topple the Statue 
* Trusted Pegasus 
* Turret Ogre 
* Tyrant's Scorn 
* Ugin's Conjurant 
* Ugin, the Ineffable 
* Unlikely Aid 
* Vampire Opportunist 
* Vivien's Arkbow 
* Vivien's Grizzly 
* Vivien, Champion of the Wilds 
* Vizier of the Scorpion 
* Vraska's Finisher 
* Vraska, Swarm's Eminence 
* Wall of Runes 
* Wanderer's Strike 
* War Screecher 
* Wardscale Crocodile 
* Widespread Brutality 