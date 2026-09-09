# Event rewards

Event objectives can grant experience, contribution, points, or other rewards. The reward and delivery method depend on the event.

There is **no** F6 prize icon and **no** guild warehouse payout.

## Outcome table

| Outcome | Experience | Gold / item | Other |
| --- | --- | --- | --- |
| Crusade off, participation belongs to the current war, your city won | Level bonus, then pile **× 1.2** into Exp stock | — | Winner-city shop **0.9** until the next Crusade |
| Crusade off, participation belongs to the current war, other city / traveler, a city won | Same bonus, then pile **÷ 5** | — | — |
| Crusade off, participation belongs to the current war, draw (winner **0**) | Pile **÷ 6**. No bonus | — | Nobody gets **0.9** |
| Participation belongs to an earlier war | **0**. The **no XP** box | — | Duty and stored war contribution are cleared |
| Heldenian end, any side | **0** in the game | — | Winner dialog promises a reward. Loser shop **×2** |
| Heldenian start / join | — | — | Hire seed **CHR × 300**, cap **12000**. Not a prize |
| Heldenian legal flag plant | — | — | Summon points and war contribution. Cap **12000** |
| City War horn | **0** at the horn | — | Last winner multiplies later experience awards |
| Energy Sphere, own Middleland marker | Leftover melee stock possible | — | City contribution **+5** |
| Energy Sphere, enemy Middleland marker | Same leftover path | — | Contribution **−10**, client floor **0** |
| Energy Sphere, fight-zone marker | Notices only | — | Contribution **0** |
| Occupy Flag / Middleland weights | — | — | Score weight only. No prize icon |
| Apocalypse / **Abaddon** | Ordinary kill stock | Ordinary [drops](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Drop-probabilities) | No city stipend |
| Fight-zone bout | — | — | [ArenaTicket](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) is entry |
| Lottery use | — | — | Icon gone. No prize |
| William Talk | See quest rewards | See quest rewards | [Quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Quest-rewards) |

For shop cuts, see [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices).

## Crusade convert

Crusade must be **off**. The next **10 s** stock tick runs the convert ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)). You do not need to stand on the field.

1. Clamp war contribution at **300000**.
2. If your stored participation belongs to a different Crusade: stock **0**, then clear.
3. If winner **0**: stock **pile ÷ 6** (integer).
4. Else add the level bonus to the pile, then stock **pile × 1.2** (win) or **pile ÷ 5** (loss). The **× 1.2** truncates toward **0**.

| Level | Bonus added to the pile |
| --- | ---: |
| **1–80** | Level **× 200** |
| **81–100** | Level **× 100** |
| **101+** | Level **× 30** |

Duty does not change the cut. A traveler is never the winning city, so a real win uses the loss cut. The level bonus still applies.

Then duty, war contribution, participation record, and construction points go to **0**.

This convert writes Exp stock **directly**. City War rates below do **not** multiply it.

A new Crusade while you still have uncollected contribution from the previous war wipes the pile. Offline at the horn is not a forfeit.

## City War stock

The horn pays nothing. Later experience awards on the game are multiplied before they hit Exp stock, even while City War is **off**.

Your city matching the stored winner uses the high band. Everyone else uses the low band. Winner **0** (no war, or a draw) treats travelers as the high band.

| Level | Winner band | Other band |
| --- | ---: | ---: |
| **1–140** | **× 115** | **× 85** |
| **141–160** | **× 110** | **× 80** |
| **161–180** | **× 107** | **× 75** |
| **181+** | **× 100** | **× 70** |

Whether those were meant as percent cuts is **unknown**. The game uses the whole numbers.

## Heldenian

The victory box tells winners **You will recieve a reward** and losers **You cannot recieve any reward.** (those spellings). A reward payout is unconfirmed.

Loser-city buys stay **× 2** until another Heldenian writes a side. That **replaces** Crusade **0.9**.

For flag-plant and CHR seed, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points). They are a hire budget, not a bag prize.

## Energy Sphere

Middleland own marker **+5** city contribution. Enemy marker **−10**. A fight-zone marker shouts and does not move contribution. A traveler on Middleland is treated as an enemy marker.

A melee goal-in can stock leftover NPC experience (the ball row lists **3000**, then **÷ 3**). During Crusade that leftover is capped at **10**. A spell shove pays **no** experience.

## What never pays a prize icon

Occupy Flag weights, fight-zone bouts, Apocalypse close, and **LuckyPrizeTicket** use. Abaddon still uses the ordinary [drop](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Drop-probabilities) path.

## Related reading

[event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards) · [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards) · [Crusade rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards)
