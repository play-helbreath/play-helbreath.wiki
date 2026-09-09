# Find a safe zone

This is which maps have a **no-attack** pad. For exact boxes, see [map safe zones](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-safe-zones). A swing does not injure. Offensive spells refuse if **you** stand there. Helbreath can print **This is a safe area.**

That is not town **NONPK**. A city street can still allow a land.

## I want…

| Need | Where | Nearby |
| --- | --- | --- |
| A whole civic interior | Every tile: **−10** sentinel | Halls, shops, smiths, warehouses, churches, revival rooms, jails. [Find a service](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-service) |
| The starting pad | `default` **131–138, 35–40** | First farm doors |
| A farm pad | `arefarm` **92–98, 49–55**; `elvfarm` **103–109, 66–72** | North of the farm cluster, not the shop floors |
| Bleeding Island start | `bisle` **139–152, 112–123** | Ticket landing |
| A city-street pocket | Seven pads each on `aresden` / `elvine` | Gates, starts, civic pockets. **Not** the whole street |
| A Middleland gate | Four pads on `middleland` | City doors |
| A farm-bridge door | Two pads on `2ndmiddle` | Farm stairs |
| A farm-dungeon stair | Two pads on `middled1n`; one on `middled1x` | Stairs land on **city streets** from `middled1n` |
| A dungeon / Tower stair | `dglv2` (four), `dglv3` (one), `toh1`–`toh3` | No pad on `dglv4` |
| An otherworld landing | `icebound`, `druncncity`, Infernia, `maze`, `procella`, `abaddon` | Start / door tiles |

A **−10** interior is the whole file. Street and field pads are inclusive boxes. Several sit on a gate or a start already listed on [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

## Whole interiors

Both cities: `cityhall_*`, `gshop_*`, `gshop_*f`, `bsmith_*`, `bsmith_*f`, `wrhus_*`, `wrhus_*f`, `arewrhus`, `elvwrhus`, `wzdtwr_*`, `gldhall_*`, `CmdHall_*`, `cath_*`, `resurr1`, `resurr2`, `arejail`, `elvjail`.

Barracks are **not** in that list. They have no no-attack key.

## Maps with no pad

Barracks `arebrk*` / `elvbrk*`. City dungeons `aresdend1` / `elvined1`. Hunt and unicorn fields. Fight zones **1–9**. `dglv4`. Heldenian `BtField`, `HRampart`, and `GodH`.

Those maps can still refuse targets for other reasons ([map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions)).
