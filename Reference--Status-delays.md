# Status delays

Temporary status effects end when their duration expires or a specific action removes them.

Catalogue **Last** is seconds on the target. It is **not** a refresh, and it is not a second stack.

## Units

| Field | Unit | Meaning |
| --- | --- | --- |
| Catalogue **Last** | Seconds | Flag life. World clock: **Last × 1,000** ms |
| Ice freeze | Seconds | Ice-type **value10**, or a special-ability **30** s |
| Poison tick | **> 12,000** ms | Elapsed clock. Sampled on the **3** s vitals pulse |
| Slate | **600** s | **10** min. A different delay, not **Last** |
| Vanish pulse | **> 1,000** ms | Release events run on this pulse. Trigger is **strictly before** `now` |

A **30** s Last can therefore vanish up to about **1** s late. Poison can wait until the next **3** s sample after **12** s.

There is no haste field. Mastery does **not** shorten **Last**.

## Start

A target that passes [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) writes **one** kind slot and registers a release at `now + Last × 1,000` ms.

| Gate | Result |
| --- | --- |
| Dead target | The flag never starts |
| That **kind** already on | Silent ignore. The clock is **not** reset |
| Instant name (**Last 0**) | No flag. The target resolves and is gone |
| Poison | No **Last**. The **Poisoned** word stays until a cure |

Wait for the vanish, then recast. There is no stack of two holds.

Mass names hang the **same** kind. They do not add a slot.

## Families

| Kind | Clock | Mid-life tick |
| --- | --- | --- |
| Protect / hold / invis / berserk / confuse / Inhibition / polymorph | **Last** seconds | None. Vanish line at release |
| Freeze | Ice **value10** (or SA **30** s / some creature **5** s) | None |
| Hold from a special ability | **10** s | None. A **land** can still break Hold-Person |
| Poison | Until cured | Every **> 12** s: **1d(poison level)** HP, floor **1**, then a cure roll |
| Slate | **600** s | None. Then the prophecy line |
| Field / wall / storm **objects** | Catalogue **Last 30** s | Object ticks. Not a flag on you |

For poison’s cure roll, see [resistance rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Resistance-rules). For field objects, see [field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic).

A slate **Berserk** writes the ordinary Berserk flag for those **10** min ([slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate)).

## Refresh, stack, replace

| Question | Helbreath |
| --- | --- |
| Refresh? | **No.** A second target of the same kind is ignored |
| Stack? | **No.** One slot per kind |
| Replace? | Only after vanish or a strip. Then a new **Last** starts |
| Confuse kinds | Language / Confusion / Illusion / Illusion-Movement share **one** slot |
| Protect kinds | All five shields share **one** slot |

**Cancellation** is an instant strip. Its catalogue **Last 30** does **not** hang a flag.

## Early end

The vanish line prints when the delay is **removed**, not only when it expires.

| End | What is cleared |
| --- | --- |
| Timer | That kind. Nearby clients get the OFF line |
| **Cancellation** | Protect, hold, invis, Illusion / Illusion-Movement, ice, berserk, Inhibition. **Not** poison |
| Invis: a swing, a cast, Detect, Recall | Invis only |
| Hold-Person: a **land** on you | Hold. Paralyze does **not** break |
| **Cure**, a green SP potion, or a poison-tick resist | Poison |
| Same-game server map jump | Poison. Other flags keep remaining time |
| Logout / disconnect | Every pending release. Flags do not persist |
| Server-change | Slate. Poison is not carried |

A new flag does **not** stick on a corpse. Restart poison-clear is the same-game server jump ([restart](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart)).

## Related reading

[status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) · [spell durations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-durations) · [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence) · [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays)
