# Map creatures and spawns

This is which hunt names can appear on each hosted map. How a box refills is [spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators) and [creature spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-spawns). Which tile is legal is [creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement). Civic NPC locations and street folk are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). Names are the [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures). Name to every map is [find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature). For map-first families, see [map residents](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-residents).

A **spot** is a named box with a max. A **random** row is a map-wide dice table. Both share the map’s the creature population cap ceiling.

## File numbers that are not a name

Two lotteries sit on the list:

| Number | Usual body | Rare body |
| --- | --- | --- |
| **50** | Stalker | Tigerworm (about one in **3600** ticks) |
| **56** | None | Hellclaw (about one in **3600** ticks) |

`toh3` uses type **56** (three boxes, max **1**). Those tiles stay empty most of the time.

## Random tables

The file stores `random-mob-generator = 1` and a **level**. Helbreath rolls **1–100**, then that level’s bands. The body is placed map-wide, not in a box, and skips the city avoid rects.

`arefarm` has the key commented out. `default` and `middleland` have none. Crusade stops the Middleland random refill; the game’s `middleland` file has no random row anyway.

### Level **1** — `aresden`, `elvine`, `elvfarm`

| Roll | Name |
| --- | --- |
| **1–19** | Slime |
| **20–39** | Giant-Ant |
| **40–84** | Rabbit |
| **85–94** | Cat |
| **95–100** | Orc |

### Level **4** — `aresdend1`, `elvined1`

Giant-Ant or Amphis, then Stone-Golem or Clay-Golem, then Hellbound or Cyclops.

### Level **5** — `dglv2`, `middled1x`

Giant-Ant, then Orc or Zombie, then Skeleton or Scorpion, then Stone-Golem or Clay-Golem, then a rare Clay-Golem, Hellbound, or Cyclops.

### Level **6** — `huntzone3`, `huntzone4`

Skeleton, Orc-Mage, Scorpion, or Zombie, then Stone-Golem, Clay-Golem, Troll, or Tentocle, then a rare Giant-Frog, Cyclops, Orge, Hellbound, WereWolf, Ettin, Mountain-Giant, or Cannibal-Plant.

### Level **7** — `areuni`, `elvuni`

Slime, Giant-Ant, Amphis, or Orc, then Rudolph, then Orc-Mage, Troll, or Giant-Plant, then Troll, Giant-Ant, Cannibal-Plant, or a rare Unicorn.

### Level **8** — `2ndmiddle`

Zombie or Skeleton, then Stone-Golem, Clay-Golem, or Hellbound, then Cyclops or Hellbound.

### Level **9** — `dglv3`

Zombie or Skeleton, then Stone-Golem, Cyclops, or Orge, then a rare Cyclops, Hellbound, or Liche. About one in three of those bodies (not Demon) can stand berserk.

### Level **10** — `dglv4`

Zombie or Skeleton, then Orge or Hellbound, then a rare Hellbound or Liche. Same berserk roll as level **9**.

### Level **12** — `middled1n`

Slime, Giant-Ant, or Amphis, then Skeleton or Zombie, then Stone-Golem, Clay-Golem, or Giant-Frog.

### Level **13** — `toh1`

Berserk Zombie, Hellbound, Cyclops, or Orge, then Dark-Elf, then Beholder.

### Level **14** — `toh2`, `icebound`

The file on `icebound` is **14**, so it uses this Toh2 table, not the unused IceBound (**17**) table.

Dark-Elf, Beholder, berserk Liche, Demon, or Gagoyle.

### Level **15** — `toh3`

Berserk Dark-Elf, Beholder, or Demon, then Gagoyle.

### Level **16** — `huntzone1`, `huntzone2`

Slime, Giant-Ant, or Amphis, then Rudolph, then Skeleton or Zombie, then Stone-Golem, Clay-Golem, or Giant-Frog.

### Level **18** — `druncncity`

A rare Hellclaw, then Claw-Turtle, Nizie, Giant-Crayfish, Stalker, or Giant-Frog.

### Level **19** — `maze`

Centaurus, Minotaurs, Gagoyle, Tentocle, Dark-Elf, or Beholder.

### Level **20** — `BtField`

Tentocle, Centaurus, Giant-Lizard, Ettin, Demon, Gagoyle, Hellclaw, Tigerworm, Fire-Wyvern, or Wyvern. Heldenian can pause this refill ([Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield)).

Levels **2**, **3**, **11**, and **17** have tables in the game and no map on this set.

## Spot boxes

Guards and town folk are omitted here ([map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs)). Dummy rows are training bodies on the barracks floor.

Caps share the map ceiling. `default` is **50**. `arefarm` is **300**. City streets are **600**. `middleland` is **750**. `dglv2` is **999**.

### `default`

