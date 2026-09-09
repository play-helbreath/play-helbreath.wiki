# Crusade construction points

This is the **Crusade budget**. For war contribution, see [Crusade contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-contribution). For who spends it, see [Crusade commander](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-commander). For walker names, see [Crusade war units](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-war-units). For heldenian **Summon points: N**, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points). The two events share a point balance but apply different limits.

## What you see

The commander window holds the running total. Fighters and constructors can hold a short balance before it dumps.

Stored as `construct-point`. **F5** city **Contribution** does not print this number.

Cap is **30000**. Heldenian hire uses the same field with a **12000** cap and a Charisma seed. A Crusade start overwrites that seed with **0**.

## How it rises

| Source | Add | Who is paid |
| --- | ---: | --- |
| Previous-loser commander pick, still duty **0** | **3000** | That commander |
| Enemy player target | Target level **÷ 2** | The killing blow. A walker target pays that walker’s commander |
| Types **1–6** leftover walkers | **50** | Killer, or that walker’s commander |
| Arrow / Cannon tower | **700** | Same |
| Mana Collector / Detector | **500** | Same |
| ESG | **1500** | Same |
| GMG | **5000** | Same |
| Light War Beetle | **500** | Same |
| God's Hand Knight / Temple Knight | **1000** | Same |
| God's Hand Knight Cavalry / Battle Golem | **1500** | Same |
| Catapult | **800** | Same |
| Finish a marker with a PickAxe | **0** | War contribution only |
| Same-city marker kill | **0** | War contribution goes to **0** |

The pile clamps at **30000**. Party mates do not share a construct add. Travelers do not take this path. A criminal killer is not paid for a player target.

## How it dumps

Fighters and constructors with a stored balance give it to their same-guild commander. The commander also takes those points **÷ 6** as war contribution. Then the sender is **0**.

If that commander is on another game server, the dump still sends the pile and you are **0**. If no duty-**3** commander is logged in, those points do not wait.

## How it falls

**Mana Collector**, **Detector**, **Arrow Guard Tower**, and **Cannon Guard Tower** cost **0** in the game. The mark and the **10**-tile range still apply ([Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor)).

**Recall warfare units** spends:

| English | Spend |
| --- | ---: |
| Light War Beetle | **1000** |
| God's Hand Knight / Temple Knight | **2000** |
| God's Hand Knight Cavalry / Battle Golem | **3000** |
| Catapult | **1500** |

Recall only lands on `middleland`, `aresden*`, or `elvine*`. Too few points: it does not land. Indoor fixed-day maps also refuse.

Leftover types **1–6** list cost **100**. The commander window does not send them.

## Reset

| When | Result |
| --- | --- |
| Crusade start | **0**, unless the leftover-commander **3000** |
| Convert / mode end | **0** |
| Joining a new event | Wiped |
| Heldenian start after | Overwritten by **CHR × 300** (cap **12000**) |

The pile does not buy a prize icon. Crusade pay is war contribution → experience ([event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards)).
