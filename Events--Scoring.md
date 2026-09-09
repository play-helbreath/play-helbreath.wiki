# Event scoring

This is **how a mode compares N**. For personal war contribution, see [event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution). For what a win pays, see [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards). For how it is paid, see [event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards). For what ends the war, see [event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives). For kinds, see [event objective kinds](https://github.com/play-helbreath/play-helbreath/wiki/Events--Objectives).

## Every mode

| Mode | What is compared | Tie | Display |
| --- | --- | --- | --- |
| Crusade | Remaining strike halls (**4** per city) | No running tie. The war runs until one city hits **0** | No overlay. You see the halls |
| Heldenian type **1** | Remaining `CT` / `AGC`, then deaths | More towers, then fewer deaths | `BtField` overlay |
| Heldenian type **2** | A master plant on `GodH` | Timer keeps the last winner | No type-**1** overlay |
| City War | Citizen deaths on Heldenian maps | Equal is a draw | Sent to `HRampart`. This client never paints it |
| Occupy Flag | Middleland tile weights | Neutral starts at **0** | No scoreboard |
| Energy Sphere | Last shove into a marker | One ball at a time | Goal-in shouts |
| Apocalypse | None | Not a city score | **Abaddon** kill line |
| Fight zones | None | No scoreboard | Booking lines only |

Personal [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution) and Crusade **war contribution** ([event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution)) are not these totals.

## Crusade

The compared number is how many enemy halls still have HP. Each footprint starts at **13**. Zero disables that hall ([event structure life](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures); [Crusade victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-victory)).

Mana stock on the GMG is a charge, not a city score. A meteor result can print casualty counts. Destroying the GMG stops strikes. It does not add a point.

There is no stock time-limit score.

## Heldenian

Type **1** starts both cities at **46** remaining towers. A wipe of the other line can end the war. If the clock fires first, more towers win, then fewer deaths. For the stored side, see [Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner).

Players on `BtField` see an overlay ([Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield)). The client prints:

- **Aresden Flags:** (twice)
- **Aresden's rest building number:**
- **Elvine's rest building number:**

The two **Flags** lines are **death** counts, not planted poles. The building lines are towers left.

Type **2** does not use that tower race. A master plant ends it. Flag counts on the fortress are stored; they are not the type-**1** overlay.

## City War

Each citizen death on a Heldenian map adds **1** to that city’s pile. Travelers do not count. Fewer deaths win. **0–0** is a draw.

City War does not display a running death total in the ordinary interface. Consult the event announcement for the result ([City War](https://github.com/play-helbreath/play-helbreath/wiki/Events--City-war)).

## Occupy Flag and the ball

Three Middleland tiles weight the score: **2**, **1**, and **1** ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag); [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources)). In the game that walk is never called. They are not legal plants.

A goal-in is one event. Own portal and enemy portal change city contribution, not a running ball score ([Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Events--Energy-sphere)).

## What is not a score

| Number | Details |
| --- | --- |
| War contribution | [Event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution); [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards) |
| City **Contribution (N)** | [Contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution) |
| EK | [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) |
| Summon points | [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points) |
| Arena tickets left | [Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) |
