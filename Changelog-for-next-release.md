Keeping a changelog since last version [1.4.52-V6-beta4](https://github.com/magefree/mage/releases/tag/1.4.52-V6-beta4), up to commit [8895](https://github.com/magefree/mage/commit/8895b6341609b9cea2dfefbc1f7c0d76b0e9b567):

***
**New Cards**

- [WHO] [The Master Multiplied](https://scryfall.com/card/who/146/the-master-multiplied)
- [LCI] 98 new cards. [Scryfall list](https://scryfall.com/search?q=s%3ALCI+-is%3Areprint+%28cn%3A6+or+cn%3A8+or+cn%3A10+or+cn%3A16+or+cn%3A20+or+cn%3A30+or+cn%3A32+or+cn%3A33+or+cn%3A42+or+cn%3A44+or+cn%3A49+or+cn%3A51+or+cn%3A58+or+cn%3A59+or+cn%3A62+or+cn%3A63+or+cn%3A65+or+cn%3A68+or+cn%3A74+or+cn%3A76+or+cn%3A79+or+cn%3A83+or+cn%3A86+or+cn%3A87+or+cn%3A88+or+cn%3A91+or+cn%3A92+or+cn%3A93+or+cn%3A95+or+cn%3A97+or+cn%3A98+or+cn%3A102+or+cn%3A103+or+cn%3A105+or+cn%3A107+or+cn%3A120+or+cn%3A121+or+cn%3A122+or+cn%3A123+or+cn%3A124+or+cn%3A125+or+cn%3A127+or+cn%3A131+or+cn%3A133+or+cn%3A134+or+cn%3A139+or+cn%3A141+or+cn%3A143+or+cn%3A146+or+cn%3A147+or+cn%3A148+or+cn%3A153+or+cn%3A155+or+cn%3A156+or+cn%3A161+or+cn%3A162+or+cn%3A164+or+cn%3A165+or+cn%3A171+or+cn%3A173+or+cn%3A176+or+cn%3A180+or+cn%3A181+or+cn%3A183+or+cn%3A184+or+cn%3A186+or+cn%3A187+or+cn%3A191+or+cn%3A197+or+cn%3A204+or+cn%3A206+or+cn%3A211+or+cn%3A213+or+cn%3A215+or+cn%3A217+or+cn%3A220+or+cn%3A222+or+cn%3A226+or+cn%3A228+or+cn%3A233+or+cn%3A234+or+cn%3A235+or+cn%3A236+or+cn%3A240+or+cn%3A241+or+cn%3A242+or+cn%3A249+or+cn%3A250+or+cn%3A252+or+cn%3A254+or+cn%3A256+or+cn%3A257+or+cn%3A261+or+cn%3A264+or+cn%3A270+or+cn%3A271+or+cn%3A272+or+cn%3A280+or+cn%3A282+or+cn%3A283+or+cn%3A284%29&order=set&as=grid&unique=cards)
- [LCC] 4 new cards. [Scryfall list](https://scryfall.com/search?q=set%3Alcc+%28cn%3D76+or+cn%3D79+or+cn%3D96+or+cn%3D97%29&order=set&as=grid&unique=cards)

***
**Fixes**
- Fix [Fateful Absence](https://scryfall.com/card/mid/18/fateful-absence) not firing the investigate event (was creating the Clue token directly).
- Fix [You Cannot Pass](https://scryfall.com/card/ltr/38/you-cannot-pass!) letting the balrog pass. [#11349](https://github.com/magefree/mage/issues/11349)
- Fix [+2 Mass](https://scryfall.com/card/afr/1/+2-mace) being a pain for text parsing, as usual. It should now be possible to import it from mtga format.
- Fix Learn mechanic, that mistakenly allowed to get Lessons in exile.
- Fix [Bösium Strip](https://scryfall.com/card/wth/147/b%C3%B6sium-strip) not exiling the card properly
- Fix choosing modes in some wrong cases. Include restoring [Gala Greeter](https://scryfall.com/card/snc/148/gala-greeters)/[Galadriel, Light of Valinor](https://scryfall.com/card/ltc/498/galadriel-light-of-valinor) to being reset each turn.
- Fix [Temple of Power](https://scryfall.com/card/lci/158/ojer-axonil-deepest-might-temple-of-power) causing Exception on emblem dealing damage.


***
** Client changes **
- QOL: Improve trigger auto ordering and aura attachment. [#10648](https://github.com/magefree/mage/pull/10648)
- GUI: Improve Multi Amount panel. [81d4](https://github.com/magefree/mage/commit/81d44e615f1058f1c966e59c7f2516c0eb78200c)

***
** AI **
- Fix AI not respecting [Night Soil](https://scryfall.com/card/c13/158/night-soil) restriction of "same graveyard"
- Hopefully fix AI causing an exception on casting [Suffer the Past](https://scryfall.com/card/c21/155/suffer-the-past) with invalid X

***
**Miscellaneous, mostly for devs to keep track**
- Ongoing improvements of rules text, refactoring old code, and test coverage.
- Add new Cheats to Server test mode, to quickly add cards in hand / add basic lands in play

***
Thanks to JayDi85, theelk801, xenohedron, Susucr, Shashakar, bobwoco, jeffwadsworth, ssk97, alexander-novo for their contributions to this release.

All the changelog in the main post [[Release-changes]]