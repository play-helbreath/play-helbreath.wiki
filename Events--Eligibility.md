# Event eligibility

This is **who may join** before you click. For how you walk in, see [event entry](https://github.com/play-helbreath/play-helbreath/wiki/Events--Entry). For what a mode blocks, see [event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions). For when a mode is on, see [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules). For side rules, see [faction participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Faction). For guild markers, see [guild participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Guild). The Crusade pick window sits on the [Crusade duty dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crusade-duty-dialog).

## Every mode

| Mode | Who may join | Who is refused |
| --- | --- | --- |
| Crusade | A citizen can pick a duty | Travelers get help, not a duty. Commander needs guild-master rank |
| Heldenian | A city combatant (not hunter) | Travelers and civilians get an empty Gail list |
| City War | Same Gail teleports as Heldenian | Same empty list. No duties |
| Apocalypse | Anyone who walks an open gate | No citizenship requirement |
| Occupy Flag | A citizen with **10** EK | Travelers get nothing |
| Energy Sphere | Anyone who can melee the ball | No join list |
| Fight zones | Anyone with a live ticket | Booking is guild-master only |

There is **no** Crusade or Heldenian join level. Those maps use floor **1**.

PK-Count is not a Crusade, Heldenian, or City War join gate. It still greys some hall lines ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)).

## Crusade

Crusade duties require citizenship; travelers do not receive a duty option.

| Duty | Who the box offers |
| --- | --- |
| Fighter | Every citizen who is not the guild master ([Crusade fighter](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-fighter)) |
| Constructor | Guild members who are not the master ([Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor)) |
| Commander | Guild master only ([Crusade commander](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-commander)) |

An unguilded citizen sees **Fighter** only. Help text asks for Manufacturing on a constructor. The live box and the world do not check a skill.

Hunters are still citizens. During Crusade they can fight other players. They are not auto-recalled from the usual war fields until the mode ends.

You cannot [create](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild) or [disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) a guild while Crusade is on. The click is swallowed.

**Change the play mode.** stays grey during Crusade ([hunter mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunter-mode)).

## Heldenian and City War

For the Heldenian journey, see [Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility).

Gail **Teleport to Battle Field** answers only while that mode is on, you are side **1** or **2**, and you are **not** a civilian ([command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)). Empty: **There is no area that you can teleport.**

A hunter who already stands on a Heldenian map is not kicked for being hunter. They still cannot open the target list.

City War uses the same target gate. It has no commander or constructor rank.

Gail **Hire a soldier** prints **You should join a guild to hire soldiers.** the world does not check guild.

## Occupy Flag

**Taking Flags** sells **AresdenFlag** / **ElvineFlag** to a citizen with at least **10** [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit). The line can light at **3** EK on the client; the world still wants **10**.

For a legal plant, see [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag).

## Apocalypse

No duty and no city check. Walk an open gate ([Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse)). Login or re-init on an Apocalypse map dumps a player onto `druncncity`.

Travelers, hunters, and criminals have no extra Apocalypse join rule.

## Energy Sphere and arenas

The ball has no ticket ([Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Events--Energy-sphere)).

A **guild master** books an arena. Anyone holding a still- valid **ArenaTicket** can jump, including people outside that guild and travelers ([Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-tickets)). Travelers still cannot injure a non-criminal player.

`fightzone9` is not on the hall menu.
