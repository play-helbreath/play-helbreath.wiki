# Chat channels and privacy

<a id="local-chat"></a>

## Local chat

**Local chat** is the unmarked say. No prefix. People on this map, close to your tile, get the line. Colors and the three text places are [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). How to open the draft is [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). The first-hour send is [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat).

<a id="local-chat-how-to-send"></a>

### How to send

Helbreath: start typing. A dim strip just above the shell holds the draft (about **63** letters). **Enter** sends.

A second send inside about **0.7** seconds is dropped. You hear nothing. The draft is still remembered.

Empty after the curse filter is not sent. Other prefixes (`!`, `$`, `@`, `^`, `~`, `/to`) are the channel guide.

<a id="local-chat-who-hears-it"></a>

### Who hears it

Same map. At most **9** tiles east or west and **6** tiles north or south of you. You hear yourself.

That is **not** the full [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window (about **10** by **8**). Someone you can already see can still be too far for say.

| Situation | Result |
| --- | --- |
| In that box, same map | White / pale-gray `Name: text` in **F9**. A **4**-second bubble over the speaker |
| Outside the box, or another map | Silence |
| You have a whisper target set | The line is a `/to` whisper, not this page |
| You type `#` first while a whisper target is set | Nearby say. The `#` stays on the line |
| Crusade, you and they are both sided and opposite | They do not get it. Neutrals still do |
| Observer (not a GM) | You cannot send. You can still hear |
| Dead | You can still say |
| GM shut-up | Nothing leaves (**You got a penalty that you can't chat for Nseconds**) |

There is no Staminar Point cost and no level gate.

The line does **not** print on the event list. Shout, party, guild, city, and whisper do ([messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages)).

<a id="shout-chat"></a>

## Shout chat

**Shout** is the `!` line. It reaches everyone on **this** gameplay server, not only the tiles next to you. That is wider than [local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) and wider than city (`~`) talk.

<a id="shout-chat-how-to-send"></a>

### How to send

Helbreath: type `!` first, then the words. **Enter** sends. The next draft can keep the `!` if that was the last prefix. Same **0.7**-second gap and about **63** letters as local say.

`!` and `~` are IME-checked in the game. A rejected draft never leaves.

<a id="shout-chat-who-hears-it"></a>

### Who hears it

Everyone connected to this game server, on every map it hosts. Other gameplay servers do not get a player shout.

Red `Name: text` in **F9**. The same line also goes to the **upper** event list unless **F9** is already open ([messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages)). A **4**-second bubble still sits on the speaker if you can see them.

| Situation | Result |
| --- | --- |
| Level **11** or higher, **5** Staminar Point, not shut-up, alive | Line leaves. **5** SP is spent unless Firm Staminar is on |
| Level **10** or below, or fewer than **5** SP | Silence. No spend |
| Dead | Silence |
| GM shut-up | Silence (**You got a penalty that you can't chat for Nseconds**) |
| Crusade, you and they are both sided and opposite | They do not get it. Neutrals still do |
| Listener has public chat Off | They do not see it (**Unable to chat in public.**) |
| Observer (not a GM) | You cannot send |

A GM line can also go to other game servers as a notice. That is not a player shout.

<a id="shout-chat-how-it-differs"></a>

### How it differs

| Channel | Audience | Gate |
| --- | --- | --- |
| Local (no prefix) | **9** by **6** tiles on this map | None |
| Shout (`!`) | This whole game server | Level **11**, **5** SP, alive |
| City (`~`) | Same side, this game server | Level **2**, **3** SP, alive |

Public Off is a **listen** toggle ([chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters)). It does not stop you sending.

<a id="whisper-chat"></a>

## Whisper chat

A **whisper** is a private line to one character. Set a target with `/to Name`, then type as usual. The target and you get it. Nearby say does not.

<a id="whisper-chat-how-to-set-a-target"></a>

### How to set a target

`/to Name` then **Enter**. Separators ` `, `=`, or tab all work (`/to Name`, `/to=Name`). The name is at most **10** letters. Helbreath matches that name **exactly** (case matters).

| Result | Line |
| --- | --- |
| They are on this game server | **Whispering mode set with Name.** |
| They are on another game server | Same line after the world finds them |
| They are not in the game | No that line. Unmarked say stays [local](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) |
| `/to` with no name | **Whispering mode disabled.** |
| `/to` your own name | Nothing. The old target stays |

**Up** / **Down** while not already typing cycles the last **5** successful targets back into `/to Name`. There is no `/r`.

`/to` is a chat command. A GM shut-up or observer lock blocks it the same way it blocks say.

<a id="whisper-chat-how-to-send"></a>

### How to send

After the set line, type with **no** prefix. **Enter**. Gray `Name: text` in **F9** and on the **upper** event list unless **F9** is open ([messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages)).

| Situation | Result |
| --- | --- |
| Target still online (this game server or, in the game, another) | You and they get it |
| Target logged out | **Whispering mode disabled.** Later unmarked say is local |
| Target has Whisper Off | You still send. They do not see it (**Unable to listen to whispers.**) |
| You type `#` first | Nearby [local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat). The `#` stays. Target latch stays |
| You `/to` again | New target, or clear |
| Shut-up / observer | Nothing leaves |

There is no Staminar Point cost and no level gate.

<a id="side-chat"></a>

## Side chat

**Side chat** is the `~` line. Everyone on **your** city side, on **this** gameplay server, gets it. That is Aresden to Aresden, Elvine to Elvine, or traveler to traveler. The other city never hears it.

How you get a city is [Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation). This is not [shout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) (`!`) and not [guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat).

<a id="side-chat-how-to-send"></a>

### How to send

Type `~` first, then the words. **Enter**. The next draft can keep the `~`. Same **0.7**-second gap and about **63** letters as [local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat).

`~` is IME-checked in the game. A rejected draft never leaves.

Blue `Name: text` in **F9** and on the **upper** event list unless **F9** is open ([messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages)).

<a id="side-chat-who-hears-it"></a>

### Who hears it

Same side number, any map on this game server. Distance does not matter. Other game servers do not get a player `~`.

| Situation | Result |
| --- | --- |
| Level **2** or higher, **3** SP, not shut-up, alive | Line leaves. **3** SP is spent unless Firm Staminar is on |
| Level **1**, fewer than **3** SP, or shut-up | Silence. No spend |
| Dead | Silence |
| Aresden citizen | Other Aresden players on this game server (including hunters of that city) |
| Elvine citizen | Other Elvine players on this game server |
| Traveler (side **0**) | Other travelers on this game server |
| Listener has public chat Off | They do not see it (**Unable to chat in public.**) |
| Observer (not a GM) | You cannot send |

Public Off is the same listen toggle that hides [shout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) ([chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters)). It does not stop you sending.

There is no Crusade extra mute: the other city is already off this channel.

<a id="side-chat-how-it-differs"></a>

### How it differs

| Channel | Audience | Gate |
| --- | --- | --- |
| Local (no prefix) | **9** by **6** tiles on this map | None |
| Shout (`!`) | This whole game server | Level **11**, **5** SP, alive |
| Side (`~`) | Your side, this game server | Level **2**, **3** SP, alive |
| Guild (`@`) | Your guild, this game server | Level **2**, **3** SP |

<a id="party-chat"></a>

## Party chat

**Party chat** is the `$` line. Everyone in **your** party on **this** gameplay server gets it, on any map that server hosts. Distance does not matter. Joining the party is [create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) or [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party). The first-hour click path is [join other players](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-party).

<a id="party-chat-how-to-send"></a>

### How to send

Type `$` first, then the words. **Enter**. The next draft can keep the `$` if that was the last prefix. Same **0.7**-second gap and about **63** letters as [local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat).

Yellow `Name: text` in **F9** and on the **upper** event list unless **F9** is open ([messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages)).

<a id="party-chat-who-hears-it"></a>

### Who hears it

| Situation | Result |
| --- | --- |
| You are in a party, **3** SP, not shut-up | Line leaves. **3** SP is spent unless Firm Staminar is on. Every member on this game server with that party id gets it (including you) |
| You are not in a party, but you have **3** SP | Helbreath still spends **3** SP. Nobody hears it |
| Fewer than **3** SP, or shut-up | Silence. No spend |
| Dead | You can still send if the SP gate passes |
| Member on another gameplay server | They do not get this `$` |
| Member who left or logged out | They are not in the id list anymore |
| Crusade | No extra city mute. The party list is the list |
| Observer (not a GM) | You cannot send |

There is no level gate.

A `$` is not a whisper latch and not a shout. People outside the party never see it.

<a id="guild-chat"></a>

## Guild chat

**Guild chat** is the `@` or `^` line. Only people in **your** guild get it. Founding the guild is [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild).

`@` stays on this gameplay server. `^` also goes to guildmates on other game servers.

Green `Name: text` in **F9** and on the **upper** event list unless **F9** is open ([messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages)).

<a id="guild-chat-how-to-send"></a>

### How to send

Type `@` or `^` first, then the words. **Enter**. The next draft can keep that prefix. Same **0.7**-second gap and about **63** letters as [local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat).

| Prefix | Who must you be | Spend | Who hears it |
| --- | --- | --- | --- |
| `@` | In a named guild (not **NONE**), level **2** or higher, **3** SP | **3** SP unless Firm Staminar | Same guild name on **this** game server |
| `^` | Guild rank set (you are in a guild), level **11** or higher, **5** SP, alive | **3** SP unless Firm Staminar | Same guild on this game server **and**, in the game, other game servers |

The `^` gate asks for **5** SP but only spends **3**.

| Situation | Result |
| --- | --- |
| Gate fails (level, SP, shut-up, or `^` while dead) | Silence. No spend |
| No guild / name **NONE** | `@` matches nobody. `^` does not start |
| Crusade, you and they are both sided and opposite | They do not get it. Neutrals still do ([guild participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Guild)) |
| Observer (not a GM) | You cannot send |

There is no extra rank lock beyond “in a guild.” A member and a master use the same `@` / `^`.

<a id="chat-filters"></a>

## Chat filters

**Chat filters** hide incoming talk on **your** client. They do not stop you sending. The world still delivers the line.

How to type the slash forms is [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands). F12 rows are [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--System-menu). The visual guide sits on the [chat dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-dialog). Muted lines do not appear in the [chat log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log).

<a id="chat-filters-listen-toggles"></a>

### Listen toggles

Both start **On** each launch. They are not written to a file.

| Control | Hides | Lines |
| --- | --- | --- |
| **Whisper** Off, or `/whoff` | Incoming `/to` only | **Unable to listen to whispers.** On: **Enable to listen to whispers.** |
| **Shout** Off, or `/shoff` | Incoming [shout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) **and** [side](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#side-chat) (`!` and `~`) | **Unable to chat in public.** On: **Enable to chat in public.** |

Local say, [party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat), [guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat), and system notices still show.

<a id="chat-filters-one-name-refuse-list"></a>

### One-name refuse list

`/tooff Name` lists **one** character. Incoming talk from that name is dropped: say, shout, party, guild, side, and whisper. A new `/tooff` replaces the old name.

| You type | Result |
| --- | --- |
| `/tooff Name` | **Character Name has been listed on the message refusing list.** |
| `/tooff` your name | **You can't refuse your own messages.** |
| Name longer than **10** | **The character's name you want to refuse is too long.** |
| `/toon Name` when that name is listed | **Character Name has been released from the message refusing list.** |
| `/toon` some other name | The list stays. No line |

The match is exact (**10** letters). Relog clears the list.

<a id="chat-filters-what-is-not-a-filter"></a>

### What is not a filter

- Channel prefixes. Those choose who you send to.
- The curse converter on outgoing text ([chat restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-restrictions)).
- A GM shut-up (you cannot send).

<a id="chat-restrictions"></a>

## Chat restrictions

**Chat restrictions** stop a line from leaving, or change what people read. [Chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters) only hide incoming talk on your client.

<a id="chat-restrictions-shared-send-blocks"></a>

### Shared send blocks

These hit every channel and `/` command:

| Situation | Result |
| --- | --- |
| GM shut-up | Nothing leaves. **You got a penalty that you can't chat for Nseconds** |
| Observer (not a GM) | Nothing leaves |
| A second **Enter** inside about **0.7** seconds | Dropped. The draft is remembered |
| Empty after the curse list | Not sent |
| About **63** letters | The draft will not take more |

There is no player mute command. Shut-up is a GM penalty.

<a id="chat-restrictions-channel-gates"></a>

### Channel gates

Level, Staminar Point, and “must be alive” sit on the channel pages. A failed gate is silence and no spend.

| Channel | Extra gate |
| --- | --- |
| [Local](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) | None of those |
| [Shout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) | Level **11**, **5** SP, alive |
| [Side](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#side-chat) | Level **2**, **3** SP, alive |
| [Party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat) | **3** SP (empty party still spends) |
| [Guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat) `@` | Level **2**, **3** SP |
| [Guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat) `^` | Level **11**, **5** SP asked, **3** spent, alive |
| [Whisper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat) | Target latch |

<a id="chat-restrictions-content-changes"></a>

### Content changes

| What happens | What you see |
| --- | --- |
| A word on the client curse list | That word is rewritten, or the whole line is blanked and not sent |
| `!` or `~` fails the IME check | The draft never leaves |
| Incoming say / shout / side fails that check | The listener never sees it |
| [Confuse-Language](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) | About two times in three, letter pairs in the body become other syllables. Recipients read the scramble |

The curse list is a client file. This page does not print it.
