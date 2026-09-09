# Special abilities

A **special ability** is a short combat power on one worn weapon or armor piece. You turn it on with **Page Up**. It is not a spell and not Super Attack.

This page is the shared key, cooldown, and what a land does while the glow lasts. Named pieces stay in the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items). For exact fire and land tables, see [special-ability rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Special-ability-rules).

## How you get one

Wear a catalogue piece that grants a special ability (the Xelima weapons, Merien plate / shield, and a few others — [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items)). Helbreath prints **Special ability has been set!** and the remaining wait.

Only one special-ability piece at a time. A second one unequips the first. Taking the piece off prints **Special ability has been released.** and ends a running glow.

## Ready, then Page Up

The clock starts at **20** minutes (`1200` seconds) on a new character and after every use. Every few seconds it ticks down. When it hits ready:

**You can now use a special ability!**

Then **Page Up** (world, not the chat prompt). Helbreath prints **Use special ability!** and the type line with the item’s **Last** seconds (the Xelima / Merien set is **60** s).

| If you press Page Up when… | Helbreath |
| --- | --- |
| No special-ability piece worn | **No item with special ability is equipped.** |
| The glow is already on | **You are already using a special ability.** |
| The clock is still counting | The type name and **Can be used after N sec** / **minutes** |
| Ready | **Use special ability!** and the Lasts line |

Nearby players see an attack glow (types **1–5**) or a protect glow (types **50–52**).

## Attack types (1–5)

These fire on a **land against a player** while the glow is on. They do **not** use [Magic-Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). Creatures do not take these five.

| Type | On | A land does |
| --- | --- | --- |
| **1** | **Decrease enemy's HP by 50%! Lasts N seconds!** | At least **half** the target’s current [HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) (keeps the swing if it was already higher) |
| **2** | **Freeze enemy! Lasts N seconds!** | [Freeze](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) for **30** s if ice is free |
| **3** | **Paralyze enemy! Lasts N seconds!** | [Paralyze](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) for **10** s if hold is free |
| **4** | **Kill enemy at once! Lasts N seconds!** | Damage equals the target’s current HP |
| **5** | **Earn same HP as you decrease enemy's HP! During NSec!** | You heal the same amount the target lost |

XelimaBlade / Axe / Rapier are type **1**. SwordofIceElemental is **2**. SwordofMedusa is **3**.

## Defense types (50–52)

These run on **you** while the glow is on, when a **player** lands.

| Type | On | While it lasts |
| --- | --- | --- |
| **50** | **Exhaust enemy's weapon! Lasts N seconds!** | The attacker’s held weapon goes to **0** endurance — [depleted](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depleted-combat-equipment) |
| **51** | **Protect from physical attack! Lasts N seconds!** | A land on the **worn slot** (body for Merien plate) deals **0**. Other slots still hurt |
| **52** | **You are untouchable for N seconds!** | Incoming player melee and many spells deal **0** |

MerienPlateMail is type **50**. MerienShield is **52**. `GM-Shield` lists type **53**; this client has no type-**53** line. For shield dice, see [shields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shields).

Type **51** / **52** also stop some spell damage in the game. They are not [Protection-From-Magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects).

## When it ends

| End | What you see |
| --- | --- |
| Timer | **Special ability has run out! Will be available in 20 minutes.** Then the 20-minute clock |
| Unequip the piece | **Special ability has been released.** Glow off |
| Swap to another special-ability piece while glowing | The running glow stops; the 20-minute clock starts |

There is no refresh. Wait for ready, then Page Up again.

**Resurrection** uses this same readiness timer with a **10-minute** cooldown (**600 seconds**). That offer is [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection).
