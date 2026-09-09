# Crusade rewards

This is **what the event pays**. For the pile, see [Crusade contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-contribution). For who won, see [Crusade victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-victory). For how any mode pays, see [event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards). For the shared table, see [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards). For exact convert math, see [event rewards (reference)](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-rewards). For shop math, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices).

## There is no prize item

The horn box talks about a **prize**. Nothing is created in the bag. There is no F6 icon and no guild warehouse payout.

What you get is experience, then cheaper winner-city buys.

## Experience convert

Crusade must be **off**. The next [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience) stock tick sees a matching event registration. You do not need to stand on the field.

The pile is clamped at **300000** first.

| Your state | What is added to Exp stock |
| --- | --- |
| Same city as the winner | Level bonus, then **1.2** × the pile |
| Other city, or traveler side **0**, and a city won | The same level bonus, then the pile **÷ 5** |
| Draw (winner **0**) | Pile **÷ 6**. No level bonus |
| Registration belongs to a different event | **0**. The **no XP** box |

Level bonus (win or loss, not draw):

| Level | Added into the pile |
| --- | ---: |
| **1–80** | Level **× 200** |
| **81–100** | Level **× 100** |
| **101+** | Level **× 30** |

Duty does not change the cut. A traveler with a matching event registration is not the winning city, so a real win uses the loss cut. They rarely have target points. The level bonus still applies.

Then duty, war contribution, and event registration go to **0**.

## What the convert box says

| Notify | Dialog **18** |
| --- | --- |
| Positive pile (win, or a draw that still had points) | **Congratulations! Your nation** / **was victory in the battle!** / **You will receive** / **a prize** / **Experience point of the battle contribution:** / **+NExp Points!** |
| Negative pile (loss) | **Unfortunately! Your country** / **have lost the all out war.** / **As a losser citizen** / **the prize that accomplishes** / **will not be given.** |
| **0** / expired registration | **The battle that you have participated** / **is already finished** / connect between wars to receive **the prize** |

Keep **was victory**, **losser**, and **have lost**. A draw with unspent points can show the congratulations box even though the cut was **÷ 6**.

## Shop cut

Winner-city buys multiply by **0.9** until another Crusade writes a side. A draw (winner **0**) gives that cut to nobody. Heldenian **×2** replaces this **0.9** ([item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices)).

Heldenian loser **×2** is a different war ([prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices)).

## Forfeit

| What went wrong | Result |
| --- | --- |
| You log into a **new** Crusade still holding the previous event registration | Pile wiped. Previous war denied |
| Your registration belongs to a different event | **no XP** |
| Convert on a no-reward map | Stock can be thrown away on the flush |

Offline at the horn is not a forfeit. The next matching tick still pays.
