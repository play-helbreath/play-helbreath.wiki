# Event announcements

This is **how the game tells you** a mode changed. For when it should fire, see [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules). For pale-green rules, see [notifications](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Notifications) and [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). The stacks sit on the [event and system log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log). For exact message strings, see [notification-message index](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Notification-messages).

## Shared kinds

| Kind | What you see | Means |
| --- | --- | --- |
| Opening | A top bar or pale-green start line | The mode or a gate is live |
| Prep | **Magic casting is forbidden until real battle.** | Heldenian targets work. Fight is not on yet ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)) |
| Phase | **Heldenian real battle has been started form now on.** | The **5** min prep ended (that spelling) |
| Strike | A top-bar meteor warning | A GMG fired ([Crusade Grand Magic](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-grand-magic)). Capitals take the hit about **5** s later |
| Result | A victory / contribution box, or **Abaddon is destroyed by Name** | A city won, or the Apocalypse boss fell ([event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory)) |
| End | **Heldenian holy war has been closed.** / **The portal to the Apocalypse is closed.** ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)) | The mode or gate is off |
| Force | **You are recalled by force, because the Apocalypse is started.** | A wipe map dumps you |
| Booking | **You were successful on booking arena!** / time-out cancel | A fight-zone window, not a city war |
| Silent | City War death counts | This client never paints them |

A query box (duty pick, Gail menu, Heldenian victory dialog **18**) is **not** the event list ([NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-dialogue)).

## Opening

| Mode | Line | Details |
| --- | --- | --- |
| Crusade | Citizens get the duty box. Travelers get help, not a duty | [City hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall) |
| Heldenian | **Teleport to Heldenian field is available from now.** plus the prep line | [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian) |
| Apocalypse | **The portal to the Apocalypse is opened.** | [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse) |
| Energy Sphere | **Energy sphere was dropped in (X, Y) of middleland!** | [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere) |

Crusade help text may describe a weekly schedule. Start times depend on the server; see [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules).

## Phase and strike

Heldenian fight-on uses the **form now on** line. Tower counts on `BtField` are an overlay, not chat.

A Crusade meteor is a top-bar warning, then strike art on the enemy capital ([Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor)). Destroyed halls can leave `fire2` ([dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects)).

## Result and end

| Mode | Result | End |
| --- | --- | --- |
| Crusade | Contribution box: win / loss / **no XP**. First the **All out war finished!** box ([Crusade victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-victory)) | Mode-off notify. Duty clears |
| Heldenian | Dialog **18**: **You will recieve a reward** / **You cannot recieve any reward.** ([Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner)) | **Heldenian holy war has been closed.** |
| Apocalypse | **Abaddon is destroyed by Name** | Gate-closed top bar. Killing Abaddon does **not** end the mode ([Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion)) |
| City War | None in the game | None in the game |
| Energy Sphere | **Aresden Name: Goal in!** / **Elvine Name: Goal in!** or the enemy-portal shout | The ball is gone |

Crusade win text in the contribution box talks about a **prize**. The convert is experience, not an F6 icon ([event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards); [event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards)).

## Force and booking

For ordinary enemy-town minutes, see [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall). Heldenian start dump prints **Characters will be recalled by force as Heldenian begins.** ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)). Apocalypse start on Infernia / Procella uses the Apocalypse line above.

Fight-zone success and **Your reservation has been canceled because of time out.** are detailed in [reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations).

Occupy only shouts when a plant fails: **You can't place flags here!** ([event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items)).
