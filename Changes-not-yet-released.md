## Release 1.0.3 dev
### Fixes
**General**
* The windows start .bat files are updated to check also for the default JRE7 directory and to use it if no JRE6 directory exists. 

**Online play**

**Game**
* Fixed a bug in FFA games if player has lost and had cards in exile zones causing NPE.
* Fixed a bug that amount of life gain was not always correct for dependant effects.
* Fixed a bug that sometimes cards with transform kept shown on the stack for the rest of the game.

**AI**

**Abilities/Effects**


**Cards**
* Augur of Bolas - Fixed that the cards were not returned to the bottom of the library.
* Breaking // Entering - Fixed wrong casting costs.
* Crypt Incursion - Fixed that ot exiled all non creature cards instead of creature cards and giving life to target player instead controller.
* Cloudstone Curio -Fixed bug that it also triggered for opponents permanents entering the battlefield.
* Copperline George - Fixed wrong tooltip rule text.
* Council of the Absolute- Fixed a bug allowing it to select all card names instead the correct not land and not creature names.
* Debt to the Deathless - Fixed bug that it was only dealing 1 * X damage instead of 2 * X.
* Deputy of Acquittals - Fixed that it could target any creature instead of only controlled creatures.
* Gnat Miser's - Fixed wrong casting cost from {U} to {B}.
* Hired Torturer - Fixed missing tap source cost.
* Howlpack Alpha - Fixed that it giving its boost also if not the active face.
* Lodestone Myr - Fixed allowing only to target creature artifacts instead of all controlled artifacts.
* Martial Glory - Added missing effects.
* Melek, Izzet Paragon - Fixed bug allowing it to cast sorceries that shouldn't be castable with Melek.
* Myr Galvanizer - Fixed wrong tooltip rule text.
* Patron of Kitsune - Fixed wrong toughness.
* Predator's Rapport - Fixed that it only gains life equal to creature's power instead power plus toughness.
* Sage's Row Denizen - Fixed bug triggering for all instead of controlled creatures entering the battlefield.
* Species Gorger - Fixed bug where the target was not set ro required.
* Tribute to Hunger - Fixed that target was not required.
* Warped Physique - Fixed bug that it was giving +x/+x instead of +x/-x.
* Wayfaring Temple - Fixed that P/T was not set correctly.
* Werewolf Ransacker - Fixed wrong tooltip rule text.
* Zhur-Taa Druid -Fixed bug that it was dealing 2 damage to opponents instead of the correct 1 damage.
 

### Enhancements
**General**

**Online Play**

**Card Editor**

**Game**

**Newly supported keywords**
* Evoke
* Haunt

**Example Decks**
* More sample decks.

**Cards**
* Sphinx of Uthuun - Uses better select pile dialog now.

**Added cards (54)**
 * GPT: [Absolver Thrull](http://magiccards.info/query?q=Absolver Thrull); [Belfry Spirit](http://magiccards.info/query?q=Belfry Spirit); [Blind Hunter](http://magiccards.info/query?q=Blind Hunter); [Exhumer Thrull](http://magiccards.info/query?q=Exhumer Thrull); [Graven Dominator](http://magiccards.info/query?q=Graven Dominator); [Orzhov Euthanist](http://magiccards.info/query?q=Orzhov Euthanist); [Orzhov Pontiff](http://magiccards.info/query?q=Orzhov Pontiff); [Stitch in Time](http://magiccards.info/query?q=Stitch in Time)
 * CMD: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Faultgrinder](http://magiccards.info/query?q=Faultgrinder); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Shriekmaw](http://magiccards.info/query?q=Shriekmaw); [Spitebellows](http://magiccards.info/query?q=Spitebellows)
 * MRD: [Damping Matrix](http://magiccards.info/query?q=Damping Matrix)
 * SHM: [Prismatic Omen](http://magiccards.info/query?q=Prismatic Omen)
 * LRW: [AEthersnipe](http://magiccards.info/query?q=AEthersnipe); [Briarhorn](http://magiccards.info/query?q=Briarhorn); [Cloudthresher](http://magiccards.info/query?q=Cloudthresher); [Dawnfluke](http://magiccards.info/query?q=Dawnfluke); [Faultgrinder](http://magiccards.info/query?q=Faultgrinder); [Glarewielder](http://magiccards.info/query?q=Glarewielder); [Ingot Chewer](http://magiccards.info/query?q=Ingot Chewer); [Inner-Flame Acolyte](http://magiccards.info/query?q=Inner-Flame Acolyte); [Mournwhelk](http://magiccards.info/query?q=Mournwhelk); [Mulldrifter](http://magiccards.info/query?q=Mulldrifter); [Shriekmaw](http://magiccards.info/query?q=Shriekmaw); [Wispmare](http://magiccards.info/query?q=Wispmare)
 * 5DN: [Grinding Station](http://magiccards.info/query?q=Grinding Station); [Krark-Clan Ironworks](http://magiccards.info/query?q=Krark-Clan Ironworks)
 * JUD: [Krosan Verge](http://magiccards.info/query?q=Krosan Verge)
 * PC2: [Krosan Verge](http://magiccards.info/query?q=Krosan Verge); [Pollenbright Wings](http://magiccards.info/query?q=Pollenbright Wings); [Sai of the Shinobi](http://magiccards.info/query?q=Sai of the Shinobi)
 * HOP: [Briarhorn](http://magiccards.info/query?q=Briarhorn)
 * RAV: [Pollenbright Wings](http://magiccards.info/query?q=Pollenbright Wings); [Terrarion](http://magiccards.info/query?q=Terrarion)
 * ALA: [Minion Reflector](http://magiccards.info/query?q=Minion Reflector); [Sedraxis Specter](http://magiccards.info/query?q=Sedraxis Specter); [Sigil Blessing](http://magiccards.info/query?q=Sigil Blessing); [Stoic Angel](http://magiccards.info/query?q=Stoic Angel); [Thoughtcutter Agent](http://magiccards.info/query?q=Thoughtcutter Agent)
 * USG: [Thran Quarry](http://magiccards.info/query?q=Thran Quarry)
 * MOR: [Cloak and Dagger](http://magiccards.info/query?q=Cloak and Dagger); [Diviner's Wand](http://magiccards.info/query?q=Diviner's Wand); [Meadowboon](http://magiccards.info/query?q=Meadowboon); [Nevermaker](http://magiccards.info/query?q=Nevermaker); [Obsidian Battle-Axe](http://magiccards.info/query?q=Obsidian Battle-Axe); [Offalsnout](http://magiccards.info/query?q=Offalsnout); [Reveillark](http://magiccards.info/query?q=Reveillark); [Slithermuse](http://magiccards.info/query?q=Slithermuse); [Spitebellows](http://magiccards.info/query?q=Spitebellows); [Thornbite Staff](http://magiccards.info/query?q=Thornbite Staff); [Veteran's Armaments](http://magiccards.info/query?q=Veteran's Armaments); [Walker of the Grove](http://magiccards.info/query?q=Walker of the Grove)

