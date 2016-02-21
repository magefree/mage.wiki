### Release 1.4.9v0 (2016-02-21)

**NEW FUNCTIONS**

* You can specify a max % quit rate that players may not exceed to be able to join the table.
* Added possibility to size a lot of GUI elements in the preferences (new tab). Not finished yet, so still some elements (mainly buttons and icons) can't be sized.

**FIXES**

* Fixed a bug of CastOnlyDuringPhaseStepSourceEffect that allowed players to cast spells in not allowed phases/steps (e.g. Chaotic Strike and Aleatory).
* Prowl - Fixed that a Mutavault that did damage was not taken unto acount to fulfill the prowl condition.
* Flashback - Fixed that spells without mana costs (e.g. Ancestral Vision) wrongly could be cast by flashback.
* Overload - Fixed that cmc of spells cast with overload were calculated wrongly with the overload costs.
* Fixed that putting copies of a card to graveyard triggered abilities that should only trigger from cards (not copies of a card) to the graveyard.
* Improved mana source check (fixed that Simian Spirit Guide's mana could be used to cast Myr Superion).
* Fixed bug that request to show players hand did not work (thanks to derFeind for pointing out the cause).
* Fixed a bug of colorless mana (e.g. caused that Heartbeat of Spring did not work with Urza's lands).
* Fixed a bug of abilities that trigger if a player cycles a card causing a "Game exception occurred: java.util.NoSuchElementException" error.

**CARD FIXES**

* Containment Priest - Fixed that it also did exile permanents that entered the battlefield transformed and the transformed permanent was no creature (e.g. flipwalker).
* Despotic Scepter - Fixed tooltip text.
* Dust to Dust - Fixed tooltip text.
* Elder Mastery - Fixed that the triggered ability did only trigger for combat damage.
* Eldrazi Displacer - Fixed that there were not effect applied between exile and return effect.
* Eldrazi Mimic - Fixed that the P/T was not set if the triggering permanent left the battlefield meanwhile.
* Essence of the Wild - Fixed that the copy effect did not work correctly.
* Guilded Drake - Fixed that the sacrifice did not happen if the target creature for exchange is no longer a valid target during resolution.
* Holdout Settlement - Fixed that the second ability was not handled as mana ability.
* Joraga Auxiliary - Fixed that he could target itself with the support ability.
* Lymph Sliver - Fixed that the absorb ability was applied for every creature on the battlefield.
* Mayael's Aria - Fixed that only creatures with power 5 or greater got the +1/+1 counter.
* Nissa's Judgment - Fixed that the second ability was not handled targeted.
* Pemmin's Aura - Fixed wrong activation cost of last ability.
* Roiling Waters - Fixed tooltip text.
* Stinkdrinker Bandit - Fixed triggered ability only triggering for controlled creatures now
* Sweep Away - Fixed that it doesn't return to hand attacking creature..
* Sylvan Offering - Fixed that there were no tokens for the controller of the spell created.
* Willbender - Fixed that it wrongly could not target also abilities.

**Added cards (??)**
