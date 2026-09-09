# Event contribution

This is **your** credit during a mode. For city **Contribution (N)**, see [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution). For compared city totals, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring). For what a win pays, see [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards). For how it is paid, see [event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards). For heldenian summon spends, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points). For crusade spends, see [Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points).

## Four numbers

| Number | Where you see it | What it is |
| --- | --- | --- |
| City **Contribution (N)** | **F5** | Civic service. William and the ball |
| War contribution | Stored as `character-war-contribution` | Crusade / Heldenian personal pile |
| Construction / summon points | Commander window; Gail **Summon points: N** | Crusade recall / Heldenian hire ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)) |
| Team score | Halls, overlay, deaths, weights | [Event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring) |

They do not add into each other. A hall wipe does not raise your war pile. A war kill does not raise **F5**.

## What fills which pile

| Action | City Contribution | War contribution | Summon / construct |
| --- | --- | --- | --- |
| William pay | The row’s points | — | — |
| Energy Sphere, own portal | **+5** | — | — |
| Energy Sphere, enemy portal | **−10** (floor **0**) | — | — |
| Fight-zone ball marker | — | — | — |
| Legal other-city kill in Crusade | — | Yes, on the killing blow | A small add from target level |
| Enemy war unit or marker | — | Yes | Yes, by type |
| Finish a constructor marker with a PickAxe | — | Yes | — |
| Hit your city’s marker | — | Set to **0** | — |
| Heldenian flag plant | — | **100** × EK spent | **1000** × EK (cap **12000**) |
| Heldenian start | — | **0** | **CHR × 300** (cap **12000**) |
| Crusade start | — | **0** | **0**, unless a leftover commander bonus |
| City War / Apocalypse / arena | — | — | — |

For crusade construct spends, see [Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points). For the Crusade war pile, see [Crusade contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-contribution). For exact later cuts, see [Game Rules Reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README).

## Who is credited

The player who lands the killing blow. Party mates do not share.

A walker you recalled credits its commander when that walker lands the blow.

Fighters and constructors can dump stored construct points to their guild commander ([Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points)). The commander also takes a slice of those points as war contribution. Then the sender goes to **0**.

Travelers do not take this path. A target with [PK-Count](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-credit) gets no [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) and no war pile from that kill.

## What you see

**F5** stays city **Contribution**. It does not print the war pile.

Constructor and commander windows show construct points. Gail prints **Summon points: N** and **Maximum summon points: 12000 points.**

After Crusade, a matching event registration turns the war pile into [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience) ([Crusade rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards)). Heldenian does **not**.

## Persistence

Both war piles live on the character file. A new Crusade or Heldenian registration that does not match wipes them.

Crusade convert then sets duty, war contribution, event registration, and construction points to **0**. Heldenian end does **not** zero summon points ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)). Bag flags stay.

Store caps exist. The Crusade convert also clamps the pile before it pays.
