# Map minerals

This is where a pickaxe can hit a vein. How the swing and the drop table work is [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining). Output to map is [find a resource](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-resource). Doors are [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

A vein appears only on a `mineral-point` tile. Ordinary rock is never ore. The generator’s second number is the type cap: **4** is rock only (types **1–4**). **6** also rolls gem sprites (types **5–6**).

## Maps that grow veins

Five dungeon files. Caps are live sprites, not point counts.

| Map | Cap | Type cap | Points | What you see |
| --- | ---: | ---: | ---: | --- |
| `aresdend1` | **26** | **4** | **36** | Rock |
| `elvined1` | **26** | **4** | **36** | Rock |
| `middled1n` | **4** | **4** | **9** | Rock |
| `middled1x` | **30** | **6** | **62** | Rock and gem |
| `dglv2` | **39** | **6** | **40** | Rock and gem |

`middled1x` skips index **17**. `dglv2` skips index **28**. Those are missing rows, not extra tiles.

Helbreath rolls a new vein about every **10** seconds while the map is under its cap. A living vein closes its tile.

## What a vein drops

The five maps share one Helbreath table. The pile is **not** tied to a point. Rock sprites are types **1–4**. Gem sprites are **5–6** (only on type-cap **6** maps).

| Vein | Usual pile | Rare pile |
| --- | --- | --- |
| Rock (common) | **Coal** | **IronOre**, **BlondeStone** |
| Rock | **Coal**, **IronOre** | **GoldNugget**, **SilverNugget** |
| Rock | **IronOre** | **Coal**, silver |
| Rock (hard) | **Coal**, **IronOre** | **GoldNugget**, **SilverNugget**, **Mithral** |
| Gem | **Crystal** | **Sapphire** |
| Gem (hard) | **Crystal** | **Emerald**, **Ruby**, **Sapphire**, **Diamond** |

For hits and difficulty, see [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining).

## City dungeons (rock only)

### `aresdend1` (cap **26**)

**(24, 132)**, **(25, 131)**, **(26, 130)**; **(21, 118)**, **(24, 116)**, **(26, 114)**; **(136, 21)**, **(139, 21)**, **(142, 23)**; **(177, 50)**, **(179, 52)**, **(173, 48)**; **(28, 44)**, **(27, 43)**, **(27, 42)**; **(70, 63)**, **(71, 64)**, **(71, 65)**; **(31, 87)**, **(30, 88)**, **(30, 89)**; **(111, 75)**, **(112, 76)**, **(113, 76)**; **(146, 174)**, **(147, 175)**, **(148, 176)**; **(175, 161)**, **(176, 162)**, **(176, 163)**; **(62, 174)**, **(63, 174)**, **(65, 173)**; **(127, 111)**, **(128, 110)**, **(129, 110)**.

### `elvined1` (cap **26**)

**(25, 131)**, **(28, 129)**, **(24, 132)**; **(21, 118)**, **(24, 116)**, **(26, 114)**; **(178, 51)**, **(175, 49)**, **(173, 48)**, **(171, 46)**, **(169, 45)**; **(179, 116)**; **(53, 32)**, **(56, 31)**, **(57, 30)**; **(26, 55)**, **(27, 54)**, **(28, 53)**; **(82, 84)**, **(84, 84)**, **(86, 82)**; **(165, 166)**, **(166, 165)**, **(167, 164)**; **(87, 154)**, **(88, 153)**, **(89, 152)**; **(119, 160)**, **(118, 161)**, **(121, 161)**; **(124, 113)**, **(127, 111)**, **(128, 110)**; **(57, 142)**, **(61, 145)**, **(63, 146)**.

## Middleland stairs

### `middled1n` (cap **4**)

Nine rock tiles. At most four veins stand.

**(129, 146)**, **(130, 145)**, **(135, 144)**; **(158, 42)**, **(159, 47)**; **(21, 107)**, **(21, 106)**; **(36, 155)**, **(37, 155)**.

### `middled1x` (cap **30**)

Rock and gem. Sixty-two tiles.

**(34, 32)**, **(35, 32)**, **(37, 30)**, **(40, 31)**, **(27, 30)**, **(29, 31)**, **(28, 33)**, **(27, 26)**, **(28, 27)**, **(29, 28)**;

**(162, 158)**, **(160, 159)**, **(164, 158)**, **(165, 157)**, **(167, 156)**, **(169, 157)**, **(170, 158)**, **(171, 158)**, **(172, 159)**, **(173, 160)**;

**(142, 92)**, **(141, 93)**, **(142, 91)**, **(141, 88)**, **(139, 88)**;

**(166, 100)**, **(171, 102)**, **(172, 103)**, **(173, 104)**, **(170, 99)**, **(170, 96)**, **(170, 97)**, **(173, 107)**, **(173, 109)**, **(175, 113)**, **(176, 114)**;

**(168, 129)**, **(169, 129)**, **(170, 130)**, **(171, 131)**, **(172, 131)**, **(173, 132)**, **(173, 133)**, **(171, 134)**, **(167, 125)**, **(161, 138)**, **(170, 139)**, **(169, 139)**;

**(161, 52)**, **(162, 53)**, **(163, 54)**, **(164, 54)**, **(164, 57)**, **(165, 58)**;

**(105, 36)**, **(106, 37)**, **(107, 37)**, **(108, 36)**, **(112, 35)**, **(101, 35)**, **(99, 34)**, **(98, 35)**.

## `dglv2` (cap **39**)

Rock and gem. Forty tiles. Index **28** is unused.

**(24, 52)**, **(22, 53)**, **(27, 54)**; **(127, 47)**, **(129, 46)**, **(131, 48)**; **(472, 419)**, **(469, 417)**, **(467, 416)**; **(479, 220)**, **(477, 218)**, **(473, 216)**; **(289, 83)**, **(291, 82)**, **(295, 79)**; **(106, 265)**, **(108, 264)**, **(103, 267)**; **(101, 450)**; **(44, 452)**, **(47, 451)**, **(43, 455)**; **(130, 153)**, **(133, 151)**, **(136, 149)**; **(350, 338)**, **(351, 339)**, **(352, 340)**; **(371, 456)**, **(370, 455)**, **(369, 454)**; **(176, 394)**, **(175, 395)**, **(174, 396)**; **(404, 34)**, **(403, 35)**, **(402, 36)**; **(453, 54)**, **(454, 55)**, **(455, 56)**.

## Maps with no vein

`dglv3`, `dglv4`, Tower of Hell, hunt fields, farms, city streets, civic interiors, fight zones, and event realms have no `mineral-point` row.

A pickaxe swing there is an ordinary hit.
