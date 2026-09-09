# Fight-zone reservations

A **fight-zone reservation** is a guild master’s booking of one arena for the current two-hour window. For player order, see [Fight-zone reservation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-reservation). The maps are `fightzone1` through `fightzone8` ([map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps)). The start-to-leave journey is [fight zones](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones). Tickets and walking in are [fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets).

## Who can book

**Trade** at the guild hall (`gldhall_1` / `gldhall_2`, Kennedy; [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services)). On the guild menu, only a **guild master** gets a live **Reserve the arena** line. Anyone else sees it grey. After a booking the same line becomes **Get an entrance ticket**.

The hall text:

**It takes 1500gold to make a reservation of arena.** **Click the arena that you want to reserve. You will be able to get 50 tickets, and you can use arena for 2 hours.**

## The two-hour window

Arenas turn over on even hours (0–2, 2–4, …). For war clocks, see [event schedule timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-schedule-timing). You may book until **5** minutes before that window ends. After that: **This is not the available time for reserving.. Please try it again later.**

When the window rolls, an open booking is wiped: **Your reservation has been canceled because of time out.** There is no player cancel. A GM can also hold an arena so no one books it.

[Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) can dump people still inside when the stay clock runs out. That is not this booking.

## Which arena today

The menu lists **Arena 1**–**Arena 8**. One booker per arena. You may hold only one arena at a time.

The world allows a click when **(calendar day + your city + arena number)** is **even**.

On an **odd** calendar day, Aresden can book even arenas (2 4 6 8) and Elvine can book odd arenas (1 3 5 7). The pairing flips on an even day.

The hall also prints **Aresden can use 2 4 6 8 arena in even number day. Elvine can use 1 3 5 7. in odd number day.** That sentence does not match the pairing above. Trust the refuse line if a yellow name still fails.

`fightzone9` is a map. It is not on this menu.

## What success and failure look like

The list prints **You were successful on booking arena!** and the dialog **You reserved the arena.** **1500** Gold leaves the bag. You can then pick up [tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets).

| Refuse | Line |
| --- | --- |
| Window closed (last 5 minutes) | **This is not the available time for reserving..** |
| Someone else already has it | **Selected arena is already reserved.** |
| Not enough Gold | **You don't have enough gold for reservation.** |
| Wrong city/day for that number | **This arena is not available today.** |
| You already booked another | **You already reserved other arena.** |

A failed click never takes Gold. The list also prints **Failed on booking arena.**

A GM wipe of your booking can print **Game master canceled your arena reservation.**
