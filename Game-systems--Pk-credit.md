# PK credit

**PK credit** is the **+1** on your **PK-Count** when you are the killer of an innocent player you were not allowed to kill. The standing path is [PK standing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-standing). [Criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions) names the target. [Player-versus-player](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-versus-player) is the context. For the exact +1 / skip / dice / jail table, see [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules). The exp cut, jail, and the plate are [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties).

## Who is credited

The player who lands the **killing** blow. Party mates do not share the count. A miss, a zeroed safe-attack land, or a non-fatal hit does not increment.

Self-kill does not credit.

## When the count goes up

Victim **PK-Count 0** (innocent), and one of:

| Killer | Victim | Credit? |
| --- | --- | --- |
| Same city | Innocent same-city citizen or guild mate | **Yes** |
| Traveler | Innocent citizen or traveler | **Yes** |
| Citizen | Innocent traveler | **Yes** |
| Other city | Innocent other-city citizen | **No** — that is EK |
| Anyone | Target already **Criminal** | **No** — that is capture / bounty, not this count |

Each credited kill adds **1** to the killer’s PK-Count.

## When it is withheld

| Exclusion | Helbreath |
| --- | --- |
| [Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) on, and your PK-Count is already **0** | No increment |
| Killer is a GM | No increment |
| Target was already criminal | Capture path, not PK-Count |
| You are already a criminal and catch another | Still no PK-Count change (and no bounty) |

## What you see

**You received a PK penalty because you killed an innocent player! PK-Count(N)**

F5 writes **Criminal (N)** with that same N. Nearby plates can read **Criminal of Aresden,** / **Criminal of Elvine,** / **Criminal,**

The next line, **Exp has been decreased by N points!**, and the jail teleport, are [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties).
