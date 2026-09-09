# Quests

This is every William mission in World mission list (**84** rows). IDs **1–34** and **41–90**. **35–40** are empty.

The giver is always `from` **4**. For starts, see [quest givers](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-givers). For stages, see [NPC quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-quests). For gates, see [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility). For work, see [quest objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-objectives). For pay, see [quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-rewards).

## How to read a row

| Column | Meaning |
| --- | --- |
| ID | Aresden / Elvine pair |
| Kind | Type **1** hunt, **7** observe, **10** Crusade |
| Level | Inclusive band |
| Work | Slay count and type, or the observe tile |
| Map | Required target map. For observation areas, see [quest location](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-location) |

Every row: skill **−1**, time **−1**, response **1**. Hunts ask contribution floor **0**. Observe floors are **70** / **80** / **90**. You may hold **one**.

Type **14** is `Orc` and `Orc-Mage`. A slay of that type counts either name.

## Kinds

| Kind | Rows | What Talk prints | Details |
| --- | ---: | --- | --- |
| Hunt | **76** | **Objective: slay N Name** | [Quest objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-objectives) |
| Observe | **6** | **Objective: Observe the enemy** | [Quest objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-objectives) |
| Crusade | **2** | **Operation plan: Enemy rear invasion** | [Quest objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-objectives) |

Helbreath picks **one** matching row at random.

## Everyday hunts

| ID | Level | Slay | Maps |
| --- | --- | --- | --- |
| **1** / **2** | 11–20 | **20** Cat | `arefarm` / `elvfarm` |
| **3** / **4** | 11–20 | **30** Slime | `arefarm` / `elvfarm` |
| **5** / **6** | 11–20 | **15** Giant-Ant | `arefarm` / `elvfarm` |
| **7** / **8** | 20–40 | **25** Scorpion | `arefarm` / `elvfarm` |
| **9** / **10** | 20–40 | **30** Amphis | `arefarm` / `elvfarm` |
| **11** / **12** | 20–40 | **30** type **14** | `arefarm` / `elvfarm` |
| **13** / **14** | 40–50 | **35** type **14** | `aresden` / `elvine` |
| **15** / **16** | 40–50 | **30** Scorpion | `aresden` / `elvine` |
| **17** / **18** | 40–50 | **25** Skeleton | `huntzone2` / `huntzone1` |
| **19** / **20** | 50–70 | **30** Skeleton | `middled1n` / `middled1n` |
| **21** / **22** | 50–70 | **20** Stone-Golem | `huntzone2` / `huntzone1` |
| **23** / **24** | 70–80 | **25** Rudolph | `huntzone2` / `huntzone1` |
| **25** / **26** | 80–90 | **15** Troll | `areuni` / `elvuni` |
| **27** / **28** | 80–90 | **30** Clay-Golem | `middled1n` / `middled1n` |
| **43** / **44** | 90–100 | **20** Giant-Frog | `middled1n` / `middled1n` |
| **45** / **46** | 90–100 | **20** Troll | `areuni` / `elvuni` |
| **47** / **48** | 100–110 | **20** Cyclops | `2ndmiddle` / `2ndmiddle` |
| **49** / **50** | 100–110 | **25** Troll | `areuni` / `elvuni` |
| **51** / **52** | 110–120 | **25** Cyclops | `2ndmiddle` / `2ndmiddle` |
| **53** / **54** | 110–120 | **15** Cannibal-Plant | `areuni` / `elvuni` |
| **55** / **56** | 120–130 | **15** Orge | `huntzone4` / `huntzone3` |
| **57** / **58** | 120–130 | **30** Troll | `huntzone4` / `huntzone3` |
| **59** / **60** | 130–140 | **20** Mountain-Giant | `huntzone4` / `huntzone3` |
| **61** / **62** | 130–140 | **15** Orge | `dglv3` / `dglv3` |
| **63** / **64** | 140–150 | **20** Orge | `toh1` / `toh1` |
| **65** / **66** | 140–150 | **15** Liche | `dglv3` / `dglv3` |
| **67** / **68** | 140–150 | **18** WereWolf | `huntzone4` / `huntzone3` |
| **69** / **70** | 140–150 | **20** Stalker | `middleland` / `middleland` |
| **71** / **72** | 150–160 | **20** DireBoar | `icebound` / `icebound` |
| **73** / **74** | 150–160 | **30** Dark-Elf | `toh1` / `toh1` |
| **75** / **76** | 160–170 | **10** Demon | `dglv4` / `dglv4` |
| **77** / **78** | 160–170 | **15** Ettin | `huntzone4` / `huntzone3` |
| **79** / **80** | 160–170 | **18** Frost | `icebound` / `icebound` |
| **81** / **82** | 170–180 | **22** Liche | `dglv4` / `dglv4` |
| **83** / **84** | 170–180 | **15** Demon | `dglv4` / `dglv4` |
| **85** / **86** | 170–180 | **13** Gagoyle | `toh3` / `toh3` |
| **87** / **88** | 170–180 | **20** Ettin | `huntzone4` / `huntzone3` |
| **89** / **90** | 170–180 | **22** Frost | `icebound` / `icebound` |

Level **1–10** has no hunt. Level **181+** has no hunt.

Odd ID is Aresden (side **1**). Even ID is Elvine (side **2**).

## Observe

Level **50–300**. Contribution floor **70**, **80**, or **90**. Range **3**. Aresden walks Elvine. Elvine walks Aresden.

| ID | Floor | Map | Tile |
| --- | ---: | --- | --- |
| **29** | 70 | `elvine` | **166, 136** |
| **30** | 70 | `aresden` | **244, 136** |
| **31** | 80 | `elvine` | **200, 193** |
| **32** | 80 | `aresden` | **218, 180** |
| **33** | 90 | `elvine` | **202, 108** |
| **34** | 90 | `aresden` | **179, 97** |

## Crusade rear invasion

Assign type **1**. Level **31–120**. Never turned in. The jump is the reward. Helbreath offers these only while Crusade is on.

| ID | Side | Target |
| --- | --- | --- |
| **41** | Aresden | `huntzone1` |
| **42** | Elvine | `huntzone2` |
