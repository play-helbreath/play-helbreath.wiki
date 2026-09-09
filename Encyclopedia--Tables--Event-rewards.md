# Event rewards

This is the **event → reward** index: what a mode pays, and when. For how it is paid, see [event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards). For what you must do, see [event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives). For compared totals, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring). For bag icons, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items). City **Contribution** is not Crusade **war contribution** ([contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution); [event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution)). For exact later cuts, see [event rewards (reference)](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-rewards).

## Every mode

| Mode | Pays | Does not pay |
| --- | --- | --- |
| Crusade | War contribution → [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience). Winner shop **0.9** | No F6 prize icon |
| Heldenian | Loser shop **×2**. Flag plant fills summon points and war contribution | Victory dialog promises a reward. No payout was found |
| Apocalypse | Ordinary piles from the route and **Abaddon** | No city prize, no war-contribution convert |
| City War | Last winner changes later experience stock | No end XP, no item, no contribution |
| Occupy Flag | Heldenian plant fills points. Middleland tiles weight score | No prize icon |
| Energy Sphere | Own portal contribution **+5**. Enemy **−10** | Fight-zone structures shout and do not move contribution |
| Fight zones | [ArenaTicket](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) is entry | No scoreboard Gold or quest prize |

For shop cuts, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices).

## Crusade

War contribution is a second number. Enemy-player kills and some structure kills fill it during the war ([EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit); [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units)).

When Crusade is off, the next experience-stock check converts a matching event registration ([Crusade rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards)):

| Outcome | What you get |
| --- | --- |
| Your city won | A level bonus, then **1.2** × the stored points |
| Your city lost | The same level bonus, then the points **÷ 5** |
| Draw | Points **÷ 6**. No level bonus |
| Registration belongs to a different event | **0**. The client can print a no-XP result |

The stored pile is clamped at **300000** first. Duty, the event registration, and the points then go to **0**. Construction / summon points also clear. No unique item is created.

A previous-loser commander who picks that duty again can start the next war with extra construct points.

Winner-city buys stay cheaper until another Crusade records a new side ([prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices)).

## Heldenian

Start seeds summon points from Charisma (**× 300**, cap **12000**). That is a hire budget, not a prize ([command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)).

A legal flag plant adds summon points and war contribution. Heldenian end does **not** run the Crusade convert. Leftover bag flags and unused scrolls stay.

The victory box tells winners **You will recieve a reward** and losers **You cannot recieve any reward.** (those spellings). No Heldenian payout function was found in the game.

A Heldenian-loser city pays double in shops until another Heldenian records a new side ([Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner)).

## City War

For the event, see [City War](https://github.com/play-helbreath/play-helbreath/wiki/Events--City-war).

No end-of-war experience, no item, no contribution path.

The last stored winner changes later experience stock for everyone, even while City War is off. Your city on that side gets the high band; everyone else gets the low band. The bands change at levels **140**, **160**, and **180**.

On the game the stock is multiplied by large whole numbers (winner **115** at or below **140**, others **85**). Whether those were meant as percent cuts is **unknown**. Winner **0** (no war yet, or a draw) treats travelers as the high bracket.

## Occupy Flag and the ball

For middleland weights, see [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag) and [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). They do not create a prize icon.

The ball pays city contribution on Middleland only ([Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Events--Energy-sphere)). A melee goal-in can stock a small leftover experience amount; the catalogue ExpDice is **0**. It does not pay prize Gold.

## Apocalypse and arenas

Killing **Abaddon** is a notice and a [boss](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bosses) pile, not a city stipend ([drop tables](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Drop-tables); [Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion)).

Booked arenas pay nothing for a bout ([fight zones](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones)).
