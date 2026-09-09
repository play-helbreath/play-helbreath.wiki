# Shutdown dialog

The shutdown dialog warns that the game server is about to stop. Log out through **F12 → Log Out** when the warning appears. Closing the warning does not cancel the shutdown.

## How it opens

A shutdown notice plays a sound and opens a **315×171** dialog, initially at **162, 40**. You can drag the window. A further notice updates the page if the dialog is already open.

There is no cancel action. **OK** only hides the warning.

## Warning page

The dark-red heading reads **GameServer will be shut down soon!** A minutes-based heading, **GameServer will be shut down after N Minutes!**, may also appear when a countdown is supplied.

The warning text reads:

**You have to logout now to save your data safely. After beginning of shutdown, user's data are not saved and the lost data cannot be recovered. So be careful!!**

Select **OK**, then use **F12 → Log Out** to close your session cleanly. See [character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving).

## Started page

When shutdown starts, the heading changes to **Shutdown has started.!!!!** The message reads:

**Your connection will be lost automatically soon. Don't drop items or give them other people. Data could be lost. And lost data cannot be recorvered.**

Avoid dropping, giving, or rearranging items after this warning. **OK** still only hides the dialog.

## After disconnection

The session ends with **Connection Lost!** Return to the main menu and log in after the server is available again. See [connection lost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Connection-lost).
