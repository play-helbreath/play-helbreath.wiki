# Forming and managing a party

<a id="create-party"></a>

## Create a party

A **party** is a same-side group of up to **8** players. There is no **Create a party** button. Helbreath forms a new party in two ways: someone with no party accepts your **Join a party.** click, or you type `/createparty`.

The first-hour click path is [join other players](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-party). This page is the create workflow. The visual guide sits on the [party dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Party-dialog).

<a id="create-party-who-can-start-one"></a>

### Who can start one

No level, Gold, or item. You must not already be in a party, and you must not be waiting on a join.

| Situation | Result |
| --- | --- |
| You have no party. Target is peace, same side, not busy. Target has no party and accepts | Target is registered first. You are then added |
| Same ask, target already has a party and accepts | You join theirs. That is not a new party |
| Target is attack mode, other city, or already handling a join | **Failed in joining the party...** |
| You click empty ground, yourself, or an NPC | **A character for party member has not been selected. You can not join party.** |
| `/createparty` while you have no party | You are registered first, alone |
| `/createparty` while you already have a party, or a join is pending | Silence |

Travelers (no city) can form with other travelers. An Aresden citizen and an Elvine citizen cannot.

`/joinparty Name` only asks an **existing** confirmed party. It does not create.

<a id="create-party-the-f5-path"></a>

### The F5 path

1. **Tab** to peace. They must be peace too.
2. **F5**, **Party**.
3. Click **Join a party.** The idle box says **You are not in a party.** / **You can make a party with / other players.**
4. **Click the character which you want to join.**
5. Click them. You see **You asked %s to join party.**
6. They see **%s offered you to join the party.** plus **Would you like to join party?** The offer also says share is **by the ratio of level**. The live split is even; that is [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience).

Accept (left button) while they have no party: the world makes the party **in their name**. Success opens **You joined the party.** on their client. You are then added and see the same joined box. They may also see **%s joined the party.** in the event list.

Cancel on your wait box stops the ask.

<a id="create-party-createparty"></a>

### `/createparty`

Type `/createparty` and **Enter** ([chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands)). No F5 wait screen. Success pops **You joined the party.** You are the only member until someone else joins.

A one-member party is legal. It dismisses when only one person would remain after a leave. That is leaving, not create.

<a id="create-party-first-member"></a>

### First member

The name registered first is the **accepter** on the F5 path, or **you** on `/createparty`. The member list does not print Leader. There is no leader title; that is [party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership).

Cap is **8**. For limits, see [party limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Party-limits). Create itself only needs one free slot.

<a id="create-party-failures"></a>

### Failures

| What happened | What you see |
| --- | --- |
| The world could not make the party | **Failed in joining the party...** (same box as a refused ask) |
| They refuse, enemy city, or attack mode | **Failed in joining the party...** |
| You never clicked a person | **A character for party member has not been selected. You can not join party.** |

The fail box also mentions enemy and peace. `/createparty` does not print those reasons when it is silent.

<a id="invite-party"></a>

## Invite a party member

A Helbreath party has **no Invite button** and no `/invite`. [Party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership) has no one who may send an ask. New names come in from the **outside**.

How that ask works is [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party). The visual guide sits on the [party dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Party-dialog).

<a id="invite-party-what-you-cannot-do"></a>

### What you cannot do

| You try | Result |
| --- | --- |
| A member clicks someone to pull them in | There is no such F5 line |
| `/invite Name` | Silence. Unknown `/` is dropped |
| `/joinparty Name` while you already have a party | **Failed in joining the party...** You are not inviting them |

You cannot set an expiry, a pending list, or a recall of an offer. Those controls do not exist.

<a id="invite-party-the-only-ask"></a>

### The only ask

The other player, with **no** party, uses **Join a party.** on **you** (any confirmed member). They must be peace and the same side.

| Their ask | What you see |
| --- | --- |
| It lands | **%s offered you to join the party.** / **Would you like to join party?** |
| You Accept | They join **your** group (cap **8**) |
| You Refuse | They see **Failed in joining the party...** |
| You never answer | The ask stays until they cancel. No expire line |
| You are attack mode, other city, or already handling a join | The fail box. You are not asked |

`/joinparty Name` is meant to skip the box and add **them** to an existing party. On the game it does not confirm on the client. Use **F5**.

Forming a brand-new pair is [create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party), not an invite.

<a id="join-party"></a>

## Join a party

**Join a party.** asks to enter a group that **already exists**. If they have no party yet, accept [creates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) one in their name first. The visual guide sits on the [party dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Party-dialog).

