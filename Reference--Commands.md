# Command quick reference

Player chat commands let you find people, manage conversations, direct followers, and use social features. For how the draft opens, see [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). For what each command *does*, see [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands). For the command list, see [player chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-commands).

Type `/` first. **Enter**. The same **0.7** s gap and shut-up lock as say. An unknown `/` is silence. It is not talk.

Name args are **10** letters ([text-field limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Text-field-limits)). Korean aliases exist. English names below.

## World commands

These leave the client.

| You type | Who | Result | If it fails | Details |
| --- | --- | --- | --- | --- |
| `/who` | Anyone | **Total players connected: N.** | Silence if locked | [Chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands) |
| `/fi Name` | Anyone | **Player Name is connected to the game server.** if they are on | No confirmed offline response | [Chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands) |
| `/to Name` | Anyone | Latch [whisper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat) | Bad name is silence | [Whisper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat) |
| `/to` | Anyone | Clear the target | — | Same |
| `/setpf text` | Anyone | Stores the [profile](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Profile-dialog). Spaces become `_`. No confirm | Empty text does nothing useful | [Profile dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Profile-dialog) |
| `/pf Name` | Anyone | **Name Profile: text** | Offline: **Player Name is not connected to the game server** | Same |
| `/rep+ Name` | Level **15**, city side, no Criminal | **You gave a good evaluation to Name!** They see **Another player gave you a good evaluation.** | Traveler / Criminal: **You must be a friendly citizen to evaluate other players.** Wait: **You can evaluate other players after N seconds.** Below **15**: silence. Yourself: the not-connected line | [Rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) |
| `/rep- Name` | Same gates | **You gave a bad evaluation to Name!** They get no target line | Same gates | Same |
| `/hold` | Summon master, not a traveler | Pack stands still | Bad name or empty pack: silence | [Follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands) |
| `/tgt Name` | Same | Pack attacks that other-city player on this map | Same-city, traveler, creature, NPC, or missing: silence | Same |
| `/free` | Same | Pack follows and will fight | Same | Same |
| `/ban Name` | Guild master | **Name has withdrawn from our guild.** | Not master: **You don't have rights to use guildmaster command.** Not your member: **He is not your guild member.** Offline: the not-connected line | [Guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal) |
| `/dissmiss Name` | — | Nothing in the game | — | [Guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal) |
| `/createparty` | No party yet | Ask to make a party | Already in one: silence | [Create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) |
| `/joinparty Name` | — | Meant to join that member | Offline: not-connected. The game does not confirm you | [Join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party) |
| `/dismissparty` | In a party | Leave | No party: silence | [Leave a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party) |
| `/getpartyinfo` | In a party | Ask for the member list | No party: silence | Same |
| `/deleteparty` | Have a party id | Same leave request | No party: silence | Same |

Quote **`/dissmiss`** as printed. It is not `/dismiss`.

## Client-only

These never leave.

| You type | Result | If it fails | Details |
| --- | --- | --- | --- |
| `/whon` | **Enable to listen to whispers.** | — | [Chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters) |
| `/whoff` | **Unable to listen to whispers.** | — | Same |
| `/shon` | **Enable to chat in public.** | — | Same |
| `/shoff` | **Unable to chat in public.** | — | Same |
| `/tooff Name` | **Character Name has been listed on the message refusing list.** | Yourself: **You can't refuse your own messages.** Too long: **The character's name you want to refuse is too long.** | Same |
| `/toon Name` | **Character Name has been released from the message refusing list.** if that name is the listed one | Wrong name: silence | Same |

F12 rows do the same listen toggles.
