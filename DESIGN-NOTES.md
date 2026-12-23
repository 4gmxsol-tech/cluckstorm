# CLUCKSTORM design notes

## Why the campaign is twenty levels (23 Dec 2026)

The campaign was built out to forty levels. Automated playtesting could only clear levels 1 to 19, plus the two that became the finale, and the wall was not the rooster.

The real bug: hen health is a flat 30 for the whole campaign, while enemy damage scales to about 2.4x by level 40. A hen goes down in three hits at level 22, and hens only get back up at wave clear, never inside a wave. A level is lost when all six are down at once, so from level 22 on the game was asking one player to protect six 30-health birds from six or more foxes hitting for 14 to 20 each, three waves running.

Two automated players were tested: a close-range brawler and a kiting player that kept moving, orbited the flock, targeted swooping drones first and dashed out of crowds. The kiting player cleared nothing at all and several of its runs ended with the rooster alive at 37 to 75 health and the flock gone. Dodging cannot fix a durability mismatch.

The cut: levels 1 to 19 kept as they were, the old level 21 (ASHES) renumbered to 20 as the finale with the boss settings from level 12, which is a fight the harness clears reliably. Copy says 20 LEVELS.

## To bring the back half back later

Scale hen health with the level (or with the enemy damage multiplier) so the flock stays a fixed number of hits from going down. That is the one change that would make levels past 20 fair. Tuning enemy damage and simultaneous-enemy caps, which was tried first, only shifted how fast the flock died.