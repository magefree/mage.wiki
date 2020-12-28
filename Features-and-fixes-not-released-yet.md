Useful pages:
* [Commits history page](https://github.com/magefree/mage/commits/master) with full details on changes;
* [Releases page](https://github.com/magefree/mage/releases/)  with downloadable files and documentation.

## New modes

## Other
* AI: fixed that computer can freeze the server in Momir Format games (#7014);
* Game: added sample decks from 2020 Commander precon (#7300, see \xmage\mage-client\sample-decks\ folder);
* AI: improved game performance by x10 for cards with target amount (example: Inferno Titan, see #6330);
* GUI: fixed that cast/played card can be visible in hand zone until end of the game or re-connect (#7297);
* GUI: fixed that abilities and triggers on the stack were not highlighted as valid target;

## Abilities fixes

## Cards fixes
* Vorinclex, Voice of Hunger - fixed that untap effect don't work after controller leaves the game (#6997);
* Emberwilde Captain - fixed that damage trigger doesn't work on monarch condition (#7265);
* Archive Trap - fixed that it doesn't apply alternative cost after searched library (#7274);
* Halana, Kessig Ranger - fixed that it doesn't do damage on trigger (#7286);
* Naked Singularity, Reality Twist - fixed rollback error on disconnect while choosing mana color (#7296);
* Backlash - fixed that it deals damage from source instead from target permanent (#7211);
* Court of Ambition - fixed wrong discard effect and improved logic for AI (#7263);
* Vivien, Monsters' Advocate - fixed that it allows to skip counter part of the effect (#7264);
* Wheel of Misfortune - fixed that it shows wrong chooses in game logs (#7292);
* Szat's Will - fixed that it creates 1 token instead highest power (#7295);
* Archelos, Lagoon Mystic - fixed broken ETB effect (#7283);
* Ashen Rider - fixed that the dies trigger triggers if it was copied by other creatures like Volrath the Shapestealer (#7107);