| Who | Box | Max |
| --- | --- | --- |
| Slime | **100–109, 80–87** | **20** |
| Slime | **105–119, 119–127** | **20** |
| Slime | **118–130, 114–127** | **20** |
| Slime | **86–97, 89–96** | **20** |
| Slime | **61–71, 86–93** | **20** |
| Slime | **68–76, 94–102** | **20** |

### `aresden`

| Who | Box | Max |
| --- | --- | --- |
| Slime | **106–123, 43–55** | **20** |
| Slime | **33–60, 167–183** | **20** |
| Slime | **25–48, 187–203** | **20** |
| Slime | **132–148, 235–252** | **20** |
| Slime | **243–264, 191–208** | **20** |
| Amphis | **176–196, 233–250** | **20** |
| Amphis | **199–229, 225–249** | **20** |
| Scorpion | **88–117, 31–46** | **20** |

Plus level-**1** random.

### `elvine`

| Who | Box | Max |
| --- | --- | --- |
| Slime | **147–166, 30–42** | **20** |
| Slime | **126–142, 236–259** | **20** |
| Slime | **36–59, 56–71** | **20** |
| Slime | **252–269, 174–191** | **20** |
| Slime | **227–257, 210–223** | **20** |
| Amphis | **34–61, 176–196** | **20** |
| Amphis | **42–66, 205–224** | **20** |
| Scorpion | **120–139, 27–43** | **20** |

Plus level-**1** random.

### `arefarm`

No live random row.

| Who | Box | Max |
| --- | --- | --- |
| Slime | **116–138, 80–102** | **15** |
| Slime | **193–217, 102–119** | **15** |
| Slime | **68–195, 22–71** | **15** |
| Scorpion | **65–84, 173–214** | **15** |
| Scorpion | **137–163, 203–215** | **15** |
| Giant-Ant | **146–182, 88–116** | **15** |
| Giant-Ant | **84–108, 149–175** | **15** |
| Giant-Ant | **146–184, 26–46** | **15** |
| Amphis | **206–218, 56–76** | **10** |
| Amphis | **173–193, 199–217** | **10** |
| Stone-Golem | **185–220, 80–115** | **10** |

### `elvfarm`

Plus level-**1** random.

| Who | Box | Max |
| --- | --- | --- |
| Slime | **130–146, 115–145** | **30** |
| Slime | **124–162, 39–105** | **30** |
| Scorpion | **124–153, 201–214** | **10** |
| Scorpion | **164–191, 195–209** | **10** |
| Scorpion | **198–216, 90–111** | **10** |
| Giant-Ant | **43–69, 158–178** | **15** |
| Giant-Ant | **165–185, 43–76** | **15** |
| Giant-Ant | **111–131, 81–101** | **15** |
| Amphis | **211–227, 194–227** | **15** |
| Amphis | **71–97, 34–53** | **15** |

### Barracks

All eight barracks paint Dummy (and the **21** / **22** rooms Attack-Dummy) on **57–110, 32–110**.

| Maps | Who | Max |
| --- | --- | --- |
| `arebrk11`, `arebrk12`, `elvbrk11`, `elvbrk12` | Dummy | **60** and **20** |
| `arebrk21`, `arebrk22`, `elvbrk21`, `elvbrk22` | Dummy + Attack-Dummy | **30** and **50** |

### `2ndmiddle`

Plus level-**8** random. Type **28** in the first box is the unlisted-number Orc.

| Who | Box | Max |
| --- | --- | --- |
| Cyclops | **112–139, 110–137** | **10** |
| Orc | **112–139, 110–137** | **10** |
| Scorpion | **38–73, 157–173** | **10** |
| Scorpion | **45–66, 85–100** | **10** |
| Skeleton | **81–100, 198–210** | **10** |
| Skeleton | **152–167, 51–67** | **10** |
| Orc | **47–63, 38–57** | **10** |
| Orc | **167–185, 179–200** | **10** |
| Clay-Golem | **192–217, 107–122** | **10** |
| Stone-Golem | **192–218, 144–162** | **10** |
| Zombie | **109–141, 63–83** | **10** |
| Zombie | **126–150, 193–210** | **10** |

### `middleland`

Spots only. Crusade does not turn these boxes off.

