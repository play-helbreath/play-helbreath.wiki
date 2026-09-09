# Spell study requirements

Spell study requires enough Intelligence and either a spell offered at a Wizard Tower or a suitable manual. Once learned, a spell appears in the **F7** magic book. See [learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) for the purchase procedure and [spells](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells) for individual requirements.

## Who may try

Any character. There is **no** city, traveler, class, level, or [Magic attribute](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-attribute) gate. You do **not** need a lower circle first. Circle Ten is legal the moment Intelligence and the door below allow it.

[Strength](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation) is not a study gate. This Helbreath client does not print a Strength requirement.

## Intelligence

Every catalogue name has a **ReqInt**. The live check is **Intelligence + Angel Intelligence ≥ ReqInt**. The fail line still reads **INT must be more than N to learn.** Create-screen maximum is **14**, so [Magic-Missile](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence) waits on later Level Up points.

| Circle | Lowest ordinary ReqInt | Typical ceiling |
| ---: | ---: | ---: |
| One | **18** | 20 |
| Two | **20** | 26 |
| Three | **20** | 30 |
| Four | **30** | 38 |
| Five | **42** | 50 |
| Six | **52** | 60 |
| Seven | **67** | 112 |
| Eight | **105** | 160 |
| Nine | **70** (Mass-Berkserk) | 185 |
| Ten | **180** | 200 |

For exact ReqInt numbers, see [spell requirements](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-requirements). **Resurrection** is ReqInt **0** and is not a tower buy.

## Wizard Tower door

Talk to **Gandlf** on `wzdtwr_1` or `wzdtwr_2` ([wizard tower services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower)). The shop lists **Spell Name**, **Req.Int**, and **Cost**. You need all of these:

| Need | Why |
| --- | --- |
| Standing on a `wzdtwr` map | Farm and shop maps refuse the buy |
| F8 **Magic** above **0** | The shop will not open at mastery **0** |
| A Gold pile at least the printed **Cost** | Short Gold fails the buy |
| Printed **Cost** **≥ 0** | A negative cost cannot be bought |
| The name still unknown | Already-known clicks stay silent |

If your F8 **Magic** mastery is **0**, talking to Gandlf first opens a confirmation instead of the spell list. Closing it grants **20** Magic mastery. You must still meet each spell's Intelligence requirement and learn the spell separately before it appears in F7.

## Manual door

Use a magic manual from your inventory to learn its spell without a tower visit or a Gold payment. You still need enough Intelligence, and using a manual does nothing if you already know the spell.

These catalogue manuals teach a named spell ([manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals)):

| Manual | Spell | Tower buy? |
| --- | --- | --- |
| IceStormManual | Ice-Storm | No (cost **−1**) |
| MassFireStrikeManual | Mass-Fire-Strike | No (cost **−1**) |
| BloodyShockW.Manual | Bloody-Shock-Wave | No (cost **−1**) |
| CancelManual | Cancellation | No (cost **−200**) |
| I.M.CManual | Inhibition-Casting | No (cost **−200**) |
| E.S.W.Manual | Earth-Shock-Wave | No (cost **−1**) |

**GM-KILL** also has a negative cost. It is not ordinary player study.

**Resurrection** is available while a **ResurWand** is equipped in the right hand. Taking off the wand removes the spell. There is no known Resurrection manual.

## Already known, then lost

A name you already know cannot be bought again. The shop greys it. The server stays silent.

In the game, a [Majestic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Majestic) Intelligence drop **clears** every spell whose ReqInt is now above Intelligence. You may study those names again if you still meet the door.

Taking off an **INT** [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) temporarily disables spells whose requirements now exceed your base Intelligence. They leave the usable magic book and cannot be purchased again; equipping the INT Angel restores them.
