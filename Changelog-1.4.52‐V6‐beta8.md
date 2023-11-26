***
**New Cards**
- [ICE] [Maddening Wind](https://scryfall.com/card/ice/254/maddening-wind) [Adarkar Unicorn](https://scryfall.com/card/ice/1/adarkar-unicorn)
- [MIR] [Decomposition](https://scryfall.com/card/mir/212/decomposition)
- [LCI] [Brass's Tunnel Grinder // Tecutlan, the Searing Rift](https://scryfall.com/card/lci/135/brasss-tunnel-grinder-tecutlan-the-searing-rift) [Thousand Moons Smithy // Barracks of the Thousand](https://scryfall.com/card/lci/39/thousand-moons-smithy-barracks-of-the-thousand)
- [LCC] [Wrathful Raptor](https://scryfall.com/card/lcc/88/wrathful-raptors) [Scion of Calamity](https://scryfall.com/card/lcc/93/scion-of-calamity) [Redemption Choir](https://scryfall.com/card/lcc/74/redemption-choir) [Xavier Sal, Infested Captain](https://scryfall.com/card/lcc/14/xavier-sal-infested-captain)

***
**Fixes**
- Fix multiple bugs involving the tracking of how cards are paid (big refactor on many abilities like Kicker, Convoke, Squad, etc...). 
- [Cosmium Confluence](https://scryfall.com/card/lci/181/cosmium-confluence) was not properly animating caves.
- [Smell fear](https://scryfall.com/card/mh2/173/smell-fear) fight target was not set as "up to one".
- [Ichor Shade](https://scryfall.com/card/mom/112/ichor-shade) was not checking for the zones, which caused it to trigger too much.
- Fix some mana with restriction (powerstone mana for instance) not being able to pay for some costs like Mana Leak tax.
- [Sorin, Vengeful Bloodlord](https://scryfall.com/card/war/217/sorin-vengeful-bloodlord) -X was not reanimating creatures of exactly X mana cost.
- [Kitesail Larconist](https://scryfall.com/card/lci/61/kitesail-larcenist) was not properly checking its target types.
- Fix [Firkraag, Cunning Instigator](https://scryfall.com/card/clb/648/firkraag-cunning-instigator) trigger.
- Fix [Become Brutes](https://scryfall.com/card/woe/317/become-brutes) not creating Monster Roles on each target.
- Fix [Gavony Ironwright](https://scryfall.com/card/dka/9/gavony-ironwright) boosting itself.
- Fix [Break of Day](https://scryfall.com/card/dka/3/break-of-day) affecting the opponent's creatures.

***
**Client Improvements and QOL**
- You can now insert `[[card name]]` in chat messages to see a workable popup hint with full info.
- New card hints for Monarch and Initiative abilities.
- Mouse 4 is no longer understood as a left click.
- Australian Highlander points has been updated.

***
**AI**
- Fix Exception caused by AI mishandling [Hellkite Courser](https://scryfall.com/card/cmr/183/hellkite-courser)

***
**Miscellaneous, mostly for devs to keep track**
- Ongoing improvements of rules text, and refactoring old code.
- network and server improvements for performance and stability (related to freeze games, wrong/miss choose dialogs, random errors and server restarts).

***

Thanks to JayDi85, ssk97, xenohedron, Susucr, Cguy7777, permadeath, arcox, and jeffwadsworth for their contributions to this release.

(Build 2023-11-25 14-39)

All the changelog in the main post [[Release-changes]]