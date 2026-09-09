# Guild membership

<a id="guild-membership"></a>

## Guild membership

Ordinary join and leave use Kennedy’s papers, then a **give**. Founding is [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild). Buying the papers is [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services). How you [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) is four tiles.

You can be in **one** guild. Rank on join is **12** ([guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks)). `/ban` is [guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal). The visual guide sits on the [guild dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guild-dialog).

<a id="guild-membership-join"></a>

### Join

1. Buy a **GuildAdmissionTicket** at Kennedy (about **5** Gold after Charisma).
2. [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) it to a **same-side GuildMaster**.
3. They see **Guild admission request:** and your name.
4. They decide.

You must not already be in a guild. Travelers and the other city just hand over an item; the master is not asked. [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) does **not** block this paper.

The paper is spent when the ask is sent.

| Master chooses | You see |
| --- | --- |
| Accept | **approval of joining the guild:** / **\* Your guild master approved your** / **submit. You bacame the guildsman.** (as printed) |
| Refuse | **Joining the guild failed:** / **\* The Guildmaster of this guild** / **refused to accept your submit.** |
| You logged off first | Silence. No join |

Others in the guild see **%s has joined your guild.** **F5** shows **(Name Guildsman)**. You take the master’s city label.

The client has **%s cannot join our guild.** / **Guild is full.** the world never sends that line. There is no confirmed playable member cap here. For limits, see [guild limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Guild-limits).

<a id="guild-membership-leave"></a>

### Leave

Two voluntary routes. A master cannot leave this way.

| You give a **GuildSecessionTicket** to | Result |
| --- | --- |
| Your GuildMaster | They are asked. Crusade makes this a normal give instead |
| **Kennedy** | You leave at once. **300** experience is lost (not below **0**). Crusade drops the paper at your feet |

Master accept: **approval of withdrawing from the guild:** / **You are not a guildsman anymore. And** / **are a normal citizen.**

Master refuse: you stay. **Withdrawing from guild failed.**

Others see **%s has withdrawn from our guild.**

Kennedy: **You gave N GuildSecessionTicket to Guildhall Officer.** A master or a traveler still loses the paper and does not leave.

<a id="guild-membership-rejoin"></a>

### Rejoin

Buy another admission paper and give it again. There is no wait. You cannot hold two guilds. A kick is not a stored [guild ban](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-bans).

<a id="guild-ranks"></a>

## Guild ranks

A Helbreath guild has **two** live ranks. There is no promote or demote command. For limits, see [guild limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Guild-limits). Founding is [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild). The printed name is [guild names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names). Ordinary join is [guild membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership).

<a id="guild-ranks-the-ranks"></a>

### The ranks

| Rank | What you see | How you get it |
| --- | --- | --- |
| None | No guild line | Not in a guild, or after leave / disband / `/ban` |
| **GuildMaster** | **F5** **(Name Guildmaster)**. Over you: **Name Guildmaster** | You [founded](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild) the guild |
| **Guildsman** | **F5** **(Name Guildsman)**. Over you: **Name Guildsman** | A master accepted your admission paper |

Hover on another body can say **Your Guildmaster,** / **Your Guildsman,** or the city form (**Aresden Guildmaster**, **Elvine Guildsman**, and the comma variants). Same-guild names use the “Your” line.

The world stores Guildsman as **12**. **F5** treats any rank above **0** as Guildsman. Name colors that pick “guildsman” look for **12** exactly. The game never assigns 1–11.

<a id="guild-ranks-what-each-rank-can-do"></a>

### What each rank can do

| Action | GuildMaster | Guildsman |
| --- | --- | --- |
| `@` / `^` [guild chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat) | Yes | Yes |
| Accept or refuse an admission / secession paper | Yes | No |
| **Break up your guild** | Yes | No |
| `/ban Name` | Yes | **You don't have rights to use guildmaster command.** |
| **Reserve the arena** / **Get an entrance ticket** | Yes | Line stays grey |
| [State-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points) Charisma below **20** | Blocked | Allowed |
| Leave with a secession paper or Kennedy | No | Yes |

For crusade commander and construct duties, see [guild participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Guild).

Removing one name with `/ban` is [guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal).

There is no captain, officer, or recruit title. `@` does not change with rank.

<a id="guild-ranks-succession"></a>

### Succession

Nobody is promoted if the master leaves play. The master cannot use the member leave path. Ending the guild is [disband a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild). There is no transfer command.

<a id="guild-bans"></a>

## Guild bans

Helbreath has **no guild ban list**. A master cannot lock a name out of the guild for a time, or forever, as a stored rule.

Removing someone who is already in is [guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal) (`/ban`). That is a kick. It is not a ban.

<a id="guild-bans-what-does-not-exist"></a>

### What does not exist

| Players often look for | in the game |
| --- | --- |
| A banned-names list | None |
| A duration or expiry | None |
| An unban command or Kennedy line | None |
| A refuse that remembers the last `/ban` | None |

`/ban` only works while the name is **online** on this game server and in your guild. It does not write an exclusion the next join can see.

<a id="guild-bans-how-a-master-still-says-no"></a>

### How a master still says no

The next [admission paper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) is a new ask. The master can refuse that box. Refuse is one decision. It does not store the name.

Anyone who is not in a guild can buy another paper and give it again. There is no wait after `/ban`, a paper leave, or a refused ask.

A traveler or the other city still cannot join that guild through the paper (side check). That is not a named ban.

<a id="guild-dismissal"></a>

## Guild dismissal

A **GuildMaster** removes one online member with `/ban Name`. There is no confirm box. How you type a slash is [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands). Who may use it is [guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks).

This is not [disband a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild). That ends the whole guild.

<a id="guild-dismissal-who-you-can-remove"></a>

### Who you can remove

| You type `/ban Name` | Result |
| --- | --- |
| You are the GuildMaster, they are online in **your** guild | They leave at once |
| You are not the master | **You don't have rights to use guildmaster command.** |
| They are online, but not in your guild | **He is not your guild member.** |
| They are offline, or not on this game server | **Player Name is not connected to the game server** |
| No name, or only `/ban` | Silence |

The name must match the character name (about **10** letters). A longer type-in is cut to **10**.

[Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) does not block `/ban`.

`/ban` your own name also works if you are the master. You leave. The guild is **not** broken up. Remaining members stay Guildsman with no master. Nobody can `/ban` or **Break up your guild** after that.

<a id="guild-dismissal-what-everyone-sees"></a>

### What everyone sees

There is no “banish” box on the game.

| Who | Line |
| --- | --- |
| You and the other members | **Name has withdrawn from our guild.** |
| The person you removed | No target line. Their **F5** guild line and the name over their head clear |

The client also has **You succeeded in banishing guildsman.** the world does not send it.

They stay a citizen of their city. Rank goes to **none**. `@` / `^` stop matching ([guild chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat)). Nearby players stop seeing their guild tag.

The world drops the online name from the guild file. Offline names stay until they are online and `/ban`’d, or they leave, or the guild is disbanded.

<a id="guild-dismissal-rejoin"></a>

### Rejoin

Buy another [admission paper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) and give it to a master. There is no wait. This slash does not keep a ban list ([guild bans](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-bans)).
