# PK rules

Killing an innocent player can increase your **PK-Count** and apply experience, Rating, and jail penalties. For who a swing may name, see [PvP legality](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pvp-legality). For which target was unlawful, see [criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions). The standing path is [PK standing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-standing). The +1 line is [PK credit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-credit). For jail and refusals, see [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties).

For eK, see [EK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ek-rules). For item loss on death, see [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops).

A creature target is not this table.

## After the killing blow

The player who lands the last injury. Party mates do not share. Self-kill returns before this sort. An NPC or indirect killer does not credit you.

| Target | You | Result |
| --- | --- | --- |
| Traveler, PK **0** | Anyone | **PK** |
| Traveler, PK **> 0** | Citizen | **Capture** |
| Traveler, PK **> 0** | Traveler | No gold |
| Citizen, PK **0** | Traveler | **PK** |
| Citizen, PK **> 0** | Traveler | No gold |
| Same city, PK **0** | Citizen | **PK** |
| Same city, PK **> 0** | Citizen | **Capture** |
| Other city | Citizen | **EK** (next page) |

Guild and citizen targets use the same city test. Crusade and Heldenian do **not** skip this sort.

## PK (the crime)

The penalty is skipped when [Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) is on **and** your PK-Count is already **0**.

Otherwise, in order:

| Step | Helbreath |
| --- | --- |
| Count | PK-Count **+1** |
| Exp | **(target level ÷ 2 + 1) d50** plus **(your level ÷ 2 + 1) d50**. Floor **0** |
| Rating | **−10**, clamp **−10000** … **10000** |
| Line | **You received a PK penalty because you killed an innocent player! PK-Count(N)** |
| Exp line | **Exp has been decreased by N points!** only when exp actually fell |
| Jail | Own city map only. **arejail** / **elvjail**, **180** s |

An unlawful kill outside your own city does not apply this jail transfer.

Leaving jail after that lock is [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) (up to **5** minutes).

## Capture (the other side)

If **your** PK-Count is already above **0**: nothing.

If you are clean:

- Prize gold **+ target level × 3** (level from the exp table). Cap **99,999,999**
- **Level N win in a battle against the Criminal Name(K)!**

The client then prints an exp-up line and **You can receive N prize gold.** from the **exp** field, not the stored bounty. That N is usually **0**. The gold is still held as prize gold. Collect it at city hall when you can carry it.

## How the count falls

Each time **you** die and the combat-death path runs, PK-Count **−1** (not below **0**). Crusade still does that decrement and skips the other death penalties.

The same PK-penalty notify is used. The client still prints **You received a PK penalty… PK-Count(N)** with the **new** N. The exp line appears only if exp fell.

An innocent killed by a same-city target or by a traveler does **not** run that death path.

There is no city-hall pardon.

A higher count makes a later death drop worse. That table is [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops).

## Worked cases

| You | Target | SA | Result |
| --- | --- | --- | --- |
| Aresden, PK 0, on `aresden` | Aresden, PK 0 | Off | PK +1, exp dice, Rating −10, jail |
| Aresden, PK 0, field | Aresden, PK 0 | Off | PK +1, exp dice, Rating −10. No jail |
| Aresden, PK 0 | Aresden, PK 0 | On | Nothing |
| Aresden, PK 2 | Aresden, PK 0 | On | PK +1 (SA does not skip) |
| Aresden, PK 0 | Aresden, PK 2 | Off | Capture. Prize gold + target level × 3 |
| Aresden, PK 2 | Aresden, PK 2 | Off | No gold |
| Traveler, PK 0 | Innocent citizen | Off | PK +1. No jail |
| Aresden, PK 0 | Innocent traveler | Off | PK +1, jail |
| Aresden, PK 0 | Elvine | Off | EK, not this page |
| You, on yourself | — | — | Nothing |
