# Fight-zone tickets

This is the **player order** of picking up a dated **ArenaTicket**, using it, and what each refuse does. For booking, see [Fight-zone reservation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-reservation). For the bout, see [fight zones](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones). For the bag family, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) (rows on [the catalogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-items)). For how you leave, see [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall).

## What you are doing

After a guild master books an arena, **Get an entrance ticket** puts one dated paper in the bag. Anyone holding a still-valid ticket can jump. There is **no** named guest list and **no** guild check on use.

## Player order

| Phase | What happens | What you do |
| --- | --- | --- |
| Pick up | One click, one dated icon. Starts at **50** | Guild hall. **Get an entrance ticket** |
| Hand out | Give and warehouse work. The date travels | Pass extras to whoever should jump |
| Use | **F6**, double-click | Land on that arena’s start, or stay put |
| Spent | **You used ArenaTicket.** The icon is gone | A live paper moves you. An expired one does not |
| Leave | No painted stair | Forced recall near the window end |

## Pick up

Walk the same Guild Hall. After a book the line becomes **Get an entrance ticket**. Each click puts one paper in the bag and spends one of the **50**.

| Arena | Item name |
| --- | --- |
| **1** | **ArenaTicket** |
| **2**–**9** | **ArenaTicket(2)** … **ArenaTicket(9)** |

The hall books **1**–**8**. **ArenaTicket(9)** sits in the catalogue. `fightzone9` is not on the menu.

When the last paper is taken: **You took the whole admission ticket.** The reserve and ticket lines grey.

A full bag prints the ordinary cannot-carry line and does **not** spend a count.

The ticket option is available to a **guild master** with an active reservation.

## Who may hold and jump

The paper is not bound. Give and warehouse keep the date.

Anyone holding a still-valid ticket can use it, including people outside that guild and travelers. Travelers still cannot injure a non-criminal player ([player-versus-player](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-versus-player)).

Death on a fight-zone map is **no-penalty**. The bag stays ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)).

## Use

**F6**, double-click. Same 10-second hit lock as other scrolls:

**Item ArenaTicket: Scrolls cannot be used until 10 seconds after taking damage.**

A live ticket is the same **month** and **day**, and the stamped hour is still **after** now. That stamp is the window end (even-hour book **+2**, odd-hour book **+1**).

A live paper spends and sends you to that arena’s start (`fightzone1`–`fightzone9`, target **−1, −1**). **You used ArenaTicket.**

| You try | What happens |
| --- | --- |
| Live paper, other map | Spent. Type-**3** teleport to that arena |
| Expired paper | Spent. You do **not** move |
| Already on that arena | Spent. You stay |
| Enemy-town Recall refuse | Type-**3** target stops. The paper is already gone |
| Dead | The world ignores the click |

The playfield then reloads ([same-game server](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel) or [cross-game server](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel)) like any other target.

Keepers do **not** stock these names. Catalogue Gold is negative (**100** NFS on **1**–**4**, **10** NFS on **5**–**9**).

## Leave

These maps have no painted exit stair in this catalogue. You stay until forced recall dumps you home — about **2** minutes before the two-hour window ends, unless that game server has turned arena recall off.

Logout and [server changes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) are the other ways out. A Recall spell from inside still uses the home table, not the hall.

[Summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) and [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) are refused in a fight zone.