The first-hour click path is [join other players](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-party).

<a id="join-party-who-can-join"></a>

### Who can join

You must have no party and not be waiting on another ask. No level, Gold, or item.

Click **any** current member on this game server, not only the first name. They must be in **peace**. You and they must be the same side (both travelers, or the same city).

| Situation | Result |
| --- | --- |
| You have no party. Target is peace, same side, already in a party, and accepts | You are added. Cap **8**. For limits, see [party limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Party-limits) |
| Target has no party and accepts | A new party is [created](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) |
| Target refuses, is attack mode, other city, or already handling a join | **Failed in joining the party...** |
| You already have a party | **Failed in joining the party...** |
| The party already has **8** | **Failed in joining the party...** |
| You click empty ground, yourself, or an NPC | **A character for party member has not been selected. You can not join party.** |
| Target is not on this game server after you click | Wait box anyway. Nobody is asked. Cancel it |

There is no expire line. The ask lasts until they answer or you cancel.

<a id="join-party-the-f5-path"></a>

### The F5 path

1. **Tab** to peace. They must be peace too.
2. **F5**, **Party**, **Join a party.**
3. **Click the character which you want to join.**
4. You see **You asked %s to join party.**
5. They see **%s offered you to join the party.** plus **Would you like to join party?** The offer also says share is **by the ratio of level**. The live split is even; that is [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience).

Accept (left button) while they already have a party: you are added to **their** group. You see **You joined the party.** Members on this game server see **%s joined the party.**

Your member list may only show you until you click **See the list of party members.**

Cancel on your wait box stops the ask. Their refuse uses the same fail box as attack mode or the other city.

<a id="join-party-joinparty-name"></a>

### `/joinparty Name`

`/joinparty Name` is meant to add you to that person's confirmed party on this game server, with no offer box. Offline or on another game server: **Player Name is not connected to the game server.** If they have no confirmed party: silence.

On the game the slash does **not** put you in the party on your client. Use **F5**.

<a id="join-party-failures"></a>

### Failures

The fail box says **Failed in joining the party.** **Maybe the player rejected or the case you offered to enemy or you offered to player who is not in peace mode.** Full and “already in a party” use that same box.

<a id="party-leadership"></a>

## Party leadership

A Helbreath party has **no leader role**. The F5 window never prints Leader, Master, or a rank. Every confirmed member can do the same things. For the **8**-name lid, see [party limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Party-limits).

How the group is first formed is [create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party). How someone else gets in is [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party). There is no member [invite](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#invite-party).

<a id="party-leadership-who-is-first"></a>

### Who is first

The name registered first is the **accepter** of a **Join a party.** click, or **you** after `/createparty`. That name is only the first slot. The member list is plain names. It does not mark that person.

After a create, your client stores a different internal status than a later joiner. The idle party box still says the same three lines for both: **You are in a party.** / **You can withdraw from the party or / see the list of party members.**

<a id="party-leadership-what-every-member-can-do"></a>

### What every member can do

| Action | Who |
| --- | --- |
| Accept or refuse a **Join a party.** ask | Any confirmed member you clicked. Not only the first name |
| **See the list of party members.** | Any confirmed member |
| `$` [party chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat) | Any confirmed member on this game server |
| Share a same-map kill | Any living confirmed member on that map ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)) |
| **Withdraw from the party.** | Yourself only |

