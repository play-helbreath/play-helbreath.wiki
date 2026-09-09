# Restart after death

**Restart** stands you back up without a caster. The first-hour buttons are [survive death](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-death). This page is every target, what is refilled, and what stays down.

For the ordered target table, see [Death rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-rules). Drops already happened. A caster’s offer is [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection). For the visual guide, see [resurrection dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Resurrection-dialog).

## How to Restart

1. You are already [dead](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution).
2. **F12**. **Restart** is only on that window while current HP is **0**.
3. Click it. The event list counts **Restarting game....5** down to **1** ([respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing)).
4. The world then moves you.

There is no target picker and no cancel. **Log Out** is the other F12 button if you want the roster instead. You cannot Restart while alive; the button is hidden.

If a resurrection offer lands during the count, Helbreath still sends the Restart ask. The world ignores it if you are already standing.

## Where you land

Side, level, and the map you died on pick the target. You appear on a start tile of that map. Names follow the [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps).

| Who | Died on | Target |
| --- | --- | --- |
| [Traveler](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation) | Any ordinary map | `default` |
| Aresden, level **80** or below | Not `elvine` | Aresden Farm (`arefarm`) |
| Aresden, level **81** or above | Not `elvine` | Aresden Resurrection (`resurr1`) |
| Aresden | `elvine` city | Elvine Jail (`elvjail`), locked **3** minutes |
| Elvine, level **80** or below | Not `aresden` | Elvine Farm (`elvfarm`) |
| Elvine, level **81** or above | Not `aresden` | Elvine Resurrection (`resurr2`) |
| Elvine | `aresden` city | Aresden Jail (`arejail`), locked **3** minutes |

Level **80** still uses the farm. Level **81+** uses the resurrection map, not the city (that is different from [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall)).

The enemy-city row is the city map name itself (`elvine` / `aresden`), not the farm. Jail after a PK you committed is [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties). This row is dying **in** the other city.

Leaving jail after the lock is [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall).

[Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) still uses the table above. A Crusade death also starts a **10**-minute window: die again inside it and you are locked to your own city for **5** minutes.

## What is restored

| Resource | Helbreath Restart |
| --- | --- |
| Hit Point | Full maximum ([HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp)) |
| Hunger | **100** |
| Mana Point / Staminar Point | Unchanged (whatever you died with) |
| Bag, bank, worn gear | What death left. See [drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops) |
| Experience, PK-Count, city | Already changed on the death. Restart does not roll them again |

You are alive. Movement works. Poison is cleared on the [same-game server](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel) jump. Other statuses keep their remaining time unless an event page says they end ([status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays)).