| Who | Box | Max |
| --- | --- | --- |
| Orge | **53–101, 380–409** | **10** |
| Orge | **419–453, 315–353** | **10** |
| Orge | **34–100, 69–83** | **10** |
| Orge | **397–470, 194–235** | **10** |
| Zombie | **92–122, 451–478** | **20** |
| Zombie | **317–339, 38–70** | **20** |
| Scorpion | **360–411, 391–414** | **1** |
| Scorpion | **79–411, 114–414** | **3** |
| Amphis | **268–292, 301–323** | **5** |
| Amphis | **214–230, 182–196** | **5** |
| Amphis | **213–229, 181–195** | **5** |
| Skeleton | **169–203, 373–393** | **20** |
| Skeleton | **49–87, 159–178** | **20** |
| Orc | **205–249, 93–127** | **10** |
| Orc | **287–322, 286–303** | **10** |
| Orc | **437–463, 374–393** | **10** |
| Orc | **424–445, 152–166** | **10** |
| Giant-Ant | **284–300, 216–228** | **20** |
| Giant-Ant | **181–199, 266–274** | **20** |
| Giant-Ant | **80–93, 285–291** | **20** |
| Mountain-Giant | **285–393, 242–452** | **15** |
| Mountain-Giant | **255–306, 92–132** | **10** |
| WereWolf | **354–408, 108–141** | **10** |
| WereWolf | **266–319, 420–461** | **15** |
| Cyclops | **34–135, 350–410** | **18** |
| Cyclops | **269–303, 156–208** | **18** |
| Hellclaw | **1–500, 1–500** | **1** |
| Hellclaw | **1–500, 1–500** | **1** |
| Stalker | **107–418, 202–304** | **40** |
| Tigerworm | **1–500, 1–500** | **1** |
| Demon | **420–435, 293–320** | **3** |
| Ettin | **143–225, 208–248** | **6** |

### `dglv2`

Plus level-**5** random. Many Orc boxes are the unlisted-number default.

| Who | Box | Max |
| --- | --- | --- |
| Cyclops | **348–396, 329–357** | **5** |
| Cyclops | **159–200, 21–55** | **5** |
| Cyclops | **82–132, 361–407** | **5** |
| Orc | **162–204, 237–316** | **5** |
| Orc | **255–295, 181–225** | **5** |
| Orc | **391–448, 223–241** | **5** |
| Stone-Golem | **427–462, 437–464** | **5** |
| Stone-Golem | **37–80, 30–77** | **5** |
| Stone-Golem | **21–87, 270–293** | **5** |
| Stone-Golem | **323–357, 32–72** | **5** |
| Orc | **27–106, 322–421** | **8** |
| Orc | **257–322, 311–365** | **8** |
| Orc | **323–440, 79–219** | **8** |
| Orc | **209–268, 230–275** | **8** |
| Orc | **177–218, 99–136** | **8** |
| Skeleton | **33–68, 178–201** | **8** |
| Skeleton | **222–269, 75–111** | **8** |
| Skeleton | **144–162, 384–424** | **8** |
| Skeleton | **415–427, 321–382** | **8** |
| Orc | **33–53, 187–235** | **5** |
| Orc | **190–232, 450–475** | **5** |
| Orc | **86–138, 418–457** | **5** |
| Orc | **412–473, 262–282** | **5** |
| Rabbit | **228–248, 226–276** | **8** |
| Rabbit | **26–132, 445–469** | **8** |
| Rabbit | **229–276, 130–184** | **8** |
| Rabbit | **84–211, 199–222** | **8** |
| Rabbit | **291–339, 282–321** | **8** |
| Orc | **210–282, 20–42** | **8** |
| Orc | **369–470, 375–423** | **8** |
| Orc | **114–153, 138–180** | **8** |
| Orc | **162–239, 416–450** | **8** |
| Orc | **359–415, 116–167** | **8** |
| Orc | **221–292, 307–335** | **8** |
| Orc | **38–151, 60–128** | **8** |
| Orc | **85–121, 257–272** | **8** |

### `dglv4`

Plus level-**10** random.

| Who | Box | Max |
| --- | --- | --- |
| Skeleton | **180–220, 180–220** | **50** |
| Demon | **70–310, 70–310** | **50** |
| Demon | **170–230, 170–230** | **5** |

### `toh3`

Plus level-**15** random. The Hellclaw rows are type **56**.

| Who | Box | Max |
| --- | --- | --- |
| Hellclaw (rare) | **82–94, 195–205** | **1** |
| Dark-Elf | **82–94, 195–205** | **2** |
| Gagoyle | **82–94, 195–205** | **3** |
| Beholder | **82–94, 195–205** | **8** |
| Hellclaw (rare) | **35–45, 265–275** | **1** |
| Dark-Elf | **35–45, 265–275** | **6** |
| Gagoyle | **35–45, 265–275** | **6** |
| Beholder | **35–45, 265–275** | **1** |
| Hellclaw (rare) | **225–235, 248–257** | **1** |
| Dark-Elf | **225–235, 248–257** | **8** |
| Gagoyle | **225–235, 248–257** | **4** |
| Beholder | **225–235, 248–257** | **1** |

### `icebound`

Plus level-**14** random (Toh2 table).

