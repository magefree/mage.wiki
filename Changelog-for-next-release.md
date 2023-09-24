Keeping a changelog since last version [1.4.52-V5-beta8](https://github.com/magefree/mage/releases/tag/1.4.52-V5-beta8), up to commit [a58c](https://github.com/magefree/mage/commit/a58cac2fd5e1572217befb4dcb5d4ca9f618241c):

**New Cards**

- [ICE] [Kjeldoran Guard](https://scryfall.com/card/ice/35/kjeldoran-guard). [#11184](https://github.com/magefree/mage/pull/11184)
- [WOC] [Throne of Eldraine](https://scryfall.com/card/woc/28/throne-of-eldraine). [#11182](https://github.com/magefree/mage/pull/11182)
- [CLB1] [Lazier Goblin](https://scryfall.com/card/cmb2/56/lazier-goblin). [#11169](https://github.com/magefree/mage/pull/11169)

***
**Fixes**

- [Aurelia's Fury](https://scryfall.com/card/gtc/144/aurelias-fury) changes from last update were still missing some checks. [6cad](https://github.com/magefree/mage/commit/6cade21c4f5239098b4f0cab99b514c4c299dae8)
- Fix an error involving autotrigger ordering of the same trigger. [8ebb](https://github.com/magefree/mage/commit/8ebbeef8f4722d80f03196f4797a2ec5e466733c)
- Correct Modern Banlist, that have the correct name for [Yorion, Sky Nomad](https://scryfall.com/card/iko/232/yorion-sky-nomad). [5d39](https://github.com/magefree/mage/commit/5d39d1bb3879710e9fbe23844bccbab7de1d4500)

***
**Client Features**

- Add a 2s grace timer on drafts between booster appearing and double click picking a card. This should prevent double picking by mistake. [#11188](https://github.com/magefree/mage/pull/11188). Double clicking during the grace period selects the card.

***
**Misc**

- Cleanup of some of the Preferences panel [a3e5](https://github.com/magefree/mage/commit/a3e5754d1026920b51615d7f0cb1ddb835f3eaa6)
- Add Backbone Set files added for [REX](https://scryfall.com/sets/rex), [LCI](https://scryfall.com/sets/lci), [LCC](https://scryfall.com/sets/lcc), [SPG](https://scryfall.com/sets/spg) [#11193](https://github.com/magefree/mage/pull/11193)
- New contextual hints for a few cards counting things [68c5](https://github.com/magefree/mage/commit/68c507e15108c7c21991160743abb562e65b6b9a)

***
Thanks to JayDi85, xenohedron, Susucr, PurpleCrowbar [Add more as contributions go] for theirs contributions to this release.