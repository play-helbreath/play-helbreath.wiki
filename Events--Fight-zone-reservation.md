# Fight-zone reservation

This is the **player order** of booking an arena. For the maps, see [fight-zone maps](https://github.com/play-helbreath/play-helbreath/wiki/World--Fight-zones). Number-to-map is [find a fight zone](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-fight-zone). For the click, see [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services). For tickets, see [Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-tickets). For the bout, see [fight zones](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones). For war clocks, see [event schedule timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-schedule-timing).

## What you are doing

A **guild master** books one arena (`fightzone1`– `fightzone8`) for the current two-hour window. **1500** Gold leaves the bag. You can then pick up **50** tickets.

There is **no** player cancel. There is **no** named guest list. Anyone holding a still- valid ticket can jump.

`fightzone9` is a map. It is not on this menu.

## Player order

| Phase | What happens | What you do |
| --- | --- | --- |
| Before | Even-hour windows (0–2, 2–4, …). Last **5** min refuse | Wait for an open window |
| Book | Guild hall **Reserve the arena**. **Arena 1**–**8** | Pay **1500** Gold. One arena |
| Confirm | **You were successful on booking arena!** / **You reserved the arena.** | The line becomes **Get an entrance ticket** |
| Use | Tickets and the jump sit later | Hand tickets out |
| End | Window roll wipes the book | **Your reservation has been canceled because of time out.** |
| After | A leftover stamp on login can also time out | Book again next window |

## Who can book

Walk `gldhall_1` or `gldhall_2`. **Kennedy**. **Trade**.

Only a **guild master** (rank **0**) gets a live **Reserve the arena** line. Anyone else sees it grey. After a booking the same line becomes **Get an entrance ticket**.

The hall text:

**It takes 1500gold to make a reservation of arena.** **Click the arena that you want to reserve. You will be able to get 50 tickets, and you can use arena for 2 hours.**

The reservation menu is unavailable to guild members who are not the guild master.

## Which arena today

The menu lists **Arena 1**– **Arena 8**. One booker per arena. You may hold only one arena at a time.

The world allows a click when **(calendar day + your city + arena number)** is **even**.

On an **odd** calendar day, Aresden can book even arenas (**2 4 6 8**) and Elvine can book odd arenas (**1 3 5 7**). The pairing flips on an even day.

The hall also prints **Aresden can use 2 4 6 8 arena in even number day. Elvine can use 1 3 5 7. in odd number day.** That sentence does not match the pairing above. Trust the refuse line if a yellow name still fails.

A traveler (side **0**) is still run through that day math. This client still greys the line unless they are a guild master.

## Confirm and refuse

A legal book spends **1500** Gold, stamps the window, and starts you at **50** tickets. The list prints **You were successful on booking arena!** The dialog is **You reserved the arena.**

| Refuse | Line |
| --- | --- |
| Last **5** minutes of the window | **This is not the available time for reserving..** / **Please try it again later.** |
| Someone else already has it, or a GM hold | **Selected arena is already reserved.** |
| Not enough Gold | **You don't have enough gold for reservation.** |
| Wrong city/day for that number | **This arena is not available today.** |
| You already booked another | **You already reserved other arena.** |

A failed click never takes Gold. The list also prints **Failed on booking arena.**

## Cancel

There is **no** hall cancel button.

| Who | What you see |
| --- | --- |
| Window roll (every **2** hours from the even-hour start) | **Your reservation has been canceled because of time out.** |
| Login after the stamped hour | The same timeout line. The leftover book is cleared |
| Organizer cancels the reservation | **Game master canceled your arena reservation.** |

An arena reserved by an organizer appears as **already reserved** to players.

A GM hold survives the two-hour wipe. A player book does not.

## Participants

Booking does not name a party. Tickets are how people get in ([Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-tickets)). Same-guild targets stay safe inside ([fight zones](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones)).
