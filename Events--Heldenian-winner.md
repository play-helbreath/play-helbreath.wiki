# Heldenian winner state

This is **who won, and what stays**. For how you hear a mode end, see [event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory). For how a type is won, see [Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags). For the event, see [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian). For leaving the field, see [Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall).

## Who wins

| Type | Live win | Clock |
| --- | --- | --- |
| **1** | The other city’s `CT` / `AGC` are gone | More towers, then fewer deaths, then the last winner |
| **2** | An attacking **guild master** plants on `GodH` | Defenders keep the last winner |

A stored side of **0** is a tie. The overlay’s **Aresden Flags:** lines are deaths, not this result ([Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield)).

If an organizer ends the event early, the result still follows the tower and death totals for type **1**, or the previous winner for type **2**. An early stop does not freely choose a different winner.

## What you hear

Dialog **18** opens. Keep these spellings.

**Heldenian holy war has been closed!** then **Heldenian Holy war ended** **in favor of Aresden.** / **in favor of Elvine.** / **in a tie.**

A citizen of the winning city also sees **Congratulation.** **As cityzen of victory,** **You will recieve a reward.**

A citizen of the losing city sees **To our regret** **As cityzen of defeat,** **You cannot recieve any reward.**

Travelers and a tie get the close lines only. The top bar also prints **Heldenian holy war has been closed.**

No payout function was found ([event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards); [event rewards (reference)](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-rewards)). Heldenian does **not** convert the war pile.

## What stays

The last winner remains recorded for later pricing and the next event. Restarting the server does not resume the war.

| After-effect | Who feels it |
| --- | --- |
| Loser-city shop **×2** | Your city is the stored loser. Lasts until another Heldenian writes a side. Winner **0** applies no **×2**. Replaces Crusade **0.9** ([item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices)) |
| Next type **2** arrivals | Last winner lands `HRampart` **(81, 42)**. The other city **(156, 153)** ([Heldenian Rampart](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-rampart)) |
| Leftover creature-drop roll | A killer on the stored winner side uses the easier **3500** band. This is **not** gated on Heldenian being on |

The login screen does not announce the pricing side; shops still apply the last result.

## What does not change

Civilian teleport stays closed. The Tutelary pendant stays. Bag flags and unused scrolls stay. Summon points are not zeroed ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)).
