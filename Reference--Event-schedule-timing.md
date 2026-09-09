# Event timing

Use your server's schedule for start dates and time zones. These rules describe the clocks and phases of an event after it starts. There is no universal weekly timetable.

## Event clocks

| Event | Clock | Completion |
| --- | --- | --- |
| Crusade | No ordinary fixed duration | Destroy all four enemy strike buildings, or an organizer ends the event. |
| Heldenian: Battle Field | **45 minutes** from the start, including **5 minutes** of preparation | Battlefield victory or the event-end clock. |
| Heldenian: Rampart | **30 minutes** from the start, including **5 minutes** of preparation | Flag victory or the event-end clock. |
| Heldenian protected aftermath | **5 minutes** after battle closes | Post-event recall. |
| City War | **40 minutes** when automatic timing is enabled | Event-end clock or organizer action. |
| Apocalypse | Server-dependent calendar closure | Event closure, which is separate from killing Abaddon. |
| Fight zones | **2-hour** reservation windows | Reservation expires at the window boundary. |

Heldenian's preparation is included in its event clock. Battle Field therefore offers about **40 minutes** of fighting after preparation; Rampart offers about **25 minutes**. During preparation, the client can show **Magic casting is forbidden until real battle.**

## Concurrent events

Crusade and Apocalypse do not operate together. Apocalypse cannot begin while Crusade or Heldenian is active. Starting either of those wars can close Apocalypse. City War requires Crusade and Heldenian to be inactive.

## Fight-zone boundaries

Reservation windows begin at even hours. Booking is available until **5 minutes before** the end of a window. For example, the **14:00–16:00** window stops accepting reservations at **15:55**. All these times use the server clock.

An expired reservation reports **Your reservation has been canceled because of time out.** For availability by day and city, booking costs, and ticket rules, see [fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations).

Map daylight and weather use separate clocks. See [day and night](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Day-night-schedule), [weather](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weather-schedule), and [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules).
