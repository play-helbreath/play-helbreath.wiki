# Notifications

A notification is **the game talking**, not a player line. Where the text sits is [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). For wrap and life, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text). The stacks sit on the [event and system log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log). How you type is [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). For exact message strings, see [notification-message index](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Notification-messages) and on [lookup](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Lookup).

## Shared rules

| Rule | Value |
| --- | --- |
| Channel | Pale green. No speaker name |
| Stack | Lower event list, about **5** s, six lines |
| Talk | Upper stack and **F9** are player chat. Nearby say skips the event list |
| Query box | A Talk title is a dialog, not this channel |

If the words are pale green and they do not start with a name, read them first when something fails.

## Every family

Each family has one owner. Do not copy the line here.

| Family | Example | Details |
| --- | --- | --- |
| Pickup / drop | **You got a Map.** / **You can't carry anymore items.** | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) |
| Equip | **You equipped Dagger.** | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |
| Gold / sell | **You got N Gold.** / **You cannot sell gold.** | [Gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold); [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories) |
| Bag / bank | **Your bag is full.** / **You cannot deposit items any more.** | [Carry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight); [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) |
| Modes | **Converted to attack mode.** / **Converted to running mode.** | [Combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode); [running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) |
| Safe attack | **Safe attack mode activated.** | [Safe attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack) |
| Hunger / rest | Hunger and logout counts | [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger); [logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout) |
| Level / traveler | **Travelers cannot level up to 20. Become a citizen.** | [Leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling) |
| Stats | **Your stat has been changed.** | [State-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points) |
| Quest | **Congratulations! You completed your quest!** | [Quest complete](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete) |
| Hunt remain | Remain and prize lines | [Hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services) |
| Party | **%s joined the party.** | [Create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) |
| Guild | Banished / not a member | [Guild services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services) |
| Study | Magic / skill train lines | [Learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) |
| Alchemy | **You successfully mixed a potion!** | [Alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy) |
| Manufacturing | **Item manufacture success!** | [Manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing) |
| Crafting | **Crafting failed** / contribution | [Crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting) |
| Fishing | Success / fail / disturbed | [Fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing) |
| Farming | No farm area | [Farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) |
| Special ability | **Use special ability!** and the eight clocks | [Special abilities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities) |
| Status | **You were bounded by a Hold Person spell!** | [Status effects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Status-effects) |
| Slate | **The ancient prophecy slate is completed.** / **You cannot use it right here.** | [Slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) |
| Angel | **You have received the Tutelary Angel.** | [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) |
| Lottery | **You draw a blank. Please try again next time..** | [Lottery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Lottery) |
| Observer | **Observer Mode On.** | [Pan view](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#pan-view) |
| Recall / force | **You can not recall in this map.** / **You are recalled by force, because the Apocalypse is started.** | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall); [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| Arena | **You were successful on booking arena!** | [Fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations) |
| Occupy | **You can't place flags here!** | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |
| Energy Sphere | Goal-in / drop / contribution | [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere) |
| Chat penalty | **You got a penalty that you can't chat for Nseconds** | [Chat restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-restrictions) |
| Crusade / Heldenian / Apocalypse | Mode start, gate, Abaddon, victory | [Event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements) |

System notices include action results, status changes, account messages, and event announcements. The tables above group them by the situation in which a player encounters them.

## World notices

These are game server-wide, not a bag result.

| Mode | What you hear | Details |
| --- | --- | --- |
| Crusade | Duty and construct notices. | [Event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements) |
| Heldenian | Start, end, victory, teleport, count | [Event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements) |
| Apocalypse | Gate open / close, force-recall, **Abaddon** kill | [Event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements) |
| Energy Sphere | Drop tile, goal-in, enemy portal | [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere) |

## What is not a notification

| Thing | Details |
| --- | --- |
| Player say / shout / party / guild / city / whisper | [Chat](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat) |
| Query titles and buttons | [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-dialogue) |
| Nameplates | [Display names](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Display-names) |
| Sound / BGM | [Music](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Music) |
