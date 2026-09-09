# Map fishing

This is where a rod can catch. How the wait and the chance bar work is [event fish](https://github.com/play-helbreath/play-helbreath/wiki/Events--Event-fish). Output to map is [find a resource](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-resource). Water as ground is [map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability).

Two surfaces share the same rod:

| Surface | Where | Pile |
| --- | --- | --- |
| Ordinary water | Any water tile you can click from land | Always **Fish** |
| A placed sprite | A `fish-point` tile on six maps | A named carp, a bream, or a rare pile |

## Maps that grow sprites

Only these six files list `fish-point` and `max-fish`. The cap is how many sprites may stand at once. Extra points stay empty until one leaves.

| Map | Cap | Points | Where they sit |
| --- | ---: | ---: | --- |
| `arefarm` | **14** | **15** | Farm ponds |
| `elvfarm` | **14** | **15** | Farm ponds |
| `aresden` | **25** | **29** | City canal, plus two south pockets |
| `elvine` | **25** | **27** | City canal, plus two north pockets |
| `middleland` | **20** | **15** | Mid-field water |
| `bisle` | **10** | **16** | Island shore |

`aresden` point **8** and **9** are the same tile **(79, 98)**. That is **28** distinct city tiles.

A sprite lasts **10**, **20**, or **30** minutes. Helbreath rolls a new one every few seconds while the map is under its cap. You hook a sprite within **2** tiles of the target.

## Farm ponds

### `arefarm` (cap **14**)

**(222, 17)**, **(235, 30)**, **(236, 58)**, **(231, 78)**, **(234, 224)**, **(224, 234)**, **(196, 229)**, **(97, 228)**, **(60, 229)**, **(33, 236)**, **(11, 223)**, **(18, 190)**, **(21, 164)**, **(15, 149)**, **(15, 106)**.

### `elvfarm` (cap **14**)

**(235, 151)**, **(236, 175)**, **(236, 187)**, **(238, 202)**, **(234, 216)**, **(234, 230)**, **(220, 237)**, **(206, 235)**, **(13, 114)**, **(16, 87)**, **(17, 52)**, **(54, 20)**, **(82, 13)**, **(129, 12)**, **(144, 18)**.

## City canals

### `aresden` (cap **25**)

Main canal:

**(59, 99)**, **(60, 98)**, **(60, 99)**, **(76, 88)**, **(77, 87)**, **(78, 87)**, **(90, 91)**, **(91, 92)**, **(79, 98)** (twice), **(80, 98)**, **(81, 98)**, **(89, 107)**, **(89, 108)**, **(90, 107)**, **(108, 103)**, **(109, 104)**, **(67, 108)**, **(68, 109)**, **(69, 109)**, **(85, 120)**, **(86, 121)**, **(87, 121)**, **(99, 113)**, **(100, 112)**.

South pockets: **(252, 277)**, **(252, 278)**, **(273, 275)**, **(274, 275)**.

### `elvine` (cap **25**)

Main canal:

**(186, 190)**, **(186, 191)**, **(187, 190)**, **(199, 182)**, **(200, 181)**, **(206, 177)**, **(207, 177)**, **(208, 178)**, **(217, 184)**, **(219, 185)**, **(229, 194)**, **(230, 193)**, **(219, 201)**, **(220, 200)**, **(221, 199)**, **(206, 209)**, **(207, 209)**, **(208, 208)**, **(193, 212)**, **(195, 213)**, **(178, 202)**, **(179, 202)**, **(180, 203)**.

North pockets: **(196, 19)**, **(197, 19)**, **(238, 25)**, **(238, 26)**.

## Field and island

### `middleland` (cap **20**)

Fifteen mid-field tiles. The cap is higher than the point list, so every point can be live.

**(35, 241)**, **(64, 251)**, **(83, 248)**, **(95, 234)**, **(136, 235)**, **(167, 243)**, **(218, 253)**, **(256, 252)**, **(246, 233)**, **(300, 260)**, **(313, 248)**, **(424, 289)**, **(435, 263)**, **(461, 260)**, **(469, 291)**.

### `bisle` (cap **10**)

**(204, 104)**, **(206, 105)**, **(217, 102)**, **(224, 98)**, **(229, 102)**, **(210, 30)**, **(212, 29)**, **(148, 36)**, **(146, 36)**, **(103, 221)**, **(105, 222)**, **(102, 220)**, **(186, 200)**, **(187, 202)**, **(35, 40)**, **(34, 39)**.

## What a sprite drops

The six maps share one Helbreath table. The pile is **not** tied to a point.

Usual eat-type names: **RedCarp**, **GreenCarp**, **GoldCarp**, **CrucianCarp**, **BlueSeaBream**, **RedSeaBream**, **Salmon**, **GrayMullet**.

Rare floating-item rolls: **PowerGreenPotion**, **SuperGreenPotion**, **LongSword+2**, **Scimitar+2**, **Rapier+2**, **Flameberge+2**, **WarAxe+2**, **Ruby**, **Diamond**. A Dagger+2 roll exists; this catalogue has no item **5**, so that roll creates nothing.

Ordinary water on any map, including these six, is still only **Fish**.

## Maps with no placed sprite

The other **73** hosted maps have no `fish-point` row. Icebound, dungeons, hunt fields, and civic interiors are in that set.

You can still cast on any water tile those maps paint. The catch is ordinary **Fish**. Maps with no water refuse the target (**You failed the ability attempt.**).

`default` has no sprite list. Cast only if you find water.
