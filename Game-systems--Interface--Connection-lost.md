# Connection-lost screen

This is the **Connection Lost!** box. It replaces the world or a front-door screen after the socket drops. For how to retry a dead login, see [connection troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting). For what the world wrote when you dropped, see [character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving). For a planned world stop, see [shutdown dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shutdown-dialog).

The [waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) box is not this. Version mismatch sits later on this landing.

## What you are looking at

The field clears to black. A box sits at **162, 125**. **Connection Lost!** prints twice: once as the headline, once as the black line under it. A grey **Helbreath** mark sits in the lower left. The pointer is the ordinary cursor, not the hourglass. Music and the login jingle stop.

There are **no** buttons. Escape does **not** dismiss this Helbreath box.

## How you got here

The login host or the game host closed, or the send queue filled. A long command flood in the world (the client keeps a backlog) can also open this box.

A named login reject is **not** this. Password and account answers replace the [wait](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) with a result, not this title.

## What happens next

After about **five** seconds the game returns to the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu). Connect again from there.

If the client was launched with a command-line handoff token, the same five seconds open the [quit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quit) flow instead. Ordinary play returns to the menu.

You are not in the world. The character is no longer on the map. If you had already entered, the host still tries the logout write. If you had not, that session is discarded.

A [force-login](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Force-login) prompt on the next Connect means the host still thinks the name is in use. Wait, then retry.
