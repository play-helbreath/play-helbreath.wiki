# Loading screens

This is the **startup bar** that fills before the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu). For how to install and launch, see [install](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--README). If the bar never becomes a menu, use [startup troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting).

There is **no** second load screen when you change maps. A target stays in the world. For the connecting wait after login or Play, see [waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting).

## What you are looking at

A **640×480** loading art. A short bar sits in the lower right (**472, 442**). The bar grows from empty to full as the client reads front-door packs. A grey **Helbreath** mark sits in the lower left.

This Helbreath paint also shows the main-menu author credits here (Cleroth, Diuuude, Snoopy81).

There is **no** typed “Loading…” line in the game art. There are **no** buttons. The pointer is not used.

## How the bar moves

The bar is the only progress cue. The game advances it in steps of **4** as each pack group finishes, from **0** to **100**. A longer hold on one step means that pack is still opening. The bar jumping forward means the next group loaded.

You cannot skip it. Close during this mode does not open the [quit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--README) confirm.

**Success** is when the bar reaches full and the loading sprite is dropped. The game then shows the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu).