There is no kick. Removing another name is [remove a party member](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#remove-party-member). `/dismissparty` and `/deleteparty` leave **you**. That journey is leaving.

<a id="party-leadership-succession"></a>

### Succession

Nobody is promoted when the first name leaves. The remaining people stay equal. Transferring a title is [transfer party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#transfer-party-leadership). If only one person would remain, the party [dismisses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#disband-party). That is leaving, not a title change.

A dead member, a member on another map, or a member who is Pretend-Corpse is still a member. They are not a deputy.

<a id="transfer-party-leadership"></a>

## Transfer party leadership

You cannot hand a party to someone else. A Helbreath party has **no leader role**, so there is nothing to transfer. [Party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership) is the catalog.

<a id="transfer-party-leadership-what-you-cannot-do"></a>

### What you cannot do

| You try | Result |
| --- | --- |
| An F5 **Transfer** or **Promote** line | Those lines do not exist |
| `/leader Name` or `/passlead Name` | Silence. Unknown `/` is dropped |
| Leave so they become leader | Nobody is promoted. Remaining names stay equal |

There is no confirmation, no eligible-recipient list, and no failure line for a transfer that cannot start.

<a id="transfer-party-leadership-what-actually-changes-authority"></a>

### What actually changes authority

Nothing. Every confirmed member can already accept a [join](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party), read the list, `$` chat, and [withdraw](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party). The first registered name is only the first slot.

If you leave and one person would remain, the party dismisses. That is not a succession.

<a id="remove-party-member"></a>

## Remove a party member

You cannot kick another name from a Helbreath party. There is no Remove line, no `/kick`, and no master rank. [Party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership) is equal for every confirmed member.

They leave only by [withdrawing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party).

<a id="remove-party-member-what-you-cannot-do"></a>

### What you cannot do

| You try | Result |
| --- | --- |
| Click their name on **See the list of party members.** | The list is names only. No kick |
| `/kick Name` or `/ban Name` in party | `/kick` is silence. `/ban` is [guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal), not party |
| `/dismissparty Name` | The slash leaves **you**. It does not take a target |

You cannot confirm, refuse, or undo a removal you never started.

<a id="remove-party-member-how-a-name-actually-leaves"></a>

### How a name actually leaves

| Path | Who is removed |
| --- | --- |
| **Withdraw from the party.** | Themselves |
| `/dismissparty` or `/deleteparty` | Themselves |
| Logout or a failed server change | Themselves (Gate) |
| [Citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship) | The whole party breaks |

Death and Pretend-Corpse do **not** remove them. If they are the last leftover after someone else withdraws, the party [dismisses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party). That is not your kick.

<a id="leave-party"></a>

## Leave a party

**Withdraw from the party.** removes **you**. There is no kick. [Party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership) has no extra leave rule. The visual guide sits on the [party dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Party-dialog).

How you got in is [create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) or [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party).

<a id="leave-party-how-to-leave"></a>

### How to leave

1. **F5**, **Party**.
2. **Withdraw from the party.**
3. **Would you like to withdraw from the party?**
4. Confirm. The box says **withdrawing from the party.** **Please wait a moment.**

`/dismissparty` and `/deleteparty` ask the same leave. They have no confirm box ([chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands)).

Success: **You withdrew from the party.** Members still on this game server see **%s withdrew from the party.**

You stop sharing same-map kills ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)). `$` no longer reaches you. A `$` with no party still spends **3** SP in the game ([party chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat)).

<a id="leave-party-last-member"></a>

### Last member

If only one person would remain, the party ends. That person sees **Your party has been dismissed.** / **If the number of members is 1 the party dismisses automatically.** There is no separate Disband button ([disband a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#disband-party)).

Two or more left: the group stays. Nobody is promoted.

<a id="leave-party-other-ways-you-drop-out"></a>

### Other ways you drop out

| What happens | Party result |
| --- | --- |
| [Logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout) | Gate removes you. Others see a withdraw or a dismiss |
| [Change server](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) | A short Gate wait. If you never arrive, you are dropped |
| Take [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall) | The party is broken |
| Cancel a join wait after you are already confirmed | Same leave as withdraw |

Death and Pretend-Corpse do **not** remove you.

<a id="leave-party-if-withdraw-hangs"></a>

### If withdraw hangs

This Helbreath world does not send **Failed in withdrawing from the party.** The client still has that box and the tip **If you fail repeatedly, you can withdraw from the party by logging out.** Log out if **Please wait a moment.** never ends.

<a id="disband-party"></a>

## Disband a party

There is **no Disband button**. A Helbreath party ends when the last remaining member would be alone, or when every name has left. That path is [leave a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party).

[Party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership) does not give anyone an extra breakup command.

<a id="disband-party-what-you-cannot-do"></a>

### What you cannot do

| You try | Result |
| --- | --- |
| F5 **Disband the party.** | The line does not exist |
| `/disband` | Silence. Unknown `/` is dropped |
| `/dismissparty` or `/deleteparty` | You [withdraw](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party). Others stay if two or more remain |

There is no confirm-for-everyone box.

<a id="disband-party-how-the-party-actually-ends"></a>

### How the party actually ends

| Path | What members see |
| --- | --- |
| Withdraw (or logout) leaves one person | That person: **Your party has been dismissed.** / **If the number of members is 1 the party dismisses automatically.** |
| Everyone withdraws or logs off | The id is gone. No leftover group |
| Someone takes [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship) | The party is broken |

`$` and same-map share stop for anyone who is no longer in the id ([party experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party-experience)).

Two or more left: the group stays. Nobody is asked.
