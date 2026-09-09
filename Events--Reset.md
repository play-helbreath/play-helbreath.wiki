# Event reset

At the end of an event, structures, duties, and scores reset at different times. This reference explains what carries over to the next event. See [event cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Cleanup), [post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall), and [reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards) for the end-of-event sequence.

## What is ready again

| Piece | After cleanup | Next start |
| --- | --- | --- |
| Strike hall HP | Building still there | Restore to **13** |
| Crusade structures / walkers | Gone | Placed at the next Crusade start or recalled by a commander |
| Heldenian towers / gates | Often still standing. Next start wipes ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)) | Recreated for that type |
| Apocalypse gates and object cap | Closed / restored ([Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion)) | Wipe again on Infernia / Procella |
| Team overlay / death piles | Off | Zero at the next Heldenian / City War start |
| Construct / summon points | Crusade convert → **0**. Heldenian end keeps the field | Crusade **0** (a previous commander bonus can carry over). Heldenian **CHR × 300** ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)) |
| War contribution | Stays until Crusade convert | **0** at the next Crusade / Heldenian start |
| Duty | Cleared on convert | William picker again |
| Fight-zone book | Window over | Next even-hour slot |

A server restart does not automatically resume an interrupted war. The last recorded winner remains relevant to subsequent prices and rewards, but event structures require another event start.

## What is not reset

| Piece | Why it stays |
| --- | --- |
| Last Crusade winner | Winner-city shop **0.9** until another Crusade writes a side |
| Last Heldenian winner | Loser-city shop **×2** until another Heldenian writes a side ([Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner)) |
| Last City War winner | Later Exp-stock bands, even while City War is off |
| Inventory flags, unused scrolls, farm crops | Not event state |
| Civic NPCs and shops | They never left |
| `fire2` | Own **50** min timer |

When no city has won yet, or after a Crusade draw, the result treats travelers as the high City War stock bracket ([event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards)).

## Next-cycle clocks

The next Crusade or Apocalypse begins according to the server's schedule or an organizer's announcement ([event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules)).

The next Heldenian or City War also depends on the server's scheduling arrangement.

Fight zones keep their even-hour windows whether a city war ran or not.
