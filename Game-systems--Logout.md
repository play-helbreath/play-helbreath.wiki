# Logout

**Logout** is how you leave the world on purpose and land on the roster. The F12 buttons live on [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--System-menu). The [character write](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving) runs when this count finishes (or when the socket drops after you have entered).

## Start the count

1. Open **F12**.
2. Click **Log Out**.
3. Wait. The event list prints **Logging out...11** down to **1**.
4. You return to the character roster.

Helbreath also opens that window with **X**. Click **Log Out** again to stop: **Logout count stopped.** The window closes.

You can start this count while dead. That is the other door on [first death](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-death) besides Restart.

## What stops it

| Event | Result |
| --- | --- |
| Second **Log Out** click | Count cleared. You stay in the world |
| Hit Point goes down | Count cleared. **Logout count cancels if HP decreases during the countdown.** |
| A forced logout from outside | Count **cannot** be cancelled |

A force line reads **You are forced to logout from outside. You cannot cancel this logout count.** That count is **5** seconds.

## Abnormal exit

| How you leave | What happens |
| --- | --- |
| Count finishes | Save (if you had entered), roster |
| Client crash or pull the cable after enter | Same save-logout write. The visual **Connection Lost!** For box, see [connection-lost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Connection-lost) |
| Drop **before** the world finishes entering you | No character write |

Do not treat Alt-F4 or a killed window as a clean Log Out. If you had already entered, Helbreath still try the logout write. If you had not, the session is discarded.

The roster can show **Last Logout: month/day/year hour:minute** after a finished count.

[Server changes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) are a handoff, not this count.
