# Criminal and PK penalties

Once [PK credit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-credit) sticks, you are a **Criminal** until the count returns to **0**. The standing path is [PK standing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-standing). For the ordered +1 / skip / dice / jail table, see [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules). This page is what that costs, what you cannot do, and how the count falls. Item loss on death is the next combat page.

## Right after the kill

Helbreath prints:

**You received a PK penalty because you killed an innocent player! PK-Count(N)**

**Exp has been decreased by N points!**

The exp cut is two dice: **(their level ÷ 2 + 1) d50** plus **(your level ÷ 2 + 1) d50**. Floor **0**.

Your **Rating** also drops **10** (clamped **−10000** … **10000**). That standing is [rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating).

F5 writes **Criminal (N)**. Nearby plates read **Criminal of Aresden,** / **Criminal of Elvine,** / **Criminal,** and **(Enemy)**.

## Jail

If the kill happened on your own city map (`aresden` / `elvine`), Helbreath locks you to **arejail** / **elvjail** for **3** minutes. A field PK in the game does **not** jail. A traveler is not jailed. Leaving jail after that lock is [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) (up to **5** minutes).

## What you cannot do while the count is up

| Service | Helbreath |
| --- | --- |
| City-hall quests | Refused. The menu can read **Low Level or Criminal Character** |
| William dungeon row | Grey. Most teleports print **Criminals cannot go to the area.** Middleland and Battle Field still list |
| Hunter / civilian toggle | Silent refuse |
| Rate another player | Refused |
| [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) and capture bounty | You gain neither while you have any PK-Count |
| Same-city targets | They see you as **(Enemy)**. Catching you is legal |

Guards in `aresden`, `elvine`, and `default` can still spawn on a new crime ([criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions)).

## How the count falls

Each time **you** die, PK-Count drops by **1** (not below **0**). That includes a Crusade death, which skips the other death penalties.

There is no city-hall pardon. Wait for deaths, or stay criminal.

At **0** the plate returns to **(Friendly)** / your city. F5 drops the Criminal line.

A higher count also makes a later death drop worse. That table is [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops).

## Capture (the other side)

If you are **clean** and land the killing blow on a target who already shows **Criminal**:

**Level N win in a battle against the Criminal Name(K)!**

**You can receive N prize gold.**

The world stores **their level × 3** as prize gold. The client prints that N from the **exp** field (usually **0**). Collect the stored bounty at city hall when you can carry it. A criminal killer gets nothing. The exact table is [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules).
