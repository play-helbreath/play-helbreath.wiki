# EK rules

Defeating a player from the opposing city can grant Enemy Kill credit, subject to the following eligibility rules.

A traveler target is never this table.

## After the killing blow

The player who lands the last injury. Party mates do not share. Self-kill never reaches this path.

Called only when both of you are citizens of **different** cities. Same-city and traveler targets are PK or capture.

Then, first match wins:

| # | Condition | Result |
| ---: | --- | --- |
| 1 | Target IP equals your IP, or target IP equals your stored last-EK IP | **Nothing.** No line |
| 2 | Your PK-Count is above **0** | **Nothing.** No line, no exp, no gold |
| 3 | Else | Kill line. Exp and prize gold. EK only if target meets the floor |

A successful pass stores target IP as your last-EK IP. The next kill from that same address is row **1**.

## Floor and +N

Your level sets the floor. Target level is read from the exp table.

| Your level | Target must be | The game |
| --- | ---: | ---: |
| Below **80** | **30** or higher | EK **+5** |
| **80** or higher | **80** or higher | EK **+5** |

A target below the floor still dies. You still get the kill line, exp, and prize gold. EK does not move.

The hunter “no EK” check is commented out. A hunter target who dies here still counts.

## Rewards on a pass

Same formula whether the target is a citizen or a guildsman.

| Award | Helbreath |
| --- | --- |
| Exp | **(3 d (3 × target level) + target level) ÷ 3** |
| Prize gold | **1 d (target level)**. Cap **99,999,999** |
| Crusade | War contribution **+ exp × 5** (cap **500,000**). Construction **+ target level ÷ 2** (cap **30,000**) |

Limited-account characters skip the exp-up notify. Level-up is still checked.

## What you see

**You killed the enemy Name!**

or, if they had a guild:

**You killed the enemy Name of Guild guild!**

If EK moved:

**Enemy-Kill-Count has been increased by Npoints.**

F5 **Enemy Kills** is the running total. For hall and Gail spends, see [EK standing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-standing).

The client does **not** print the exp-up line on this notify (it hid it). The stock still rises.

## Worked cases

| You | Target | Result |
| --- | --- | --- |
| Aresden 40, PK 0 | Elvine 30 | Line, exp, gold, EK **+5** |
| Aresden 40, PK 0 | Elvine 20 | Line, exp, gold, EK unchanged |
| Aresden 80, PK 0 | Elvine 50 | Line, exp, gold, EK unchanged |
| Aresden 80, PK 0 | Elvine 80 | Line, exp, gold, EK **+5** |
| Aresden, PK 1 | Elvine 80 | Nothing |
| Same IP as target | Elvine 80 | Nothing |
| Traveler | Elvine | Not this page |
| Aresden | Aresden | Not this page |

## Related reading

[PvP legality](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pvp-legality) · [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules) · [EK standing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-standing) · [EK credit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit)
