# Map entries and exits

This is the **map → exit** index: every outbound tile on the **79** hosted maps. Identity (name, size, type) is [map records](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Maps). Target *names* without tiles are the [map connection graph](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections). For structured edges, see [teleport routes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleport-routes). Target-first travel is [find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport). How a stair feels is [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions).

Each map lists start tiles, painted doors, and any event gate painted on that file. Menu targets, Recall, tickets, and forced jumps sit in one table first: those are not walk-on tiles.

## How to read a row

| Column | Meaning |
| --- | --- |
| Start tile(s) | `initial-point` squares. Target **−1, −1**, Recall, and most tickets land on a free start |
| From tiles | Painted `teleport-loc` squares you walk onto |
| Target | The map you appear on. Same-map stairs are marked |
| Land | Target tile, or **start tile** when the target is **−1, −1** |
| Face | Facing after the jump. **1–8** is N, NE, E, SE, S, SW, W, NW |

A range such as **26–39, 279** is a gate strip. A count in parentheses means the box is not a filled rectangle. Resurrection maps use four separate 2×2 pads.

Walk-on doors have no Gold fee. Locked-map time, a missing target file, or a dead body can still refuse the step ([map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions)).

## Menu targets, Recall, tickets, and forced jumps

These are not painted stairs. Fees and greys live with their owners. This table is only the landing square.

