Keeping track here of changes done in master since last release (up to [3429](https://github.com/magefree/mage/commit/342979a55a1f850d8af2eedf0c615ba9f26c9214)).

Aim is to be understandable for a user with no programming background, while still helping developers to keep up with the changes.

**Key change**
- Network handling client-side has been reworked for better synchronicity with server. This should fix various situations where client is stuck, a particularly noticeable one being the panel for trigger ordering not appearing. [3429](https://github.com/magefree/mage/commit/342979a55a1f850d8af2eedf0c615ba9f26c9214)

**New Card(s)**
- [CMB1]: [Mirrored Lotus](https://scryfall.com/card/cmb1/107/mirrored-lotus) [#11165](https://github.com/magefree/mage/pull/11165)

**Bug Fixes**:
- Keyword: [Bestow](https://scryfall.com/search?q=o%3Abestow) was not set properly as an alternative cast method [5f15](https://github.com/magefree/mage/commit/5f15e962da785f2996a115370463eb658a078525)
- Fix [The Great Henge](https://scryfall.com/card/cmm/294/the-great-henge) cost reduction not right when cast by another player than its owner [#11172](https://github.com/magefree/mage/pull/11172). Other cards with similar issue have been identified [#11166](https://github.com/magefree/mage/issues/11166)
- Fix [Brine Comber](https://scryfall.com/card/vow/233/brine-comber-brinebound-gift) not triggering out of [Disturb Auras](https://scryfall.com/search?q=o%3Adisturb+t%3Aaura&unique=cards&as=grid&order=name) [#11170](https://github.com/magefree/mage/pull/11170). Other cards with the potential to have similar issue have been identified [#11174](https://github.com/magefree/mage/issues/11174)
- Fix [Brenard, Ginger Sculptor](https://scryfall.com/card/woc/27/brenard-ginger-sculptor) tokens not being food [#11176](https://github.com/magefree/mage/issues/11176). Multiple additional Subtypes are now supported with `CreateTokenCopyTargetEffect`.
- Fix [High Alert](https://scryfall.com/card/rna/182/high-alert) and a few similar effects affecting opponents creatures too [#11179](https://github.com/magefree/mage/issues/11179). A new class `CombatDamageByToughnessControlledEffect` now complements `CombatDamageByToughnessAllEffect`.

**Miscellaneous**:
- Code refactor & cleanup: [4e77](https://github.com/magefree/mage/commit/4e77ccb38110a4b2820a632d30f591eaa7281c7f) [0bb8](https://github.com/magefree/mage/commit/0bb837cbe5d9940b133b728af6b3f9de78e44485) [1152](https://github.com/magefree/mage/commit/11528e7d358a54eee18c65ac4eec983bdcae0f93) [9b63](https://github.com/magefree/mage/commit/9b634d44c67fcfde75ec888ce976570dbda4f088)
- Card: [Capital Offense](https://scryfall.com/card/ust/52/capital-offense) has been improved performance-wise  [66d1](https://github.com/magefree/mage/commit/66d132776e7b5781ad2519786205dfd05e87243e)
- Verify Tests: Improvement on rules retrieval from mtgjson data [bcea](https://github.com/magefree/mage/commit/bcea598fbd70a3276a8f041ddeec7465b9cc8d0b)
- Launcher: now supports `-Dxmage.testMode=true` in server settings to enable test mode. [c515](https://github.com/magefree/mage/commit/c515ff383ce17ab26b669c24d68befa1703ce76c)
- Launcher: now supports `-Dxmage.badconnection` to simulate bad network. [3429](https://github.com/magefree/mage/commit/342979a55a1f850d8af2eedf0c615ba9f26c9214)
- Card Text fixes: [230f](https://github.com/magefree/mage/commit/230fb3e060413ad2778b9d87372d8ed8a5ff6551), [8776](https://github.com/magefree/mage/commit/877651deee6c609dfdda0151cd2c5cc2a80ab89a)
- Card Test Framework: add Emblem testing through new method `addEmblem` [#11164](https://github.com/magefree/mage/pull/11164)
- Kaladesh Inventions [MPS] and Amonkhet Invocations [MP2] cards are now of Special Rarity instead of Mythic. [8eb2](https://github.com/magefree/mage/commit/8eb29c8af15d96b9facbf996cc4a7f0791c01466)

Thanks to JayDi85, xenohedron, Susucr, [add more as more contributors] for theirs contributions.