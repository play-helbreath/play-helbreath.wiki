# PK standing

**PK-Count** is the criminal standing. A new character starts at **0**. Stored as `character-PK-Count`.

**F5** prints **Criminal (N)** on the name row while it is above **0**. Nearby plates read **Aresden Criminal** / **Elvine Criminal** / **Criminal**.

It is not [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) and not [rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) (Rating still drops **10** on a credited PK).

## The path

| Step | What happens | Details |
| --- | --- | --- |
| You land a killing blow on a protected target | The kill is a crime | [Criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions) |
| You were not already allowed that target | PK-Count **+1** | [PK credit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-credit); [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules) |
| The penalty lands | Exp cut, Rating **−10**, possible jail | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| While the count is up | Hunter toggle, `/rep`, hall quests, EK, and some targets refuse | PK penalties |
| You die | PK-Count **−1** (not below **0**) | PK penalties |
| Count returns to **0** | The Criminal line leaves. Same-city plates go Friendly again | PK penalties |

There is no hall pardon. Deaths are the only player path down.

A clean killer who lands on a target who **already** shows Criminal is capture / bounty, not this count.

## What the number changes

| Count | Standing |
| ---: | --- |
| **0** | Innocent. Same-city targets are protected |
| **1** or more | You are a legal target. Catching you is not a crime |

[Hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility) treats any PK-Count above **0** the same way. A higher count only makes later [death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops) worse.
