# Player chat commands

This is every player `/` line. For how the draft opens, see [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). For what each command *does*, see [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands).

For the first-hour send, see [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). For the compact slash list, see [command quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Commands).

Type `/` first. **Enter**. The same **0.7** s gap and shut-up lock as say. An unknown `/` is silence. It is not talk.


## World commands

These leave the client.

| You type | You see |
| --- | --- |
| `/who` | **Total players connected: N.** |
| `/fi Name` | **Player Name is connected to the game server.** if they are on. Offline has no confirmed miss line. A GM also sees map and tile |
| `/to Name` | Latch [whisper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat). Later unmarked lines go there |
| `/to` | Clear the target |
| `/setpf text` | Stores the [profile](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Profile-dialog). Spaces become `_`. No confirm |
| `/pf Name` | **Name Profile: text** (underscores as spaces). Offline: **Player Name is not connected to the game server** |
| `/rep+ Name` | **You gave a good evaluation to Name!** They see **Another player gave you a good evaluation.** |
| `/rep- Name` | **You gave a bad evaluation to Name!** They get no target line |
| `/hold` `/tgt Name` `/free` | [Follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands) |
| `/ban Name` | Master only. **Name has withdrawn from our guild.** Not master: **You don't have rights to use guildmaster command.** Not your member: **He is not your guild member.** Offline: the not-connected line |
| `/dissmiss Name` | Nothing in the game |
| `/createparty` | Ask to make a party if you have none |
| `/joinparty Name` | Meant to join that member. The game does not confirm you |
| `/dismissparty` | Leave if you have a party |
| `/getpartyinfo` | Ask for the member list |
| `/deleteparty` | Same leave request if you have a party id |

Korean aliases exist. English names above.

`/rep+` / `/rep-` need level **15**, a city side, and no Criminal. Traveler or Criminal: **You must be a friendly citizen to evaluate other players.** A wait: **You can evaluate other players after N seconds.** Below **15** is silent. Rating yourself prints the not-connected line.

For party slashes, see [create](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) / [join](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party) / [leave](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party).

## Client-only

These never leave.

| You type | You see |
| --- | --- |
| `/whon` | **Enable to listen to whispers.** |
| `/whoff` | **Unable to listen to whispers.** |
| `/shon` | **Enable to chat in public.** |
| `/shoff` | **Unable to chat in public.** |
| `/tooff Name` | **Character Name has been listed on the message refusing list.** Yourself: **You can't refuse your own messages.** Too long: **The character's name you want to refuse is too long.** |
| `/toon Name` | **Character Name has been released from the message refusing list.** if that name is the listed one |

F12 rows do the same listen toggles. For the refuse list, see [chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters) and [chat dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-dialog).

`/showframe` and `/enabletogglescreen` only flip client debug.
