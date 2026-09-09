# Learning magic

The act of study: you click a name or use a manual, Gold or the manual leaves, and **F7** gains the bit — or it does not. Who may begin is [spell study requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements). ReqInt numbers are [spell requirements](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-requirements). Named spells sit in the [spell index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells). The first-hour door is [learn the first magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-learn).

## How you start

**Wizard Tower.** Talk to **Gandlf** on `wzdtwr_1` or `wzdtwr_2` ([wizard tower services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower)).

If F8 **Magic** is still **0**, a confirm opens instead of the list. Closing it sets **Magic** to **20**. No Gold moves. Then talk again.

The shop has ten circle tabs. Each row shows **Spell Name**, **Req.Int**, and **Cost**. Click an unknown name. There is no second confirm. Already-known rows are dull and do not send.

**Magic manual.** Double-click the icon. That is a one-shot [use](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item): **You used Name.** The icon is gone even when the study stays silent or fails. For named rows, see [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals).

You cannot study from a farm shop or from William.

## What it costs

For exact Gold per name, see [spell costs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-costs). The shop **Cost** is the exact Gold taken from the bag pile. It is not a [price](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices) quote: Charisma, Crusade, and Heldenian do not change it.

| Circle | Ordinary tower Gold |
| ---: | --- |
| One | **100** |
| Two | **120** (Recall) to **400** |
| Three | **300** to **800** |
| Four | **700** to **1100** |
| Five | **1200** to **2000** |
| Six | **2100** to **4200** |
| Seven | **5000** to **20000** |
| Eight | **15000** to **35000** |
| Nine | **5000** (Mass-Berkserk) or **27000** to **45000** |
| Ten | **35000** to **43000** |

Negative-cost names cannot be bought. Their manuals skip Gold. **GM-KILL** is not ordinary player study.

Gold leaves **only on success**. A refused buy leaves the pile alone. Spending the last coin deletes the Gold icon. Carry weight falls with the pile ([Gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold) ÷ 20).

A manual never charges Gold. It always consumes the icon.

## Outcomes

| Result | Gold | Manual | F7 | What you see |
| --- | --- | --- | --- | --- |
| Learned (tower) | Cost leaves | — | Name appears | **Magic(Name): learned!** |
| Learned (manual) | Unchanged | Gone | Name appears | **Magic(Name): learned!** |
| Fail, catalogue cost **> 0** | Unchanged | Gone if used | Unchanged | **Magic (Name):You failed learning magic! Insufficient Gold or Int.** |
| Fail, catalogue cost **≤ 0** | Unchanged | Gone if used | Unchanged | **Magic (Name): You failed learning!** and **INT must be more than N to learn.** |
| Already known | Unchanged | Gone if used | Unchanged | Silent |
| Unknown name | Unchanged | Gone if used | Unchanged | Silent |
| First-talk Magic grant | Unchanged | — | Unchanged | F8 **Magic** becomes **20** |

The “Insufficient Gold or Int” line also appears when you are simply not on a `wzdtwr` map. A manual for a positive-cost spell prints that same line when Intelligence is short, even though Gold was never checked. The six catalogue manuals have negative costs, so a short-INT use of those prints the **failed learning!** pair instead.

Off-tower and short-Gold buys use the fail line, not a **Not enough Gold.** shop refuse.

The bit is saved on the character. After **learned!**, the shop greys that row. Casting is [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic).

In the game, a later Intelligence drop can remove or temporarily disable spells ([spell study requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements)).