| Who | Box | Max |
| --- | --- | --- |
| Wyvern | **38–71, 33–49** | **1** |
| Frost | **51–105, 85–136** | **10** |
| Frost | **225–269, 63–109** | **10** |
| Frost | **159–197, 79–171** | **10** |
| Beholder | **137–198, 113–164** | **10** |
| Beholder | **179–237, 67–103** | **10** |
| Beholder | **45–83, 202–233** | **10** |
| Skeleton | **215–262, 137–166** | **10** |
| Skeleton | **108–165, 240–261** | **10** |
| Skeleton | **35–71, 165–234** | **10** |
| DireBoar | **174–236, 26–83** | **10** |
| DireBoar | **102–164, 219–277** | **10** |
| Rabbit | **179–226, 217–260** | **10** |
| Rabbit | **89–127, 148–176** | **10** |
| Stone-Golem | **198–243, 170–206** | **10** |
| Stone-Golem | **50–86, 72–137** | **10** |
| Stone-Golem | **94–152, 54–98** | **10** |
| Tigerworm | **28–81, 23–59** | **8** |

### `druncncity`

Plus level-**18** random. The two Orc boxes are type **82**.

| Who | Box | Max |
| --- | --- | --- |
| Orc | **27–54, 55–108** | **50** |
| Orc | **140–167, 28–73** | **50** |
| Hellclaw | **29–54, 24–48** | **50** |
| Hellclaw | **152–172, 138–163** | **50** |

### `maze`

Plus level-**19** random.

| Who | Box | Max |
| --- | --- | --- |
| Gagoyle | **30–169, 39–92** | **20** |
| Giant-Crayfish | **75–131, 94–132** | **20** |
| Giant-Plant | **24–68, 147–176** | **20** |

### `inferniaA`

Spots only.

| Who | Box | Max |
| --- | --- | --- |
| Zombie | **22–64, 21–44** | **50** |
| Cyclops | **74–125, 23–52** | **80** |
| Fire-Wyvern | **31–102, 42–78** | **40** |
| Fire-Wyvern | **24–73, 82–123** | **40** |
| Claw-Turtle | **58–129, 60–91** | **100** |
| Demon | **100–126, 57–91** | **60** |
| Centaurus | **93–127, 99–123** | **10** |

### `inferniaB`

Spots only.

| Who | Box | Max |
| --- | --- | --- |
| Zombie | **22–49, 20–60** | **50** |
| Cyclops | **69–115, 38–73** | **80** |
| Fire-Wyvern | **40–128, 20–46** | **40** |
| Liche | **24–86, 92–126** | **40** |
| Claw-Turtle | **22–84, 48–88** | **100** |
| Demon | **86–125, 54–102** | **60** |
| Centaurus | **36–74, 101–119** | **10** |

### `procella`

Spots only.

| Who | Box | Max |
| --- | --- | --- |
| Stalker | **30–228, 202–226** | **40** |
| Abaddon | **44–107, 82–124** | **60** |
| Abaddon | **109–175, 169–205** | **80** |
| Tentocle | **179–212, 29–109** | **80** |
| Tentocle | **43–99, 126–209** | **80** |
| Cannibal-Plant | **149–212, 115–161** | **60** |
| Giant-Crayfish | **29–123, 49–193** | **60** |
| Giant-Plant | **133–221, 49–190** | **60** |
| Giant-Lizard | **173–177, 76–165** | **80** |

### `abaddon`

Spots only.

| Who | Box | Max |
| --- | --- | --- |
| Tigerworm | **74–138, 23–52** | **20** |
| Tigerworm | **30–86, 115–146** | **20** |
| Tigerworm | **141–173, 68–118** | **20** |
| Hellclaw | **23–68, 71–117** | **20** |
| Hellclaw | **120–174, 43–73** | **20** |
| Hellclaw | **127–178, 113–145** | **20** |
| Barlog | **34–94, 45–75** | **20** |
| Centaurus | **75–133, 134–170** | **20** |
| Claw-Turtle | **71–143, 64–112** | **40** |
| Fire-Wyvern | **71–143, 64–112** | **40** |
| Giant-Plant | **71–143, 64–112** | **40** |

## Random only

These maps have a level and no hunt spot box.

| Map | Level |
| --- | --- |
| `aresdend1`, `elvined1` | **4** |
| `middled1x` | **5** |
| `dglv3` | **9** |
| `middled1n` | **12** |
| `toh1` | **13** |
| `toh2` | **14** |
| `huntzone1`, `huntzone2` | **16** |
| `huntzone3`, `huntzone4` | **6** |
| `areuni`, `elvuni` | **7** |
| `BtField` | **20** |

## Maps with no hunt pack

Civic interiors, revival rooms, jails, churches, warehouses, shops, smiths, halls, towers. Fight zones **1–9**. `bisle`. `HRampart` and `GodH`.

Those maps can still hold a civic NPC location ([map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs)).
