Keeping a changelog since last version [1.4.52-V6-beta6](https://github.com/magefree/mage/releases/tag/1.4.52-V6-beta6), up to commit [b521](https://github.com/magefree/mage/commit/b521b6c123c4cd828a4add43ac90419609970af1):

***
**New Cards**

- [LCI] 44 new cards. [Scryfall list](https://scryfall.com/search?q=s%3ALCI+-is%3Areprint+%28cn%3A1+or+cn%3A5+or+cn%3A22+or+cn%3A29+or+cn%3A46+or+cn%3A47+or+cn%3A54+or+cn%3A55+or+cn%3A60+or+cn%3A61+or+cn%3A66+or+cn%3A67+or+cn%3A70+or+cn%3A71+or+cn%3A75+or+cn%3A80+or+cn%3A81+or+cn%3A85+or+cn%3A90+or+cn%3A94+or+cn%3A106+or+cn%3A108+or+cn%3A110+or+cn%3A113+or+cn%3A115+or+cn%3A128+or+cn%3A129+or+cn%3A145+or+cn%3A157+or+cn%3A174+or+cn%3A182+or+cn%3A192+or+cn%3A194+or+cn%3A195+or+cn%3A198+or+cn%3A205+or+cn%3A223+or+cn%3A232+or+cn%3A251+or+cn%3A255+or+cn%3A258+or+cn%3A263+or+cn%3A268+or+cn%3A278%29&order=set&as=grid&unique=cards). 8 missing for full set.
- [LCC] 7 new cards. [Scryfall list](https://scryfall.com/search?q=s%3ALCC+-is%3Areprint+%28cn%3A8+or+cn%3A9+or+cn%3A71+or+cn%3A80+or+cn%3A89+or+cn%3A90+or+cn%3A92%29&order=set&as=grid&unique=cards)

***
**Fixes**
- Fix [Ent's fury](https://scryfall.com/card/ltr/164/ents-fury) not applying power change before the fight.
- Fix missing Watchers on back face of dfc cards, causing Exceptions notably with some of the new Ojer.
- Fix [Magmatic Channeler](https://scryfall.com/card/znr/148/magmatic-channeler) not able to cast double faced cards properly.
- Rakshasa are no longer Cats, following the recent types changes.

***
**Client Features**
- Enabled LCI booster generation (still missing a few rares/mythics, but C/U are all there)
- Add [SPG] reprint variants

***
**AI**
- Improve the AI decisions casting Auras

***
**Miscellaneous, mostly for devs to keep track**
- Ongoing improvements of rules text, refactoring old code, and test coverage.
- Improve performance relative to Day/Night cycle, with targeting on large amount of permanent, and with cost tracking.

***
Thanks to JayDi85, theelk801, xenohedron, Susucr, jeffwadsworth, Grath for their contributions to this release.

All the changelog in the main post [[Release-changes]]