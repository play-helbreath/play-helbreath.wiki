# Forced recall

A **forced recall** is the world sending you home. You do not click. You cannot refuse. [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) is the voluntary jump; target maps are the same (farm, town, or `default` by side and level).

Event pages own Crusade, Heldenian, Apocalypse, and City War schedules. For the three Apocalypse dumps, see [Apocalypse forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-recall). For what a mode blocks, see [event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions). For mode shouts, see [event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements). This page is the pull itself: the warning, the wait, and what fires it in ordinary play.

## What you see

| When | Helbreath line |
| --- | --- |
| A stay timer is set (and Crusade is off) | **You have N minutes to get forced recall. Recall is not available in the opposite town.** |
| Less than one minute left | **You'll be forced to recall soon.** |
| The pull fires | **Time has run out, you are forced to recall** |
| Apocalypse start on a wipe map | **You are recalled by force, because the Apocalypse is started.** |

There is no cancel. A [logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout) count does not stop it. Voluntary Recall from the enemy city is refused; the forced pull is the way out.

The jump does not fire while you are dead. After you stand up, the next check can take you.

A Helbreath trade is cancelled when the jump starts. Nearby players see you leave. Same-game server and [server-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) handoffs match other travel.

## Ordinary triggers

These fire in the game without an event starting.

| Trigger | Wait | Target |
| --- | --- | --- |
| Below the map’s **level-limit**, or above its **upper-level-limit** | None. The line, then home | Home table |
| Civilian / hunter on Middleland (and other `middle…` maps), `2ndmiddle`, city dungeons, or huntzone 3/4 (Crusade off) | None | Home table |
| Aresden citizen on an `elvine…` city map, or Elvine on `aresden…` | Weekday stay, then home | Home table (type **0** — this one is not blocked by the enemy-town Recall refuse) |
| Enemy farm or building (wrong city map-side) | Almost immediate | Home table |
| Jail (`arejail` / `elvjail`) | Up to **5** minutes | Home table |
| Fight zone (when that game server recalls arenas) | Until about **2** minutes before the current two-hour window ends | Home table |

Common level caps: `default` upper **20** (also [leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling)); dungeon 2 / 3 / 4 need **40** / **50** / **60**; city barracks often cap at **50**. Every map’s file limits are [map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions).

Enemy-town stay if the game server has not set another number:

| Weekday | Minutes |
| --- | ---: |
| Monday–Thursday | **3** |
| Friday | **15** |
| Saturday | **45** |
| Sunday | **60** |

A countdown longer than today’s cap is cut to “soon.”

Fight-zone admission is [reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations) then tickets. This page is only the arena clock that dumps you home.

## Event and cleanup pulls

| Trigger | Player-facing note |
| --- | --- |
| Crusade ends while you are still marked on a war map, or you are inside a building | The same “time has run out” line, then home ([post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall)) |
| Traveler standing in Aresden or Elvine city while Crusade is on | Almost immediate |
| Heldenian finale on a Heldenian map | Home after the finale clock ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)) |
| City War on `GodH` | Immediate home line |
| Apocalypse **starts** on a type-2 wipe map | The Apocalypse line, then home. |
| Apocalypse **is off** and you are still on an Apocalypse map | Silent home. No “time has run out” line |

Crusade locked-map time can still dump a successful pull onto the locked map instead of home.

Operators are not pulled.
