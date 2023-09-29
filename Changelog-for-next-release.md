Keeping a changelog since last version [1.4.52-V5-beta8](https://github.com/magefree/mage/releases/tag/1.4.52-V5-beta8), up to commit [bec7](https://github.com/magefree/mage/commit/bec7c22990e1625107acff3c2034fdb6d54dfedb):

***
**New Cards**

- [ICE] [Kjeldoran Guard](https://scryfall.com/card/ice/35/kjeldoran-guard). [#11184](https://github.com/magefree/mage/pull/11184)
- [WOC] [Throne of Eldraine](https://scryfall.com/card/woc/28/throne-of-eldraine). [#11182](https://github.com/magefree/mage/pull/11182)
- [WOC] [Shadow Puppeteers](https://scryfall.com/card/woc/12/shadow-puppeteers). [#11183](https://github.com/magefree/mage/pull/11183)
- [CLB1] [Lazier Goblin](https://scryfall.com/card/cmb2/56/lazier-goblin). [#11169](https://github.com/magefree/mage/pull/11169)
- [LTR] Add the [5 new Jumpstart cards](https://scryfall.com/search?q=set%3Altr+is%3Afirstprint+cn%3E%3D824+cn%3C%3D828). [#11216](https://github.com/magefree/mage/pull/11216) [#11217](https://github.com/magefree/mage/pull/11217) [#11218](https://github.com/magefree/mage/pull/11218) [#11219](https://github.com/magefree/mage/pull/11219) [#11220](https://github.com/magefree/mage/pull/11220)
- [LTC] [Legolas's Quick Reflexes](https://scryfall.com/card/ltc/493/legolass-quick-reflexes). [#11215](https://github.com/magefree/mage/pull/11215)
- [LTC] [Call Forth the Tempest](https://scryfall.com/card/ltc/509/call-forth-the-tempest). [#11221](https://github.com/magefree/mage/pull/11221)
- [LTC] [Arboreal Alliance](https://scryfall.com/card/ltc/497/arboreal-alliance). [#11222](https://github.com/magefree/mage/pull/11222)
- [LTC] [Galadhrim Brigade](https://scryfall.com/card/ltc/502/galadhrim-brigade). [#11223](https://github.com/magefree/mage/pull/11223)
- [LTC] [Fell Beast of Mordor](https://scryfall.com/card/ltc/513/fell-beast-of-mordor). [#11224](https://github.com/magefree/mage/pull/11224)
- [LTC] [Galadriel, Light of Valinor](https://scryfall.com/card/ltc/498/galadriel-light-of-valinor). [#11225](https://github.com/magefree/mage/pull/11225)

***
**Fixes**

- [Aurelia's Fury](https://scryfall.com/card/gtc/144/aurelias-fury) changes from last update were still missing some checks. [6cad](https://github.com/magefree/mage/commit/6cade21c4f5239098b4f0cab99b514c4c299dae8)
- Fix an error involving autotrigger ordering of the same trigger. [8ebb](https://github.com/magefree/mage/commit/8ebbeef8f4722d80f03196f4797a2ec5e466733c)
- Correct Modern Banlist, that have the correct name for [Yorion, Sky Nomad](https://scryfall.com/card/iko/232/yorion-sky-nomad). [5d39](https://github.com/magefree/mage/commit/5d39d1bb3879710e9fbe23844bccbab7de1d4500)
- Rework of triggers with targeting predicated. Fixing some spell characteristics related issues. [#11185](https://github.com/magefree/mage/pull/11185)
- Fix aura effects that were not using last-known information properly when tapping/untapping enchanted permanents. [e66c](https://github.com/magefree/mage/commit/e66c9900f76beee83c54373f240a88a09b1031cd)
- Fix the cards with the "with a name originally printed in [extension]" in their text. [04db](https://github.com/magefree/mage/commit/04dba063aaf690f3e29af6ed76f8bd8b96e74f57)
- Fix some possibility for NPE on draft panel [7c53](https://github.com/magefree/mage/commit/7c535658f00b2b07aa4c27843ce3cff0c92b0f1e)

***
**Client Features**

- Add a 1.5s grace timer on drafts between booster appearing and double click picking a card. This should prevent double picking by mistake. [#11188](https://github.com/magefree/mage/pull/11188). Double clicking during the grace period selects the card. (2s => 1.5s with [bec7](https://github.com/magefree/mage/commit/bec7c22990e1625107acff3c2034fdb6d54dfedb))

***
**Custom Magic**

- Add support in table/tournament settings for starting games with Emblems that use Cards' text. This allows for a variety of custom gameplay. [#10498](https://github.com/magefree/mage/pull/10498)
- Tweak the Pillar of the Paruns custom format, 25 starting life & the conjured card is now a custom version with Hexproof and "{T}: add {1}.". [#11197](https://github.com/magefree/mage/pull/11197)

***
**Misc**

- Cleanup of some of the Preferences panel [a3e5](https://github.com/magefree/mage/commit/a3e5754d1026920b51615d7f0cb1ddb835f3eaa6)
- Add Backbone Set files added for [REX](https://scryfall.com/sets/rex), [LCI](https://scryfall.com/sets/lci), [LCC](https://scryfall.com/sets/lcc), [SPG](https://scryfall.com/sets/spg) [#11193](https://github.com/magefree/mage/pull/11193)
- New contextual hints for a few cards counting things [68c5](https://github.com/magefree/mage/commit/68c507e15108c7c21991160743abb562e65b6b9a)
- Ongoing effort to improve text generation and fix cards with incorrect text. [10f2](https://github.com/magefree/mage/commit/10f2ae0bbc3c6cb8f223e6dd93b9b74592a12079) [4e56](https://github.com/magefree/mage/commit/4e561b6254fe115b9fc0f1ab3725846bac0ac71d)
- Refactor and cleanup [1c9e](https://github.com/magefree/mage/commit/1c9e954127d624bf189fb5580c0a11b5b29a12a4) [f4ad](https://github.com/magefree/mage/commit/f4ad8512334a57a20bd564611248ad65901cf596)

***
Thanks to JayDi85, xenohedron, Susucr, PurpleCrowbar, artemiswkearney for theirs contributions to this release.