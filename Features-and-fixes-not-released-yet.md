# Features and fixes not released yet
Here we are maintaining a list of things that were already fixed by the developers. Because this fixes are not included in a public release yet, they are not applied to public xmage servers.

## New sets and cards
* Choking Vines, Jangling Automaton, Coils of the Medusa from Weatherlight set;
* Commander 2020 (C21) set (all cards);
* Ikoria: Lair of Behemoths (IKO)  set (all cards except mutate);


## Split cards improves
* Added spliced effects support for fused spells, no more double splice pays (#6493, #6549);
* Added cost modification effects support for fused spells (#227, #2242, #6603, #6549);

## Gains control improves
* Now continuous effects don't forger original controller on lost control effects (#6581);
* Fixed that it can broke "can't attack effects" (goad) (#6581);
* Fixed that it can broke "until end of turn/step effects" (#6581);
* Fixed that it can broke cost modification effects (#6581);

## Special mana abilities improves
* Cards with Convoke, Delve, Assist and Improvise abilities calculates available mana and are visible as playable;
* AI can play that cards and use special mana as pay (except for Assist);
* Added MTG's rules and restrictions support for activation order of normal and special mana abilities (rule 601.2f, see #768);
* Added hints and improved messages;

## AI fixes
* Monomania - fixed that computer opponent keeps bad card in hand instead good;
* Rites of Spring - fixed that computer can discards full hand for lands;
* Sacred Rites - fixed that computer can discards full hand for boost;
* Wrench Mind - fixed that computer opponent don't try to use 1 card discard option instead 2 cards;
* Noggin Whack - fixed that it discards all revealed cards instead 2 selected;
* Oppressive Rays - fixed that it cast card on own spells (#6426);
* Exile from graveyard cost - now computer can use it with more efficiency;

## Other
* Cards: added card hints to Tezzeret, Master of Metal, Tezzeret's Simulacrum, Vraska's Conquistador;
* Cards: fixed many cards with typo or wrong texts;
* UI: fixed broken rarity sorting in card grid (#6508);
* Game: new commander rules for zone leaves (now it triggers as state base actions);

## Abilities fixes
* Cost reduction effects - fixed that [some cards](https://github.com/magefree/mage/commit/0a6b693691f7b24d5b3466e238f65906afa37c38) with cost reduction ability don't visible as playable;
* Replacements effects - fixed that effects from same named cards applies at random order instead user selected (example: Palisade Giants, see #6298);
* Multistep effects (rules 608.2) - improved compatibility between applied effects in the steps (e.g. it can correct process destroyed creatures and apply next step's effect to it);
* Add mana of the chosen color - added info about chosen color to ability choose dialog (#6677);
* Madness ability - fixed that it ask about madness cast two times (#6674);
* Devour abilities - fixed that it doesn't trigger simultaneous events after multiple permanents sacrifice (#6254, #6273);
* Target card in opponent graveyard - fixed wrong highlighting and broken choices for some cards (#6504);
* As long as Intet remains on the battlefield - fixed that condition were reapplied as the card returned to battlefield;
* Play card from non hand zone - fixed that additional non-mana costs such as discard or sacrifice are not required to cast spells (#6580);

## Cards fixes
* Skull Rend - fixed wrong discard and damage effects order;
* Kaervek's Spite - fixed not working life loses effect;
* Training Grounds - fixed rollback error;
* Biomancer's Familiar - fixed cost reduction effect working wrongly for up to 2 mana (#6343);
* Mirari - fixed that the triggering spell was not copied (#6338);
* Alexi, Zephyr Mage - fixed wrong text;
* Varchild's War-Riders - fixed that it allows to select controller as new token owner (#6491);
* Oath of Lim-Dul - fixed that it discard cards non simultaneously;
* Deadeye Tracker - fixed that it able to target two different graveyards but just one gets exiled (#6472);
* Preacher - fixed wrong interaction with tokens (#6625);
* Muldrotha, the Gravetide - fixed that it play one per turn instead one per permanent type (#6461);
* Memnarch - fixed that the card type changing effect did not work correctly (#6461);
* Mairsil, the Pretender - fixed rollback error (#6632);
* Wildwood Scourge - Fixed the missing check for "non Hydra" creatures;
* See the Truth - fixed that it draws 3 cards all the time (#6646);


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
