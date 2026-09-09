# Death rules

At zero HP, a character dies and must restart or accept resurrection before acting again.

For which bag slot hits the ground, see [Death-drop rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-drop-rules) and [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops).

## Trigger

A land that would take current HP below **0** becomes **0**, then death. A second death on an already-dead body does nothing.

Poison ticks stop at **1** and never do this. **Lucky** gear can leave you at **1** instead (a **1–10** roll of **5** when the land would have killed).

The killing blow’s owner is the **killer**: a player name, an NPC name, or empty (field, hunger, thunder, self).

## Immediate state

| Step | Helbreath |
| --- | --- |
| Flag | Dead. Current HP **0** |
| Fight zone | Death time stamped |
| Trade | Cancelled on both sides |
| Target lists | You are removed as a live target |
| Nearby | Dying pose |
| Tile | **Dead owner**. You still occupy it as a corpse |
| Line | **You have died! Click the restart button in system menu to start again, or click the Log Out button to exit.** |

Walk, run, swing, cast, drink, eat, pick up, and combat toggles are refused. **F12 Restart** and **Log Out** stay allowed.

## Then the world sorts

A **no-penalty / no-reward** map stops here. Pose only. No PK, no EK, no death exp, no drop.

Heldenian (and city war on those maps) tallies the city death. Event pages.

Then:

| Killer | Next |
| --- | --- |
| Yourself | Stop. No PK, no death exp |
| Player | [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules) or [EK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ek-rules), then death exp below |
| NPC | Death exp below |
| Indirect / empty | Stop. No PK, no death exp |

## Death exp (not Crusade)

Crusade: PK-Count **−1** if it was above **0**, then stop. No exp, no drop.

Otherwise PK-Count **−1** if it was above **0**, then exp **− 1 d (5 × band × your level)**. A traveler takes **one third**. Floor **0**.

| You | Band |
| --- | ---: |
| Innocent, killed by other-city player | **2** |
| Innocent, killed by NPC | **1** |
| Innocent, killed by same-city or traveler | **No roll** |
| PK-Count **1–3** | **3** |
| PK-Count **4–11** | **6** |
| PK-Count **12+** | **12** |

Item loss uses those same bands. That table is the next page.

## Restart

**F12 → Restart**. The client counts **Restarting game....5** down to **1**. Alive bodies are ignored.

| Who | Died on | Target |
| --- | --- | --- |
| Traveler | Any ordinary map | `default` |
| Aresden, level **≤ 80** | Not `elvine` | `arefarm` |
| Aresden, level **≥ 81** | Not `elvine` | `resurr1` |
| Aresden | `elvine` city | `elvjail`, lock **180** s |
| Elvine, level **≤ 80** | Not `aresden` | `elvfarm` |
| Elvine, level **≥ 81** | Not `aresden` | `resurr2` |
| Elvine | `aresden` city | `arejail`, lock **180** s |

Enemy-city jail is dying **in** that city, not a PK you committed.

Crusade still uses that target table. A Crusade death also starts a **10**-minute window: die again inside it and you are locked to your own city for **5** minutes.

Restored:

| Resource | Restart |
| --- | --- |
| Hit Point | Full max from **3 × VIT + 2 × level + (STR + Angel STR) ÷ 2** (Blood cut is not applied here) |
| Hunger | **100** |
| MP / SP | Unchanged |
| Bag | What death left |

You stand on a start tile of the target map.

## Resurrection

A same-city (or traveler-to-traveler) caster who learned spell **94** spends **200** MP and offers the corpse.

| Answer | Result |
| --- | --- |
| **No** | Offer ends. You stay dead |
| **Yes** with no offer | Helbreath drops the session |
| **Yes** | You stand on the **death tile** |

**Yes** restores:

| Resource | Helbreath |
| --- | --- |
| Hit Point | Half of maximum (Blood cut applies) |
| MP | **2 × (MAG + Angel MAG) + level ÷ 2 + (INT + Angel INT) ÷ 2** |
| SP | **2 × (STR + Angel STR) + level ÷ 2** |
| Hunger | **100** |

The caster’s special-ability clock locks as type **55** for **600** s. For that table, see [special-ability rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Special-ability-rules).

## Related reading

[death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) · [Restart after death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart) · [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection)
