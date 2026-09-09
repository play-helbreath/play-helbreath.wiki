# Taming

**Taming** would turn a wild creature near a target into a follower. Helbreath never finishes that step. There is no **Taming** name on F8, no **TamingManual**, and the scan stops after it checks the creature’s band.

## How it would start

A target skill, same lock as [skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution). The target is a ground tile. Range is your mastery **÷ 12** (about **8** tiles at **100**). Players in that square are ignored.

Helbreath only reaches this scan from the same complete path as [fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing), so the target must also be **water**.

## Who can be taken

Your mastery **÷ 10** must be at least the creature’s band. A **Slime** needs **10**. A **Demon** needs **100**.

| Band | Mastery | Creatures |
| --- | --- | --- |
| 1 | 10 | **Slime**, **Giant-Ant** |
| 2 | 20 | **Amphis** |
| 3 | 30 | **Orc**, **Orc-Mage**, **Scorpion** |
| 4 | 40 | **Zombie** |
| 5 | 50 | **Skeleton** |
| 6 | 60 | **Clay-Golem**, **Stone-Golem** |
| 7 | 70 | **Troll** |
| 8 | 80 | **Cyclops**, **Hellbound** |
| 9 | 90 | **Orge**, **WereWolf**, **Liche** |
| 10 | 100 | **Demon**, **Unicorn**, and every other wild type |

A miss is silent. The creature stays hostile. Helbreath never prints a tame line and never changes the NPC.
