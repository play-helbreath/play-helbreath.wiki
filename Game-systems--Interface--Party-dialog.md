# Party dialog

This is the **F5 Party window**. For how a group is first formed, see [create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party). For entering one that already exists, see [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party). For leaving, see [leave a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party).

## How it opens

Open **F5**. Click **Party** (**98, 340**). The sheet closes. This box opens **+20, +20** from that sheet (**258×339**). You can drag it.

`$` [party chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat) does not open this window. `/createparty` and `/joinparty` are typed lines ([chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands)).

## The home list

Three lines. Only the ones that apply light up (navy). Grey is dead. Hover is white.

| Line | When it works |
| --- | --- |
| **Join a party.** | You have no party |
| **Withdraw from the party.** | You are in a party |
| **See the list of party members.** | You are in a party |

Idle help if you have no party:

**You are not in a party.** **You can make a party with other players.**

If you are in a party:

**You are in a party. You can withdraw from the party or see the list of party members.**

**OK** (right) closes the window.

There is no **Create a party** line and no kick line. Names on the list do not print Leader.

## Join

**Join a party.** then:

**Click the character which you want to join. Press cancel button to cancel joining the party.**

Click a player in **peace**. Empty ground, yourself, or an NPC: **A character for party member has not been selected. You can not join party.**

While you wait:

**You asked Name to join party. Please wait until he responds.** Cancel stops the ask.

They see:

**Name offered you to join the party.** plus the share-exp lines and **Would you like to join party?**

The leftover says share is **by the ratio of level**. The live split is even. That is [party experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party-experience).

| Button | Result |
| --- | --- |
| Yes (left) | Accept |
| No (right) | Refuse |

Success:

**You joined the party.** **You can share the experience with your party. And you don't have to set the safe attack mode with your party.**

Fail:

**Failed in joining the party. Maybe the player rejected or the case you offered to enemy or you offered to player who is not in peace mode.**

## Withdraw

**Withdraw from the party.** then:

**Would you like to withdraw from the party?**

Yes waits:

**withdrawing from the party.** **Please wait a moment.**

Then **You withdrew from the party.**

Fail:

**Failed in withdrawing from the party.** **If you fail repeatedly, you can withdraw from the party by logging out.**

One remaining member dismisses the party:

**Your party has been dismissed.** **If the number of members is 1 the party dismisses automatically.**

## The name list

**See the list of party members.**

**The character name of your party.**

Up to **8** names. **OK** closes the list.
