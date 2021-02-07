Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New sets and cards
* xxx
* xxx

## New game modes
* Custom [jumpstart](https://mtg.fandom.com/wiki/Jumpstart) tourneys (you can upload your own jumpstart decks, see file example in `\xmage\mage-client\sample-decks\Jumpstart\` [folder](https://github.com/magefree/mage/blob/master/Mage.Client/release/sample-decks/Jumpstart/jumpstart_custom.txt));
* [European Highlander](http://highlandermagic.info/) deck type;

## Game GUI improves
* Cards: fixed that the playable card mark is not displayed for the second side after day/night button click;
* Dialogs: improved ability picker dialog for double sides, split and adventure cards (if one side is playable then you can see ability name before play/cast it, see #7361);
* Players: added cards and mana amount info to player's panel hint (example: move mouse over mana icons);
  <br>![mouse over mana](https://user-images.githubusercontent.com/8344157/107151162-8ef0bb80-697a-11eb-982e-5537b20774c5.png)
* Scrollbars: improved scrollbars speed, so it moves more faster by mouse wheel (hand, stack, battlefield);
* Scrollbars: added attackers/targets arrows updates on scrollbars or window size changes (now you can use scroll bar and see actual arrows);
* Scrollbars: added auto-scroll to the last added card in the hand and stack zones;
* Scrollbars: fixed scrollbars in hand and stack zones;
* Windows: added double clicks support for titled windows to minimize/expand a window (example: reveal/graveyard windows);
  <br>![minimize](https://user-images.githubusercontent.com/8344157/106357858-338f4f80-6322-11eb-9618-7621b08e4e1a.png)
* Windows: fixed duplicated/uncloseable/freezed choose dialogs (example: pick pile, pick target card from the list);
* Windows: fixed that playable/chooseable cards doesn't highlighting in the exile zone;
* Other: fixed wrong position of the target arrows (for small permanents or attachments);


## Other GUI improves
* Deck editor: added more info to the auto-sorted stacks (creature type, cmc, color, etc);
* Deck editor: added stacks selection/unselection by count label clicks (creature type, cmc, color, etc);
  <br>![sorted info](https://user-images.githubusercontent.com/8344157/106357878-5883c280-6322-11eb-975a-7d5d26ef1437.png)
* Deck editor: added double clicks mode info and hint (double clicks with or without alt);
  <br>![double clicks mode](https://user-images.githubusercontent.com/8344157/107151428-fce9b280-697b-11eb-88bc-706df0800416.png)
* Deck editor: fixed wrong insert arrows drawing;
* Drafting: added more info to the picked cards (creature type, cmc, color, etc);


## Commander and oathbreaker improves
* Added support of split cards as commander (signature spell);
* Added support of adventure cards as commander;
* Added support of modal double faces cards as commander;
* Modal double faces cards: fixed that some effects can't find mdf commanders on battlefield (example: Fierce Guardianship, #7504);
* Modal double faces cards: fixed that color identity doesn't contains second side colors;
* Oathbreaker: fixed that some cards that refer to commander can affects signature spells too;
* Aus Highlander: updated points list;





## Other
* Server: added loaded plugins stats and error message on outdated config.xml;
* Game: added a limit to how many tokens are made (500 tokens per player in game, see #7469);

## Abilities fixes
* Landwalk abilities - fixed that it counting all lands instead defending player's (#7427);
* Flashback ability - fixed that split cards shows duplicated abilities in choose dialog (#7500);
* Kicker abilities - improved support with copied creature spells (example: Verazol, the Split Current, #7431, #7433);
* Copy target spell abilities - improve support of copied creature spells, now tokens will work same way as cards (bug example: lost kicked status for copied spell/token);
* Equip goaded - fixed in can't attack control in 2 player games (example: Bloodthirsty Blade, see #7466);
* Mana increase effects - fixed that some infinite mana combos gives 0 mana on too much permanents/effects (example: Nyxbloom Ancient);

## Cards fixes
* Choice of Damnations - improved AI support, fixed rollback error in AI games;
* Pain's Reward - improved AI support, fixed rollback error in AI games;
* Volcano Hellion - improved AI support, fixed rollback error in AI games;
* Yawgmoth's Agenda - fixed that play from graveyard effect applies only to its controller (#7491);
* Mowu, Loyal Companion - fixed that it doesn't apply replacment effect to itself on ETB (#7111);
* Imoti, Celebrant of Bounty - fixed that it doesn't gives cascade to X spells (#7409);
* Repeated Reverberation - fixed rollback error on creatures cast (#7474);
* Rielle, the Everwise - fixed that it doesn't trigger of cycling (#7368);
* Release to the Wind - fixed that it can't cast exiled cards (#7415, #7416);
* Keldon Megaliths - fixed that it doesn't tapping as a cost (#7458);

