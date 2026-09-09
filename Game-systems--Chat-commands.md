# Chat commands

A line that starts with `/` is a **command**. It is not [local](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) say. Helbreath consumes an unknown `/` line in silence.

How to open the draft is [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). For the typed list, see [player chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-commands). For the compact slash list, see [command quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Commands). The profile line sits on the [profile dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Profile-dialog).

## How a command is typed

Helbreath: type `/` and the rest. **Enter**. Same **0.7**-second gap as say. Shut-up and observer lock block `/` the same way they block talk.

Korean aliases exist in the game. English names below.

## Player commands on the world

| You type | Result |
| --- | --- |
| `/who` | **Total players connected: N.** |
| `/fi Name` | **Player Name is connected to the game server.** if they are on. Not on this game server: the world looks elsewhere. No confirmed miss line if they are offline |
| `/to Name` / `/to` | [Whisper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat) latch or clear |
| `/setpf text` | Stores your profile. Spaces become `_`. No confirm line |
| `/pf Name` | **Name Profile: text** (underscores shown as spaces). Offline: **Player Name is not connected to the game server** |
| `/rep+ Name` | Good rating if you qualify. You see **You gave a good evaluation to Name!** They see **Another player gave you a good evaluation.** |
| `/rep- Name` | Bad rating if you qualify. You see **You gave a bad evaluation to Name!** They get no that target line |
| `/hold` `/tgt Name` `/free` | [Follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands) |
| `/ban Name` | [Guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal). Master only. Online same-guild name leaves. Members (and you) see **Name has withdrawn from our guild.** Not master: **You don't have rights to use guildmaster command.** Not your member: **He is not your guild member.** Offline: the not-connected line |
| `/dissmiss Name` | Does nothing on the game |
| `/createparty` | Asks the world to make a party if you have none ([create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party)) |
| `/joinparty Name` | Meant to join that confirmed member’s party. Offline: not-connected. On the game the slash does not confirm you ([join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party)) |
| `/dismissparty` | Leave if you are in a party ([leave a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party)) |
| `/getpartyinfo` | Ask for the member list if you are in a party |
| `/deleteparty` | Same leave request if you have a party id |

`/fi` for a GM also names the map and tile. Players do not see that.

## Rating gates

The standing value is [rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating). `/rep+` and `/rep-` need level **15**, a city side, and no Criminal flag. A traveler or a Criminal sees **You must be a friendly citizen to evaluate other players.** A wait after a success prints **You can evaluate other players after N seconds.** Below level **15** is silent. Rating yourself prints the not-connected line.

## Commands that never leave the client

These do not go to the world:

| You type | Result |
| --- | --- |
| `/whon` | **Enable to listen to whispers.** |
| `/whoff` | **Unable to listen to whispers.** |
| `/shon` | **Enable to chat in public.** |
| `/shoff` | **Unable to chat in public.** |
| `/tooff Name` | **Character Name has been listed on the message refusing list.** (one name). Yourself: **You can't refuse your own messages.** Too long: **The character's name you want to refuse is too long.** |
| `/toon Name` | **Character Name has been released from the message refusing list.** if that name is the listed one |

F12 rows do the same listen toggles. The refuse list and those On/Off rows are [chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters).

`/showframe` and `/enabletogglescreen` only flip client debug. They are not gameplay.
