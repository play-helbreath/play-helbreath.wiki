# Respawn timing

Defeated or missing creatures are replaced when their spawn rules and population limits allow it.

A new body is a **new roll**. It is not the same Hit Point bar standing up.

## Families

| Family | Delay origin | Next try |
| --- | --- | --- |
| Creature **spot** | Catalogue **RegenTime** linger after the killing blow | **> 600** ms generator pulse. **1-in-3** chance to create **one** body |
| Creature **random** | Same linger, then the same pulse | **One** master (and sometimes followers) while live NPCs sit below **population cap − 30** |
| Named civic NPC location | Map load only | Never. Tom does not refill |
| Player **Restart** | Local **5** s count after **F12** | One jump. No retry if you are already standing |
| Mineral vein | Vein gone (hits spent) | **> 10** s sector pulse while the map is under its vein cap |
| Fish sprite | Sprite gone, or never placed | **> 4** s fish pulse while under **max-fish** |
| Summon / extra Guard | Death | None. No generator owns it |

`>` is used, not `≥`. A **600** ms pulse fires after more than **600** ms.

Event linger **0** (Heldenian / Apocalypse cleanup) deletes the corpse at once. There is no player-facing line.

## Creature linger

| Name | **RegenTime** |
| --- | --- |
| Dummy | **3** s |
| Slime | **5** s |
| Orc, Skeleton, most farm names | **10** s |
| Wyvern / Fire-Wyvern / Abaddon | **60** s |

During linger the **dead** slot is taken ([occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy)). People can walk onto the corpse. A second corpse cannot share that slot.

When linger ends the actor is deleted. That lowers the generator’s live count. The next pulse may then create **one** new body.

## Generator conditions

A refill is refused when:

- that spot is already at its **max**;
- the map is at **population cap**;
- the **1-in-3** spot roll misses;
- no legal empty tile exists;
- Crusade is on `middleland` (random only);
- Heldenian owns the map;
- a day-of-week gate on the row is closed.

A failed tile check does **not** raise the live count. The next pulse retries.

Turning a generator off does not wait out linger. Bodies already on the ground stay until they die or the event deletes them.

The new square is a **new** placement pick. It is not required to be the death tile. Random maps may roll a **different** name.

## Other families

| Family | Cap | Duration once placed |
| --- | --- | --- |
| Mineral | Map **max-mineral** | Until hits are spent. Not a timed vanish |
| Fish sprite | Map **max-fish** | **10**, **20**, or **30** min, then it leaves |
| Player Restart | One body | You stand on a start tile. Target table: [death rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-rules) |

Owners: [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining), [fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing), [restart](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart).

Crops do **not** respawn. A new plant needs a new seed ([farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming)).

## Related reading

[creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn) · [spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators) · [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence)