| Kind | From | Target | Land | Condition |
| --- | --- | --- | --- | --- |
| Recall / forced home | Traveler | `default` | **(134, 37)** | No city. [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) |
| Recall / forced home | Aresden, level ≤ **80** | `arefarm` | **(50, 95)** | Not enemy-city `elvine…` street |
| Recall / forced home | Aresden, level ≥ **81** | `aresden` | **(140, 49)** | Same refuse. Other starts exist if the first is taken |
| Recall / forced home | Elvine, level ≤ **80** | `elvfarm` | **(124, 151)** | Not enemy-city `aresden…` street |
| Recall / forced home | Elvine, level ≥ **81** | `elvine` | **(158, 57)** | Same refuse |
| William teleport | `cityhall_1` | `dglv2` | **(263, 258)** | **5000** Gold. [Map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports) |
| William teleport | `cityhall_2` | `dglv2` | **(209, 258)** | Same gates; Elvine hall |
| William teleport | `cityhall_1` | `middleland` | **(524, 524)** | **0** Gold. Same hunter / traveler / criminal refuse |
| William teleport | `cityhall_2` | `middleland` | **(392, 218)** | Same gates; Elvine hall |
| William teleport | `cityhall_1` | `BtField` | **(68, 225)** | **0** Gold. Same hunter / traveler / criminal refuse |
| William teleport | `cityhall_2` | `BtField` | **(202, 70)** | Same gates; Elvine hall |
| Gail teleport | `CmdHall_1` | `BtField` | **(68, 225)** | Heldenian or City War. Combatant, not hunter. [Command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall) |
| Gail teleport | `CmdHall_2` | `BtField` | **(202, 70)** | Same mode; Elvine hall |
| Gail teleport | Either command hall | `HRampart` | **(81, 42)** winner; **(156, 153)** other city | After a winner, or City War |
| Ticket | Any map except `bisle` | `bisle` | start **(144, 117)** | **BleedingIslandTicket**. Enemy-city street then silent refuse |
| Ticket | Holding a live **ArenaTicket** | `fightzone1`–`8` | that arena’s start | Booking window. Target **−1, −1**. `fightzone9` is not on the hall menu |
| Event jump | Crusade assign-type **1** Accept | `huntzone1` (Aresden) or `huntzone2` (Elvine) | target start | Painted target **−1, −1**. [Quest accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept) |
| Penalty | City PK / enemy-city death | `arejail` / `elvjail` | **(105, 55)** | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties); [restart](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart) |
| Forced home | Jail after the lock | Home table | Recall start | Up to **5** minutes |
| Forced home | Fight zone near window end | Home table | Recall start | About **2** minutes before close |
| Event gate | `inferniaA` **(115, 105)** | `maze` | start **(102, 30)** | Open Apocalypse gate. Target **−1, −1** |
| Event gate | `inferniaB` **(39, 119)** | `maze` | start **(102, 30)** | Same |
| Event gate | `procella` **59–60, 196–197** | `abaddon` | start **(168, 170)** | Same |
| Forced / login | Apocalypse map while the mode is on | `druncncity` | **(108, 129)** | Re-init / login pull. [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |

William offers three destinations for each city, for six entries in total. See [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports) for the applicable requirements and coordinates.

## Painted doors by map

Maps with **no** painted door still have start tiles. Leave those by Recall, a ticket, Gail, or a forced home. Same-map `dglv2` stairs are included here; the connection graph omits them.

## `2ndmiddle`

Start tile(s): **(125, 125)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **135–145, 228** | `arefarm` | **(120, 25)** | S |
| **121–131, 21** | `elvfarm` | **(160, 227)** | N |

## `abaddon`

Start tile(s): **(168, 170)**.

No painted door.

## `arebrk11`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **104–105, 36–37** (3 tiles) | `arebrk12` | **(34, 35)** | SE |
| **67–68, 70–71** (3 tiles) | `arebrk21` | **(66, 72)** | SW |
| **26–27, 41–42** (3 tiles) | `aresden` | **(253, 159)** | S |

## `arebrk12`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **32–33, 33–34** (3 tiles) | `arebrk11` | **(102, 39)** | SW |

## `arebrk21`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **67–68, 69–70** (3 tiles) | `arebrk11` | **(65, 72)** | SW |
| **104–105, 36–37** (3 tiles) | `arebrk22` | **(40, 31)** | SE |

## `arebrk22`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **38–39, 29–30** (3 tiles) | `arebrk21` | **(102, 39)** | SW |

## `arefarm`

Start tile(s): **(50, 95)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **114–125, 23** | `2ndmiddle` | **(140, 225)** | N |
| **53–55, 132–133** (4 tiles) | `arebrk11` | **(28, 43)** | S |
| **44–45, 101–102** | `aresden` | start tile | SE |
| **20, 22–30** | `aresden` | **(275, 205)** | SE |
| **73–75, 86–87** (4 tiles) | `bsmith_1f` | **(34, 37)** | SE |
| **63–64, 92–93** (3 tiles) | `bsmith_1f` | **(43, 32)** | S |
| **59–60, 69–70** (3 tiles); **63–64, 69–70** (2 tiles) | `gshop_1f` | **(50, 39)** | SE |
| **78–80, 69–71** (5 tiles) | `middled1n` | **(181, 124)** | N |
| **(40, 90)** | `wrhus_1f` | **(56, 36)** | SE |
| **34–36, 88–90** (3 tiles) | `wrhus_1f` | **(59, 36)** | SW |

## `arejail`

Start tile(s): **(105, 55)**.

No painted door.

## `aresden`

Start tile(s): **(140, 49)**, **(68, 125)**, **(170, 145)**, **(140, 205)**, **(116, 245)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **279, 203–210** | `arefarm` | **(23, 27)** | S |
| **78–80, 209–211** (5 tiles) | `aresdend1` | **(96, 39)** | S |
| **217–219, 132–134** (3 tiles); **(223, 134)** | `arewrhus` | **(56, 36)** | SE |
| **167–169, 194–195** (4 tiles) | `bsmith_1` | **(34, 37)** | SE |
| **157–158, 200–201** (3 tiles) | `bsmith_1` | **(43, 32)** | S |
| **185–187, 92–93** (4 tiles) | `cath_1` | **(40, 40)** | SE |
| **135–137, 128–129** (4 tiles); **144–146, 122–123** (5 tiles) | `cityhall_1` | **(55, 44)** | SW |
| **101–103, 159** | `CmdHall_1` | **(40, 52)** | S |
| **94–95, 160–161** (3 tiles) | `CmdHall_1` | **(51, 50)** | S |
| **112–114, 96–97** (4 tiles) | `gldhall_1` | **(54, 41)** | SW |
| **126–127, 166–167** (3 tiles); **130–131, 166–167** (2 tiles) | `gshop_1` | **(50, 39)** | SE |
| **26–39, 279** | `huntzone2` | **(68, 23)** | S |
| **27–35, 20** | `middleland` | **(152, 500)** | N |
| **258–266, 20** | `middleland` | **(353, 500)** | N |
| **101–103, 183–185** (3 tiles); **(107, 185)** | `wrhus_1` | **(56, 36)** | SE |
| **55–57, 117–118** (3 tiles) | `wzdtwr_1` | **(43, 34)** | SE |

## `aresdend1`

Start tile(s): **(111, 91)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **99–100, 38–39** (3 tiles) | `aresden` | **(108, 213)** | N |
| **37–39, 33–34** (4 tiles) | `dglv2` | **(464, 460)** | N |
| **97–99, 85–86** (4 tiles) | `huntzone2` | **(102, 105)** | N |

## `areuni`

Start tile(s): **(85, 23)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **78–95, 20** | `huntzone2` | **(116, 176)** | N |

## `arewrhus`

Start tile(s): **(69, 43)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **53–55, 33–34** (4 tiles) | `aresden` | **(222, 136)** | SE |

## `bisle`

Start tile(s): **(144, 117)**.

No painted door.

## `bsmith_1`

Start tile(s): **(41, 37)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **43–44, 29–30** (3 tiles) | `aresden` | **(156, 202)** | SW |
| **32–33, 34–35** (3 tiles) | `aresden` | **(168, 197)** | SE |

## `bsmith_1f`

Start tile(s): **(41, 37)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **43–44, 29–30** (3 tiles) | `arefarm` | **(64, 95)** | SW |
| **32–33, 34–35** (3 tiles) | `arefarm` | **(76, 88)** | SE |

## `bsmith_2`

Start tile(s): **(41, 37)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **43–44, 29–30** (3 tiles) | `elvine` | **(229, 114)** | SW |
| **32–33, 34–35** (3 tiles) | `elvine` | **(241, 109)** | SE |

## `bsmith_2f`

Start tile(s): **(41, 37)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **43–44, 29–30** (3 tiles) | `elvfarm` | **(112, 195)** | SW |
| **32–33, 34–35** (3 tiles) | `elvfarm` | **(124, 188)** | SE |

## `BtField`

Start tile(s): **(264, 260)**.

No painted door.

## `cath_1`

Start tile(s): **(64, 45)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **37–38, 39–40** (3 tiles) | `aresden` | **(189, 96)** | SE |

## `cath_2`

Start tile(s): **(64, 45)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **37–38, 39–40** (3 tiles) | `elvine` | **(135, 80)** | SE |

## `cityhall_1`

Start tile(s): **(50, 41)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **58–60, 42–43** (3 tiles) | `aresden` | **(149, 127)** | SE |

## `cityhall_2`

Start tile(s): **(50, 41)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **58–60, 42–43** (3 tiles) | `elvine` | **(149, 131)** | SE |

## `CmdHall_1`

Start tile(s): **(40, 52)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **(38, 49)**; **(40, 50)**; **50–51, 47–48** (2 tiles) | `aresden` | **(97, 161)** | SE |
| **39, 49–50**; **49–50, 47–48** (2 tiles) | `aresden` | **(98, 161)** | SE |

## `CmdHall_2`

Start tile(s): **(40, 52)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **38–40, 49–50** (4 tiles); **49–51, 47–48** (4 tiles) | `elvine` | **(216, 89)** | SE |

## `default`

Start tile(s): **(134, 37)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **80–82, 75–76** | `arefarm` | start tile | S |
| **127–129, 78–79** | `elvfarm` | start tile | S |

## `dglv2`

Start tile(s): **(384, 143)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **465–466, 458–459** (3 tiles) | `aresdend1` | **(39, 35)** | S |
| **210–211, 108–109** (3 tiles) | `dglv2 (same map)` | **(40, 175)** | S |
| **157, 85–89** | `dglv2 (same map)` | **(41, 34)** | S |
| **80–81, 195–198** (5 tiles) | `dglv2 (same map)` | **(56, 212)** | S |
| **122, 190–194** | `dglv2 (same map)` | **(83, 179)** | S |
| **37–39, 173–174** (4 tiles) | `dglv2 (same map)` | **(208, 110)** | S |
| **211–213, 285–286** (4 tiles) | `dglv2 (same map)` | **(209, 258)** | S |
| **180–181, 38–39** (3 tiles) | `dglv2 (same map)` | **(212, 469)** | S |
| **210–211, 256–257** (3 tiles) | `dglv2 (same map)` | **(214, 287)** | S |
| **271–273, 225–226** (4 tiles) | `dglv2 (same map)` | **(263, 258)** | S |
| **264–265, 256–257** (3 tiles) | `dglv2 (same map)` | **(273, 227)** | S |
| **438–439, 342–343** (3 tiles) | `dglv2 (same map)` | **(359, 267)** | S |
| **234–235, 398–399** (3 tiles) | `dglv2 (same map)` | **(392, 418)** | S |
| **364–371, 253** | `dglv2 (same map)` | **(437, 339)** | S |
| **228–229, 256–257** (3 tiles) | `dglv3` | **(187, 212)** | S |
| **31–33, 37–38** (4 tiles) | `elvined1` | **(95, 42)** | S |

## `dglv3`

Start tile(s): **(187, 212)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **189–190, 210–211** (3 tiles) | `dglv2` | **(226, 258)** | S |
| **60–61, 243–244** (3 tiles) | `dglv4` | **(63, 241)** | S |
| **192–193, 87–88** (3 tiles) | `dglv4` | **(206, 97)** | S |
| **342–343, 191–192** (3 tiles) | `dglv4` | **(337, 232)** | S |

## `dglv4`

Start tile(s): **(62, 241)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **63–64, 237–238** (3 tiles) | `dglv3` | **(59, 246)** | S |
| **207–208, 93–94** (3 tiles) | `dglv3` | **(190, 90)** | S |
| **339–340, 229–230** (3 tiles) | `dglv3` | **(341, 194)** | S |

## `druncncity`

Start tile(s): **(108, 129)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **33–36, 82–84** (6 tiles) | `inferniaA` | start tile | W |
| **147–150, 62–64** (6 tiles) | `inferniaB` | start tile | W |

## `elvbrk11`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **104–105, 36–37** (3 tiles) | `elvbrk12` | **(34, 35)** | SE |
| **67–68, 70–71** (3 tiles) | `elvbrk21` | **(66, 72)** | SW |
| **26–27, 41–42** (3 tiles) | `elvine` | **(73, 98)** | S |

## `elvbrk12`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **32–33, 33–34** (3 tiles) | `elvbrk11` | **(102, 39)** | SW |

## `elvbrk21`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **67–68, 69–70** (3 tiles) | `elvbrk11` | **(65, 72)** | SW |
| **104–105, 36–37** (3 tiles) | `elvbrk22` | **(40, 31)** | SE |

## `elvbrk22`

Start tile(s): **(80, 80)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **38–39, 29–30** (3 tiles) | `elvbrk21` | **(102, 39)** | SW |

## `elvfarm`

Start tile(s): **(124, 151)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **156–164, 229** | `2ndmiddle` | **(126, 24)** | S |
| **121–123, 186–187** (4 tiles) | `bsmith_2f` | **(34, 37)** | SE |
| **111–112, 192–193** (3 tiles) | `bsmith_2f` | **(43, 32)** | S |
| **95–97, 148–149** (4 tiles) | `elvbrk12` | **(36, 36)** | SE |
| **116–117, 157–158** | `elvine` | start tile | SE |
| **20, 147–155** | `elvine` | **(274, 196)** | SE |
| **88–89, 178–179** (3 tiles); **92–93, 178–179** (2 tiles) | `gshop_2f` | **(50, 39)** | SE |
| **66–68, 195–197** (3 tiles); **(72, 197)** | `wrhus_2f` | **(56, 36)** | SE |

## `elvine`

Start tile(s): **(158, 57)**, **(110, 89)**, **(170, 145)**, **(242, 129)**, **(158, 249)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **239–241, 106–107** (4 tiles) | `bsmith_2` | **(34, 37)** | SE |
| **229–230, 112–113** (3 tiles) | `bsmith_2` | **(43, 32)** | S |
| **131–133, 76–77** (4 tiles) | `cath_2` | **(40, 40)** | SE |
| **135–137, 132–133** (4 tiles); **144–146, 126–127** (4 tiles) | `cityhall_2` | **(57, 43)** | SW |
| **220–222, 87** | `CmdHall_2` | **(40, 52)** | N |
| **213–214, 88–89** (3 tiles) | `CmdHall_2` | **(51, 50)** | N |
| **277, 192–199** | `elvfarm` | **(23, 149)** | N |
| **258–260, 81–83** (5 tiles) | `elvined1` | **(105, 159)** | N |
| **87–89, 174–176** (3 tiles); **(93, 176)** | `elvwrhus` | **(56, 36)** | SE |
| **76–78, 140–141** (4 tiles) | `gldhall_2` | **(54, 41)** | SW |
| **225–226, 151–152** (3 tiles); **229–230, 151–152** (2 tiles) | `gshop_2` | **(50, 39)** | SE |
| **218–230, 20** | `huntzone1` | **(53, 174)** | N |
| **21–26, 277** | `middleland` | **(103, 23)** | S |
| **250–257, 274** | `middleland` | **(314, 23)** | S |
| **197–199, 127–129** (3 tiles); **(203, 129)** | `wrhus_2` | **(56, 36)** | SE |
| **180–181, 76–77** (3 tiles) | `wzdtwr_2` | **(43, 34)** | SE |

## `elvined1`

Start tile(s): **(98, 92)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **96–97, 40–41** (3 tiles) | `dglv2` | **(35, 38)** | N |
| **103–105, 157–158** (4 tiles) | `elvine` | **(257, 80)** | N |
| **85–87, 93–94** (4 tiles) | `huntzone1` | **(114, 113)** | N |

## `elvjail`

Start tile(s): **(105, 55)**.

No painted door.

## `elvuni`

Start tile(s): **(173, 24)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **176, 20–28** | `huntzone1` | **(23, 53)** | N |

## `elvwrhus`

Start tile(s): **(69, 43)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **53–55, 33–34** (4 tiles) | `elvine` | **(92, 177)** | SE |

## `fightzone1`

Start tile(s): **(51, 56)**.

No painted door.

## `fightzone2`

Start tile(s): **(51, 56)**.

No painted door.

## `fightzone3`

Start tile(s): **(51, 56)**.

No painted door.

## `fightzone4`

Start tile(s): **(45, 33)**, **(36, 39)**.

No painted door.

## `fightzone5`

Start tile(s): **(48, 33)**, **(71, 49)**.

No painted door.

## `fightzone6`

Start tile(s): **(70, 37)**, **(43, 53)**.

No painted door.

## `fightzone7`

Start tile(s): **(43, 53)**, **(72, 33)**.

No painted door.

## `fightzone8`

Start tile(s): **(47, 39)**, **(71, 50)**.

No painted door.

## `fightzone9`

Start tile(s): **(51, 56)**.

No painted door.

## `gldhall_1`

Start tile(s): **(37, 48)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **59–60, 41–42** (3 tiles) | `aresden` | **(114, 99)** | SE |

## `gldhall_2`

Start tile(s): **(37, 48)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **59–60, 41–42** (3 tiles) | `elvine` | **(78, 143)** | SE |

## `GodH`

Start tile(s): **(204, 172)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **213–215, 179** | `HRampart` | **(49, 43)** | NE |

## `gshop_1`

Start tile(s): **(51, 41)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **49–51, 36–37** (5 tiles) | `aresden` | **(129, 169)** | SE |

## `gshop_1f`

Start tile(s): **(51, 41)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **49–51, 36–37** (5 tiles) | `arefarm` | **(63, 72)** | SE |

## `gshop_2`

Start tile(s): **(51, 41)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **49–51, 36–37** (5 tiles) | `elvine` | **(228, 153)** | SE |

## `gshop_2f`

Start tile(s): **(51, 41)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **49–51, 36–37** (5 tiles) | `elvfarm` | **(92, 181)** | SE |

## `HRampart`

Start tile(s): **(120, 120)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **43–46, 37–39** (6 tiles) | `GodH` | **(455, 204)** | N/NE/E/SE/S |

## `huntzone1`

Start tile(s): **(50, 122)**, **(103, 75)**, **(138, 57)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **44–58, 179** | `elvine` | **(223, 23)** | S |
| **115–116, 114–115** (3 tiles) | `elvined1` | **(87, 95)** | S |
| **20, 48–56** | `elvuni` | **(173, 24)** | S |
| **171–176, 20** | `huntzone3` | **(50, 166)** | S |

## `huntzone2`

Start tile(s): **(44, 90)**, **(109, 99)**, **(149, 150)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **66–74, 20** | `aresden` | **(32, 274)** | N |
| **103–104, 106–107** (3 tiles) | `aresdend1` | **(97, 87)** | N |
| **109–122, 179** | `areuni` | **(85, 23)** | N |
| **179, 100–104** | `huntzone4` | **(23, 93)** | N |

## `huntzone3`

Start tile(s): **(47, 165)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **45–50, 168** | `huntzone1` | **(174, 23)** | S |

## `huntzone4`

Start tile(s): **(23, 93)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **20, 91–99** | `huntzone2` | **(176, 99)** | N |

## `icebound`

Start tile(s): **(264, 260)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **260–269, 264** | `middleland` | **(455, 279)** | S |

## `inferniaA`

Start tile(s): **(34, 28)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **(119, 29)** | `inferniaB` | start tile | W |

Event gate (also in the menu table): **(115, 105)** → `maze` start.

## `inferniaB`

Start tile(s): **(117, 28)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **(31, 28)** | `inferniaA` | start tile | W |

Event gate (also in the menu table): **(39, 119)** → `maze` start.

## `maze`

Start tile(s): **(102, 30)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **(38, 164)** | `procella` | start tile | W |

## `middled1n`

Start tile(s): **(34, 36)**, **(181, 124)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **183–185, 122–123** (4 tiles) | `aresden` | **(257, 168)** | S |
| **31–33, 33–34** (4 tiles) | `elvine` | **(56, 118)** | S |

## `middled1x`

Start tile(s): **(70, 108)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **67–69, 105–106** (4 tiles) | `middleland` | **(198, 233)** | S |

## `middleland`

Start tile(s): **(192, 228)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **147–158, 503** | `aresden` | **(31, 28)** | S |
| **344–356, 503** | `aresden` | **(259, 23)** | S |
| **99–107, 20** | `elvine` | **(27, 271)** | N |
| **309–320, 20** | `elvine` | **(254, 267)** | N |
| **452–453, 281–282** | `icebound` | **(264, 260)** | NW |
| **199–200, 234–235** (3 tiles) | `middled1x` | **(70, 108)** | N |
| **381–383, 284** | `toh1` | **(145, 31)** | N |

## `procella`

Start tile(s): **(133, 23)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **(119, 29)** | `inferniaB` | start tile | W |

Event gate (also in the menu table): **59–60, 196–197** → `abaddon` start.

## `resurr1`

Start tile(s): **(98, 74)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **38–39, 33–34**; **158–159, 33–34**; **38–39, 113–114**; **158–159, 113–114** | `aresden` | start tile | S |

## `resurr2`

Start tile(s): **(98, 74)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **38–39, 33–34**; **158–159, 33–34**; **38–39, 113–114**; **158–159, 113–114** | `elvine` | start tile | S |

## `toh1`

Start tile(s): **(145, 32)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **146–147, 29–30** (3 tiles) | `middleland` | **(382, 286)** | S |
| **37–38, 218–219** (3 tiles) | `toh2` | **(39, 38)** | S |
| **218–219, 213–214** (3 tiles) | `toh2` | **(272, 28)** | S |

## `toh2`

Start tile(s): **(39, 39)**, **(272, 29)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **40–41, 36–37** (3 tiles) | `toh1` | **(35, 220)** | S |
| **273–274, 26–27** (3 tiles) | `toh1` | **(217, 215)** | S |
| **102–103, 268–269** (3 tiles) | `toh3` | **(93, 40)** | S |
| **252–253, 240–241** (3 tiles) | `toh3` | **(147, 32)** | S |

## `toh3`

Start tile(s): **(93, 40)**, **(147, 32)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **93–94, 38–39** (3 tiles) | `toh2` | **(101, 270)** | S |
| **147–148, 30–31** (3 tiles) | `toh2` | **(251, 240)** | S |

## `wrhus_1`

Start tile(s): **(69, 43)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **53–55, 33–34** (4 tiles) | `aresden` | **(107, 186)** | SE |

## `wrhus_1f`

Start tile(s): **(69, 43)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **61, 34–35** | `arefarm` | **(34, 90)** | SW |
| **53–55, 33–34** (4 tiles) | `arefarm` | **(38, 92)** | SW |

## `wrhus_2`

Start tile(s): **(69, 43)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **53–55, 33–34** (4 tiles) | `elvine` | **(203, 130)** | SE |

## `wrhus_2f`

Start tile(s): **(69, 43)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **53–55, 33–34** (4 tiles) | `elvfarm` | **(71, 199)** | SW |

## `wzdtwr_1`

Start tile(s): **(49, 36)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **40–41, 32–33** (3 tiles) | `aresden` | **(58, 119)** | SE |

## `wzdtwr_2`

Start tile(s): **(49, 36)**.

| From tiles | Target | Land | Face |
| --- | --- | --- | --- |
| **40–41, 32–33** (3 tiles) | `elvine` | **(181, 78)** | SE |

## Maps with no painted exit

| Map | Start tile(s) | How you leave |
| --- | --- | --- |
| `abaddon` | **(168, 170)** | Event pull or a later target. Recall refused in the game |
| `arejail` | **(105, 55)** | Forced recall after the lock |
| `elvjail` | **(105, 55)** | Forced recall after the lock |
| `bisle` | **(144, 117)** | Recall or another target |
| `BtField` | **(264, 260)** | Recall, Heldenian end, or Gail teleports elsewhere |
| `fightzone1`–`3`, `9` | **(51, 56)** | Recall or forced home |
| `fightzone4` | **(45, 33)**, **(36, 39)** | Same |
| `fightzone5` | **(48, 33)**, **(71, 49)** | Same |
| `fightzone6` | **(70, 37)**, **(43, 53)** | Same |
| `fightzone7` | **(43, 53)**, **(72, 33)** | Same |
| `fightzone8` | **(47, 39)**, **(71, 50)** | Same |

`middled1n` stairs land on the **city streets** (`aresden` **(257, 168)** and `elvine` **(56, 118)**), not the farms. The farm entrance is one way into that dungeon.
