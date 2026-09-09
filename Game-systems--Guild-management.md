# Creating and managing a guild

<a id="create-guild"></a>

## Create a guild

A guild is founded at **Kennedy** in your city’s Guild Hall. The counter and the other hall lines are [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services). This page is the founding transaction. The visual guide sits on the [guild dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guild-dialog).

There is no create-screen guild. Charisma’s create cap is **14**. The [Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma) gate is **20**.

<a id="create-guild-who-can-found-one"></a>

### Who can found one

The hall line **Make a new guild** lights when you are not in a guild, Charisma is **20+**, and level is **20+**. The world still refuses below level **100**.

| You must | Else |
| --- | --- |
| Walk into **your** city’s Guild Hall (`gldhall_1` / `gldhall_2`) | Enemy hall or a farm: **Failed on making a new guild.** / **Guild name already exists.** |
| Be a citizen of that city | A traveler sees the same fail box |
| Level **100** or more | Same fail box (the line already lit at **20**) |
| Charisma **20** or more | The line stays grey |
| **2000** Gold in the bag | Same fail box |
| Not already in a guild | The option remains unavailable |
| Not during [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) | The option is unavailable ([event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility)). Heldenian does not ([Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility)) |

No item is spent. Only Gold.

<a id="create-guild-how-to-found"></a>

### How to found

1. Left-click **Kennedy**. **Trade**.
2. **Make a new guild**.
3. **Enter a new guild name.** Type up to **20** letters. Empty and the word **NONE** keep Create dull.
4. Submit. **Making a new guild...**

How a name is shown, changed, or kept unique after this is [guild names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names).

<a id="create-guild-confirmation"></a>

### Confirmation

Success takes **2000** Gold.

**A new guild was made.** The typed name. **You are a GuildMaster.**

You are rank **0**. You are the only member. **F5** adds **(Name Guildmaster)** after your city line. `@` guild chat works if you are level **2** or higher ([guild chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat)).

Helbreath takes the **2000** before Log checks the name. A name Log already holds refunds the Gold and still shows **Failed on making a new guild.** / **Guild name already exists.**

Every other world refuse uses that same pair of lines. Already in a guild and Crusade stay silent.

<a id="guild-names"></a>

## Guild names

A guild name is chosen once, at [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild). It is not a character name. There is no rename.

<a id="guild-names-what-you-can-type"></a>

### What you can type

**Enter a new guild name.** Up to **20** letters. Spaces are allowed. The client sends spaces as `_`. Screens that print the name turn `_` back into a space.

| Typed name | Result |
| --- | --- |
| Empty | Create stays dull |
| **NONE** (that exact word) | Create stays dull |
| Any other 1–20 letters | The world is asked |

This box does **not** use the character-name letter-and- digit filter. Odd marks can be typed. A name the Log file cannot keep still comes back as the ordinary create fail.

<a id="guild-names-uniqueness"></a>

### Uniqueness

Helbreath Log will not keep two live guilds with the same file name. A clash is

**Failed on making a new guild.** **Guild name already exists.**

That pair is also used for other create refuses. Gold is taken first and refunded on a late name reject.

After [disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) the guild file is removed. The same spelling can be founded again.

<a id="guild-names-where-you-see-it"></a>

### Where you see it

| Place | What prints |
| --- | --- |
| **F5** city line | **(Name Guildmaster)** or **(Name Guildsman)** |
| Name over **you** | **Name Guildmaster** or **Name Guildsman** |
| Name over someone else | Same rank line after the client asks for their guild. **NONE** prints nothing extra |
| Create / disband boxes | The typed or current name |
| `@` / `^` | The speaker’s **character** name, not the guild name |

Hover titles such as **Your Guildsman,** are [guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks), not a second name.

<a id="guild-names-change-and-loss"></a>

### Change and loss

The name does not change while the guild lives. Leave, `/ban`, or disband sets your stored name to **NONE**. You are not in a guild then.

`@` matches the stored 20-letter name ([guild chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat)).

<a id="disband-guild"></a>

## Disband a guild

**Break up your guild** ends the guild for everyone. Only the **GuildMaster** (rank **0**) can do it. Founding is [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild). The other Kennedy lines are [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services). The visual guide sits on the [guild dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guild-dialog).

The **2000** Gold is not returned. You cannot undo it.

<a id="disband-guild-who-can-break-it-up"></a>

### Who can break it up

| You | Result |
| --- | --- |
| Master, **Break up your guild** at Kennedy | Confirm box |
| Anyone else | The line stays grey |
| You are not the guild master, or the selected guild is not yours | Silence |
| [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) | The option is unavailable. Heldenian does not ([Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility)) |

You must send the **current** guild name. The hall does that for you.

<a id="disband-guild-how-to-break-it-up"></a>

### How to break it up

1. Left-click **Kennedy**. **Trade**.
2. **Break up your guild**.
3. Confirm:

**Guild dismission:** Your guild name. **Break up your guild. Your auth-** **orization as a GuildMaster will** **be lost. And your guild members** **will be dismissed automatically.**

4. **Breaking up the guild...**

<a id="disband-guild-what-everyone-sees"></a>

### What everyone sees

Master: **Your guild has been dismissed**

Online members:

**\* Your guild was dismissed.** **You are not a guildsman any more.** **And you are a normal citizen.**

You stay a citizen of your city. Rank goes to **none**. The name on **F5** and over your head clears. `@` / `^` stop matching ([guild chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat)).

A member who was offline is told the next time they enter: the same dismissed box.

Log refusing the file write is **Failed on dismission of guild.** You stay the master.

<a id="guild-records"></a>

## Guild records

There is **no guild roster window**. You never open a ledger. The world still keeps a few facts so you stay in the same guild after logout.

The printed name is [guild names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names). Rank is [guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks).

<a id="guild-records-what-you-can-see"></a>

### What you can see

| You can see | You cannot see |
| --- | --- |
| Your name and rank on **F5** | A member list |
| Another player’s name and rank on hover | An officer log |
| Join, leave, `/ban`, and disband lines | An activity history |
| `@` / `^` if you still share the name | The internal guild id |

Nearby hover asks the world for that body’s guild. It does not dump the whole guild.

<a id="guild-records-what-is-stored"></a>

### What is stored

On **your character** (comes back when you enter):

- Guild name, or **NONE**
- Rank (**GuildMaster**, **Guildsman**, or none)
- An internal id you never see

On **Helbreath Log**, founding also writes a guild file: the master’s name, the founding city, and that same id. [Disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) deletes the file.

Join and leave were meant to add or drop names on that file. On the game those writes do not run. Who is in the guild is the set of characters that still carry the name.

<a id="guild-records-what-updates-the-record"></a>

### What updates the record

| Action | Your character | Helbreath guild file |
| --- | --- | --- |
| [Create](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild) | Name, master, new id | Created |
| [Join](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) | Copy the master’s name and id. Rank **12** | Not updated here |
| Paper leave / Kennedy leave | **NONE**, no rank | Not updated here |
| [`/ban`](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal) | Target cleared if they were online | Not updated here |
| [Disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) | Online members cleared | File removed |

If you were offline when the guild was broken up, Helbreath checks the file on the next enter. Missing or a different id: the same dismissed box as an online member.

Crusade build and teleport spots use the hidden id. Those journeys are [guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations).
