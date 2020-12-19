Look at [commits history](https://github.com/magefree/mage/commits/master) for full details and changes.

## New sets and cards
* New set: Commander Legends (CMR); implemented all cards except [The Prismatic Piper](https://github.com/magefree/mage/issues/7206);
* New reprints in Secret Lair Drop set;
* New alternative reprints in Zendikar Rising set;

## Other
* GUI: added additional target arrows to stack objects (now you can see triggered or affected permanents and another related links, see #6918);
* Game: added additional info about event source in game logs (example: roll die, lose life, sacrificed, etc);
* Game: added attackers info to damage logs;
* Game: added log messages of battlefield aura placement attached to an object;
* Game: fixed missing card Verazol, the Split Current in ZNR set (#7185);

## Abilities fixes
* Gain cost modification abilities - fixed that commanders can't be played without full mana (example: gained Affinity by Mycosynth Golem, gained Convoke by Chief Engineer, see #7249 #7171, #6698);
* Exile all cards from target player's graveyard - fixed that some cards can be triggered on each exiled card instead once (example: Bojuka Bog + Tormod, the Desecrator, see #7243);
* Exile card and return it from exile - fixed rollback error on commander creature exile (#7250);
* Monarch ability - fixed rollback error on monarch player leaves the game;
* Copy spell for each other permanents that it could target - fixed that AI can freeze the game, fixed wrong highlighting;
* Each time you've cast your commander - fixed rollback error for some cards in non commander games;
* Kicker abilities - fixed that some cards don't see kicked status of multikicker spells (example: Hallar, the Firefletcher, see #4895);
* Copy spells - improved combo support with other abilities like Kicker or Entwine (#7192);
* Modal Double Faces cards - fixed that it can be returned to battlefield as second side instead the main side only (#7212);
* Can't sacrifice effects - fixed that some rare cards can ignore that effects and make the sacrifice;
* Change controller of permanent - fixed that some permanent's abilities can be activated from original controller instead the new one (issues to check)
* Tap for mana with sacrifice - fixed that cards can't trigger on tapped for mana events from sacrificed lands (example: Mana Web with Crystal Vein);
* Gain life for the first time each turn - added card hint about conditional;
* Damage prevention - fixed that planeswalkers miss damage prevention by protection (#7194);
* Modal Double Faces cards - fixed that a second side can't be played from non hand zones in some cases (#7200);
* Modal Double Faces cards - fixed duplicated choices in choose dialog for double lands (#7197); 
* Modal Double Faces cards - fixed that mdf card can duplicate triggers (example: Skyclave Cleric, see #7187);
* Modal Double Faces cards - fixed that mdf card can raise triggers from another side (example: Kazandu Mammoth, see #7180);

## Cards fixes
* Genesis Ultimatum - fixed rollback error on usage (#7220);
* Militant Angel - fixed rollback error on usage (#7239);
* Amulet of Vigor - improved combo support for multi triggers (now you can see triggered land name and chooses stack order, see #6918);
* Gruul Ragebeast - added your fighting creature name to stack trigger as additional hint and arrow (#6918);
* Artifact Possession - fixed that it doesn't trigger on tapped events;
* Font of Agonies - fixed that it doesn't triggers for pay life events from some cards;
* Library of Leng - fixed that it triggers on discard cost from some cards instead effects only;
* Godtoucher - fixed that it prevent all damage instead target only;
* Cradle of Vitality - fixed not working gain life effect (#7235);
* Flood of Tears - fixed that it counting token permanents (#7226);
* Sengir, the Dark Baron - fixed that life giving triggered ability not always triggering (#7217);
* Hans Eriksson - fixed not working triggered fight ability (#7219);
* Lone Rider - added card hint about conditional;
* Reviving Vapors - fixed missing gain life part of the effect (#7205);
* Negan, The Cold Blooded - fixed that it triggers on own creatures instead opponents (#7207);
* Orah, Skyclave Hierophant - fixed that his ability was also triggered for opponents clerics dying (#7196);
* Path of Ancestry - fixed duplicated triggers on unused mana (#7191);
* Long-Term Plans and Volrath's Dungeon - fixed that it shows card name in game logs to other players (#7179);
* Kaza, Roil Chaser - fixed that cost reduction effect can be broken on rollback or cast cancel;
* Planar Void - fixed that it exiling cards no longer in the graveyard;
* Riverglide Pathway - fixed wrong mana ability (#7188);


## NEW FEATURES
### Cubes
### Tokens
### Cards
### User interface (UI)
### Images
### Deck editor
### Gameplay

## FIXES ----------------------------
### User interface (UI)
### Images
### Deck editor
### Viewer
### AI
### Other
### SET FIXES

### GENERAL FIXES



### CARD FIXES

### ADDED CARDS
