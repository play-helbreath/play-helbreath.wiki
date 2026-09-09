# Quest dialog

This is William’s **offer box** and the F5 **Quest card**. For who may ask, see [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services). For what the card means, see [quest track](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track).

## How an offer opens

Talk to **William** ([NPC talk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Npc-talk-dialog)). A matching row opens the same **258×339** talk scroll with **Accept** / **Decline**.

A refuse page is **OK**. Flavor Talk is **OK** or **Next**. Those do not take a mission.

The prize name is not printed. Contribution is.

| Kind | The box adds |
| --- | --- |
| Hunt | **Objective: slay N Name**, **Map: …** or **Location: Anywhere**, optional position, **Contribution:NPoints**, then **So, would you?** |
| Observe | **Objective: Observe the enemy**, the same location lines, then the same ask |
| Crusade jump | **Would you try this quest?** plus the plan lines |

**Accept** closes at once. There is no second confirm. [Accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept) writes the hold.

**Decline** only closes. You hold nothing.

## The F5 card

Open **F5**. Click **Quest** (**15, 340**). The sheet closes. This box opens **+20, +20** (**258×339**). You can drag it.

**OK** (right) closes it. The card cannot abandon a mission.

| Idle | Meaning |
| --- | --- |
| ** You are not on a quest.** | No hold |
| **Your quest has been cancelled.** | After civic cancel |

Hunt:

| Line | Meaning |
| --- | --- |
| **You are on a monster conquering quest.** | Still open |
| **You accomplished the monster conquering quest.** | Remain is **0**. Talk to William |
| **Rest Monster: N** | Named kills still needed |
| **Client: Cityhall Officer** | William |
| **Objective: slay N Name** | Body and original count |
| **Map: …** / **Location: Anywhere** | Where kills count |
| **Contribution: N** | What turn-in will add |

Observe uses **You are on an observation quest** / **You accomplished observation quest.** and **Objective: Observe the enemy**. No Rest Monster line.

A Crusade jump never writes a card.

**Congratulations! You completed your quest!** prints when remain hits **0** or the observe box is done. A voice clip plays.

## Cancel

On William’s **Offer** menu, **Cancel the Quest.** lights while you hold a mission.

Confirm **Do you want to cancel** / **current quest?**

Yes clears the hold. The card then shows **Your quest has been cancelled.** No on the card abandons.

For rules, see [cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel).

## Turn-in

Talk to William while the card says accomplished. [Complete](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete) pays. The prize is hidden until then.
