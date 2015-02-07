[[All release notes|Changes-of-dev-releases]]

### Release 1.3.dev 2014-11-29v10 (2015-01-23)


**FIXES**
* Fixed that devotion value was wrongly calculated with manifested/morphed creatures as beeing face up.
* Auras that enchant a card in a graveyard (e.g. Animate Dead) or a player are no longer attached to the first permanent on the battlefield. As long as they don't enchant a permanent on the battlefield they are in their own stack now.
* Fixed handling of enlarged view for manifested and morphed cards (shows manifest token image now, shows original card image if mouse wheel turned down, also on stack now for cards cast with morph).
* Fixed the TargetNonNasicLandPermanent class checking for name instead of subtype (concerned Ore Gorger, Tectonic Edge, Ravenous Baboons, Goblin Ruinblaster, Detritivore, Fissure Vent, Dust Bowl, Incendiary Command, Fulminator Mage).
* Commander format - Fixed that the commanders color identity was not correctly set for the mana replacement effect. Mana symbols from the rule text were not taken into account.
* Fixed some problems with Ferocious, were continuous effects check the Ferocious condition not only while the Ferocious resolved.
* Dash - Fixed that the return effect did also return the creature it it was already recast before end of turn.
* AI PLayer - Fixed a problem with targets of Venser, Shaper Savant.
* Fixed handling of morphed cards in exile zone.
* Fixed that Auras that were manifested had wrongly to select aura target.
* Annihilator - Fixed that the triggered ability did not resolve correctly, if the source was removed from battlefield before resolving.
* Fixed / reworked prevent damage by source effect (related to Burrenton Forge-Tender, Pay no Heed, Prahv, Spires of Order).
* Fixed handling of Split cards cast with Flashback (e.g. Snapcaster Mage) if not both sides had valid targets.
* Manifest - Fixed that turn face up costs of creatures with bestow were the bestow costs instead of the normal casting costs without bestow.
* Fixed that for "Shoal" spells a wrong CMC was calculated while on the stack, if alternate casting cost was used.

**CARD FIXES**

* Alchemist's Refuge - Fixed that the ability was restricted to creature cards instead of only nonland cards.
* Arcbond - Fixed that Arcbond fizzled if targeted creature died before arcbonds delayed triggered ability resolved.
* Cunning Strike - Fixed that double damage (2 x 2 to each target) was dealt.
* Fruit of the First Tree - Fixed that the life and card draw gained wronlgy the creature controller instead of Fruits controller.
* Jeskai Infiltrator - Fixed that Jeskai Infiltrator stayed wrongly on it's battlefield position after returning from exile.
* Order of Succession - Fixed multiplayer handling if player already lost or left.
* Pride of the Clouds - Fixed boost ability not counting only other creatures with flying.
* Profane Command - Fixed a bug that target of second mode was not set correctly.
* Putrit Imp - Fixed tooltip text for Threshhold.
* Rakshasa Vizier - Fixed that the ability also triggered for cards of other players.
* Rally the Ancestors - Fixed that creatures cards were moved to exile also if already in the graveyard.
* Rite of Undoing - Fixed that the first target could also be a non controlled permanent.
* Simic Charm - Fixed wrong color setting.
* Skaab Ruinator - Fixed that casting from graveyard was implemented as activated ability instead of casting creature spell (that prevented the use of Ancient Ziggurat for casting from graveyard).
* Stasis - Fixed that all untap actions were replaced instead of only the untap step of players.
* Sultai Emissary - Fixed wrong collectors number leading to wrong image download. Delete wrong image manually to download the correct image.
* Write into Being - Fixed that the other card could not be kept on top of library.

**Added cards (28)**


