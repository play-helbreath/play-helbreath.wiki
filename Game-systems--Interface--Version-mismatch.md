# Version-mismatch screen

This is the **version reject** after a good login. The host answered. Your client build does not match the numbers it sent (**3** and **82**). For how to retry a dead socket, see [connection troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting).

**Connection Lost!** are detailed in [connection-lost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Connection-lost). For password change, see [change-password](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Change-password).

## What you are looking at

The quit wallpaper fills the 640×480 view. The same box used for [waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) sits at **162, 125**. Three lines print:

**Client program version does not match with server!** **Download recent version and try again.** **http://www.helbreath.com/**

A grey **Helbreath** mark sits in the lower left. The pointer is the ordinary cursor.

There is **no** OK button. The whole screen is the click.

## When it appears

Only after login **succeeds**. Account and password were accepted. The roster is about to open, then this box replaces it.

The host sent an upper and lower version. This Helbreath client expects **3**.**82**. Any other pair opens this box.

A [wait](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) that never clears is not this. A drop that prints **Connection Lost!** is not this. Those hosts did not finish a login confirm with a version pair.

## What you can do

| Control | Result |
| --- | --- |
| Click anywhere | Closes the client |
| **Enter** | Closes the client |
| **Escape** | Closes the client |

You cannot reach the [roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select) from here. You cannot Connect again without launching a matching client.

Download a Helbreath HelGame that matches the host, then log in again. Use the server's current client instructions to obtain the matching program.
