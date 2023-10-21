Keeping a changelog since last version [1.4.52-V6-beta1](https://github.com/magefree/mage/releases/tag/1.4.52-V6-beta1), up to commit [c1ba](https://github.com/magefree/mage/commit/c1ba45b4bbe8b5c6228ac2945ad9e678e3c133a0):

***
**New Cards**

- [LEA] [Chaos Orb](https://scryfall.com/card/2ed/236/chaos-orb). The card has been errated to work without any dexterity. [#11306](https://github.com/magefree/mage/pull/11306)
- [LEG] [Takklemaggot](https://scryfall.com/card/leg/119/takklemaggot). [833d](https://github.com/magefree/mage/commit/833d2097956082bc8411b6d051fe807bedb8af4a)
- [PHPR] [Sewers of Estark](https://scryfall.com/card/phpr/2/sewers-of-estark). [1c76](https://github.com/magefree/mage/commit/1c76f79fb670172fd55bc7a1add334ffac03e5a9)
- [VIS] [Matopi Golem](https://scryfall.com/card/vis/150/matopi-golem). [#11323](https://github.com/magefree/mage/pull/11323)
- [CLB] [Aboleth Spawn](https://scryfall.com/card/clb/662/aboleth-spawn). [#9857](https://github.com/magefree/mage/pull/9857)
- [WHO] (34 for now) new cards. [Scryfall list](https://scryfall.com/search?q=set%3AWHO+%28cn%3D1+or+cn%3D3+or+cn%3D5+or+cn%3D22+or+cn%3D23+or+cn%3D27+or+cn%3D34+or+cn%3D36+or+cn%3D45+or+cn%3D47+or+cn%3D56+or+cn%3D57+or+cn%3D58+or+cn%3D60+or+cn%3D78+or+cn%3D83+or+cn%3D95+or+cn%3D105+or+cn%3D106+or+cn%3D108+or+cn%3D120+or+cn%3D127+or+cn%3D130+or+cn%3D133+or+cn%3D138+or+cn%3D139+or+cn%3D148+or+cn%3D151+or+cn%3D154+or+cn%3D155+or+cn%3D163+or+cn%3D165+or+cn%3D169+or+cn%3D183%29&unique=cards&as=grid&order=name)
- [LCI] [The Skullspore Nexus](https://scryfall.com/card/lci/212/the-skullspore-nexus). [#11327](https://github.com/magefree/mage/pull/11327)
- [PIP] (5 for now) new cards. [Scryfall list](https://scryfall.com/search?q=set%3APIP+%28cn%3D3+or+cn%3D16+or+cn%3D37+or+cn%3D134+or+cn%3D137%29&unique=cards&as=grid&order=name)

***
**Fixes**

- Fix and cleanup [Dueling Grounds](https://scryfall.com/card/inv/245/dueling-grounds). It is per combat instead of per turn. [e1ed](https://github.com/magefree/mage/commit/e1ed85e306924997578248801599e450a73269c5)
- Fix [Kogla, the Titan Ape](https://scryfall.com/card/iko/162/kogla-the-titan-ape) fightning being non mandatory [2ce4](https://github.com/magefree/mage/commit/2ce4e8e8a9ea0a27c62aa786ee11a31c65a7f648)
- Fix [5 cards](https://scryfall.com/search?q=%21%22BlessingOfFrost%22or%21%22FeastOfTheVictoriousDead%22or%21%22StumpsquallHydra%22or%21%22VastwoodHydra%22or%21%22AwakentheMaelstrom%22&unique=cards&as=grid&order=name) distributing counters without targeting. Some wrongly allowed no counters to be distributed although it was possible to distribute, and a couple of them were entirely broken never distributing counters. [#11298](https://github.com/magefree/mage/pull/11298)
- Fix [Zurgo and Ojutai](https://scryfall.com/card/mom/258/zurgo-and-ojutai) mistakenly triggering on non-combat damage. [3658](https://github.com/magefree/mage/commit/3658dc00cba602a24d68e110596cba1902fa2832)
- Fix an error that could be caused by [Goldberry, River-Daughter](https://scryfall.com/card/ltr/52/goldberry-river-daughter). [18f6](https://github.com/magefree/mage/commit/18f6aea63253847c3013a5d5d8831f75e5e47975)
- Fix an error in the code of [Guardian Beast](https://scryfall.com/card/arn/26/guardian-beast). [d617](https://github.com/magefree/mage/commit/d6171e20a21cd8741f322bb612947c86af6134d7)
- Fix an error in the code of [Prismatic Piper](https://scryfall.com/card/cmm/1/the-prismatic-piper) and the other similar effects. [c148](https://github.com/magefree/mage/commit/c148e2f5d7559300a26c98f48ddcc238a09a1b7c)
- Fix an error when there is no counter to move from [Agent's Toolkit](https://scryfall.com/card/ncc/66/agents-toolkit). [c1ba](https://github.com/magefree/mage/commit/c1ba45b4bbe8b5c6228ac2945ad9e678e3c133a0)

***
**Miscellaneous, mostly for devs to keep track**

- Ongoing effort on refactoring and card rules correctness of existing code.
- Travis & the maven test suite have seen config changes to be cleaner. [#11321](https://github.com/magefree/mage/pull/11321)
- Added set files for [PIP]

***
Thanks to JayDi85, xenohedron, theelk801, Rowan-Gudmundsson, Susucre, PurpleCrowbar, Codermann63, [Add more] for their contributions to this release.

***
Previous changelogs, starting from Sept 2023:
- [1.4.52‐V6‐beta1](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V6%E2%80%90beta1)
- [1.4.52‐V5‐beta9](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V5%E2%80%90beta9)
- [1.4.52‐V5‐beta8](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V5%E2%80%90beta8)