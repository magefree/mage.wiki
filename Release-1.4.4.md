### Release 1.4.4v0 (2015-09-05)

**NEW FEATURES**

**FIXES**
* Fixed a bug of deck import not finding cards that were never included in regular core or expansion sets (e.g. Command Tower). The deck imports are now case insensitive (and so a little bit slower).
* Fixed wrong card numbers of some Fifthedition cards. Smoke, Stasis, SeaSerpent, Tsunami, Spirit Link, Mind Warp, Recall, Flare.
* Buyback - Fixed that the buyback spell with activated buyback returned also to hand if the spell fizzled or was countered.
* Phasing - Fixed that idirect phasing (attachments of permanents with phasing) were not phased out with the permanent they attached to.
* Commander - Fixed that a player has lost by commander damage was posted continuously to the game log while the multiplayer game was ongoing.
* Fixed that conditional mana (e.g. River of Tears) did not trigger mana adding effects like Vorinclex, Voice of Hunger.
* Fixed a bug that order of triggered abilities of tokens were not shown to human player and the UI was locked.
* Fixed some cards where effects for put into play tokens were not applied to all tokens if multiple tokens (e.g. caused by Doubling Season) were put into play.
* Lieutenant - Fixed that the Lieutenant effects were also applied if the commander was controlled by another player as the commander owner.
* Fixed that the new early way to add counters to permanents entering the battlefield (e.g. used for Undying and Persist) checked effects while the permanents was not already set to Zone battlefield. That caused e.g. the ability of Tatterkite not to work at that time.
* Split cards - Fixed a bug when split cards get copied (e.g. by Isochron Scepter) refering still to the copied card.
* Protection - Fixed that protection from spells is also checked for determining if a spell can be cast due to have a valid target available.
* Hideaway - Fixed a bug with playing lands from exile not working.
* Fixed a bug that ended continuous effects were not already removed before an aura enters the battlefield (e.g. Brago, King Eternal + Pentarch Ward combo).
* Supend - Fixed that the haste ability lasted also if a creature brought into play by supend if the creature left and returned the battlefield by another effect than suspend.
* Landfall - Fixed a bug that the check if a land was player did not work always correctly.

**CARD SPECIFIC FIXES**
* Aven Windreader - Fixed that the reveal ability did only show the card to the controller of the ability and that the card was removed from libraray instead only shown.
* Brimaz, King of Oreskos - Fixed that a attacker blocked by Brimaz was not able to set the damage assign order between Brimaz and cat tokens.
* Burning-Tree Shaman - Fixed target handling (using always the target from first time the ability triggered).
* Cabal Slaver - Fixed that the discard effect for damaged opponents did not work.
* Chain of Vapor - Fixed that the copied spell did nor work correctly.
* Deathbellow Raider - Fixed that attacking was not forced.
* Diluvian Primordial - Fixed that the spells cast were not moved to exile.
* Followed Footsteps - Fixed that the token copy was not working correctly if the target was already copying something (e.g. a Cryptoplasm).
* Goblin Recruiter - Fixed that the goblins cards put on top of the library were not revealed.
* Hazezon Tamar - Fixed that the token was wrongly created on the next upkeep instead of the next upkeep of the controller.
* Kira, Great Glass-Spinner - Some fixes to the triggered ability that controlled creatures gain.
* Leeching Bite - Fixed target handling to use correctly two target instances.
* Liliana, Defiant Necromancer - Fixed that the emblem ability did only trigger for controlled creatures dying instead correctly for all.
* Master of the Wild Hunt - Fixed that the damage that the controller of the targeted creature could assign was handled targeted and so hexproof could wrongly block that assignment.
* Marauding Maulhorn - Fixed that attacking was not forced.
* Megrim - Fixed target handling (using always the target from first time the ability triggered).
* Mighty Emergence - Fixed that the effect also worked for not controlled creatures.
* Mishra, Artificer Prodigy - Fixed that artifact put into play with it's triggered ability where wrongly handled face down.
* Molten Psyche - Fixed that abilities of permanents moved to library triggered from later card draw or putting cards into play.
* Momir Vig, Simic Visionary - Fixed, that the revealed card was wrongly moved to bottom of library if it's not creature instead of staying at top of library.
* Oblation - Fixed that abilities of the permanent moved to library triggered from later card draw.
* Oloro, Ageless Ascetic - Fixe dthat the life loss was wrongly dealt as damage to the opponents.
* Opalescence - Fixed that the dependent effect (613.7) Opalescence was applied before the effect of Enchanted Evening if Opalescence was cast earlier.
* Reciprocate - Fixed wrong casting cost.
* Rite of Passage - Fixed wrong tooltip text.
* Roiling Terrain - Fixed exception bug as it was cast.
* Spellskite - Fixed a bug of log message. Fixed a bug that multiple targets from different target instances could be changed with one activation.
* Terastodon - Fixed that the targets of the triggered ability were NOT handled targeted.
* The Great Aurora - Fixed that abilities of permanents moved to library triggered from later card draw or putting cards into play.
* Warp World - Fixed that abilities of permanents moved to library triggered from later card draw or putting cards into play.
* Wheel of Sun and Moon - Fixed a bug that happened as Wheel of Sun and Moon tried to move the card of a spell cast to the library.
* Wild Swing - Fixed random target selection.
* Winds of Change - Fixed wrong order hadling of moving cards to libraray and draw.

**Added cards ()**
