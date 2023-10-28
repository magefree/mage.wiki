Keeping a changelog since last version [1.4.52-V6-beta2](https://github.com/magefree/mage/releases/tag/1.4.52-V6-beta2), up to commit [92a4](https://github.com/magefree/mage/commit/92a4f41b2b8617d64e7bd46a68426a2359647fb4):

***
**New Cards**

- [MIR] [Teferi's Imp](https://scryfall.com/card/mir/98/teferis-imp), [Spatial Binding](https://scryfall.com/card/mir/284/spatial-binding)
- [WTH] [Ertai's Familiar](https://scryfall.com/card/wth/38/ertais-familiar)
- [40K] [Anrakyr the Traveler](https://scryfall.com/card/40k/28/anrakyr-the-traveller)
- [WHO] [Dinosaurs on a Spaceship](https://scryfall.com/card/who/122/dinosaurs-on-a-spaceship), [Gallifrey Council Chamber](https://scryfall.com/card/who/188/gallifrey-council-chamber), [Twice Upon a Time](https://scryfall.com/card/who/61/twice-upon-a-time-unlikely-meeting), [Impending Flux](https://scryfall.com/card/who/87/impending-flux)
- [LCI] [48 new cards](https://scryfall.com/search?q=s%3Dlci+%28cn%3D14+or+cn%3D17+or+cn%3D19+or+cn%3D21+or+cn%3D24+or+cn%3D25+or+cn%3D26+or+cn%3D28+or+cn%3D34+or+cn%3D36+or+cn%3D38+or+cn%3D50+or+cn%3D52+or+cn%3D53+or+cn%3D77+or+cn%3D78+or+cn%3D84+or+cn%3D116+or+cn%3D119+or+cn%3D137+or+cn%3D150+or+cn%3D152+or+cn%3D178+or+cn%3D179+or+cn%3D189+or+cn%3D196+or+cn%3D203+or+cn%3D207+or+cn%3D208+or+cn%3D219+or+cn%3D221+or+cn%3D224+or+cn%3D225+or+cn%3D227+or+cn%3D231+or+cn%3D237+or+cn%3D238+or+cn%3D239+or+cn%3D243+or+cn%3D247+or+cn%3D262+or+cn%3D265+or+cn%3D266+or+cn%3D273+or+cn%3D274+or+cn%3D275+or+cn%3D276+or+cn%3D277+or+cn%3D281%29&order=set)
- [PIP] [Alpha Deathclaw](https://scryfall.com/card/pip/91/alpha-deathclaw), [V.A.T.S.](https://scryfall.com/card/pip/50/vats)

***
**Fixes**
- Fix a cost reduction bug that did came back on [The Great Henge](https://scryfall.com/card/cmm/294/the-great-henge) and was new for [The Skullspore Nexus](https://scryfall.com/card/lci/212/the-skullspore-nexus) when casting it and not being the card owner.
- Fix [Rose Tyler](https://scryfall.com/card/who/5/rose-tyler) counting all other permanents on its triggers, even those without Time Counters on them.
- Fix [Tyranid Harridan](https://scryfall.com/card/40k/144/tyranid-harridan) not triggering properly on other tyrannids.
- Fix [Time Out](https://scryfall.com/card/und/28/time-out) and [Quarry Colossus](https://scryfall.com/card/jou/22/quarry-colossus) putting the card one card less deep than expected.
- Fix [Zirda, the Dawnwaker](https://scryfall.com/card/iko/233/zirda-the-dawnwaker) not checking its companion requirement properly.
- Fix [Arcane Proxy](https://scryfall.com/card/bro/75/arcane-proxy) not casting the copy for free.
- Fix [Bonepicker Skirge](https://scryfall.com/card/one/86/bonepicker-skirge) not gaining lifelink.

***
**Minor changes**
- Unban Chaos Orb in Old School formats (it is restricted)
- Booster collation setup for [MBS]

***
**Miscellaneous, mostly for devs to keep track**
- Ongoing improvements of rules text and test coverage.
- Refactored Explore Ability for the new use cases.
- Improvements on selection for `TargetAmount` [#11341](https://github.com/magefree/mage/pull/11341)
- Refactor code for effects that make players choose modes [b7ce](https://github.com/magefree/mage/commit/b7ce9c80f063f6ac090cfea4917b216d56b7a9fb)

***
Thanks to JayDi85, theelk801, xenohedron, Susucr, ssk97, gravitybone, Aquid, and nikospara for their contributions to this release.

***
Previous changelogs, starting from Sept 2023:
- [1.4.52‐V6‐beta2](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V6%E2%80%90beta2)
- [1.4.52‐V6‐beta1](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V6%E2%80%90beta1)
- [1.4.52‐V5‐beta9](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V5%E2%80%90beta9)
- [1.4.52‐V5‐beta8](https://github.com/magefree/mage/wiki/Changelog-1.4.52%E2%80%90V5%E2%80%90beta8)