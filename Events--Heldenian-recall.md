# Heldenian recall

This is **how you leave** a Heldenian map. For shared dumps, see [post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall). For ordinary **Recall**, see [recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall). For who won, see [Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner). For structure wipe, see [Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup).

## The three pulls

| When | Who | Line | Target |
| --- | --- | --- | --- |
| event **starts** | Anyone already on `BtField` / `HRampart` / `GodH` | **Characters will be recalled by force as Heldenian begins.** | Home table, at once |
| event **ends** | Anyone still on those maps after the finale | **Time has run out, you are forced to recall** | Home table |
| Login while Heldenian is **off** | You are on `HRampart` or `GodH` | Silent | Home table |

Home table is farm, town, or `default` by side and level ([recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall)).

`BtField` is **not** in the login-off check. You can still stand there after the war until target, **Recall**, or a later event’s start dump.

## The finale clock

The close writes a **90**-tick finale on a dense prefix of the client list (about **4.5** min on the **3** s clock). A **5** min safe window runs beside it ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)).

The tick only counts down while Heldenian is **off** and you still stand on a Heldenian map. Walk off, and it pauses.

On the game the finale walk **stops at the first empty slot**. A late login in a sparse list may never get the **90**. The login-off dump, or the next event’s start dump, can still send you home.

## Dead, logout, offline

The jump does not fire while you are dead. The Heldenian finale clears its flag, then tries once. If you are down at that moment, the line can print and you stay. Stand, then target or **Recall**.

A logout count does not cancel a tick already running. Offline players are not pulled.

## What you keep

Summon points stay ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)). Bag flags, unused scrolls, and the Tutelary pendant stay. The war pile is not converted ([Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner)).

Occupy poles can vanish when that dump fires ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)).
