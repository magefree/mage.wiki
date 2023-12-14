Keeping a changelog since last version [1.4.52-V7-beta3](https://github.com/magefree/mage/releases/tag/1.4.52-V7-beta3), up to commit [0dbd](https://github.com/magefree/mage/commit/0dbd86fb5894aa2d6f6f6c0f146601d90a5f561a):

***
**New Cards**
- [MIR] [Circle of Despair](https://scryfall.com/card/mir/259/circle-of-despair) [Barreling Attack](https://scryfall.com/card/mir/157/barreling-attack)
- [WHO] [Gallifrey Falls // No More](https://scryfall.com/card/who/131/gallifrey-falls-no-more)
- [LCI] [Fabrication Foundry](https://scryfall.com/card/lci/12/fabrication-foundry) [Unstable Glyphbridge // Sandswirl Wanderglyph
](https://scryfall.com/card/lci/41/unstable-glyphbridge-sandswirl-wanderglyph)
- [LCC] [Deeproot Historian](https://scryfall.com/card/lcc/91/deeproot-historian) [March of the Canonized](https://scryfall.com/card/lcc/73/march-of-the-canonized) [Master of Dark Rites](https://scryfall.com/card/lcc/83/master-of-dark-rites)

***
**Fixes**
- Fix [Guardian of Faith](https://scryfall.com/card/afr/18/guardian-of-faith), missed the "another" in its trigger's target.
- Fix [Animist's Might](https://scryfall.com/card/mat/20/animists-might), dealing only single power of damage.
- Fix some wrong copying + double faced tokens interactions
- Fix [Mogg Infestation](https://scryfall.com/card/tpr/146/mogg-infestation) not counting tokens dying.

***
**Client and QoL Changes**
- The initial drawn hands are sorted; grouping lands, creatures and others first, then sorting by mv, then by name after that.

***
**Miscellaneous, mostly for devs to keep track**
- Ongoing improvements of rules text, refactoring old code, and test coverage.
- Add support for double faced tokens (incubator tokens)
- RVR has been added for database/image download, no proper booster generation yet

***
Thanks to JayDi85, xenohedron, ssk97, Susucr, PurpleCrowbar, Grath, arcox, blake-lowe, and Cguy7777 for their contributions to this release.

All the changelog in the main post [[Release-changes]]