# Waiting screens

This is the **dimmed box** that sits over a front-door screen while the login host answers. For how to read a stall, see [connection troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting). For play into the map, see [enter the game](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#enter-game).

The [startup bar](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Loading) is not this. **Connection Lost!** are detailed in [connection-lost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Connection-lost).

## What you are looking at

A box sits at **162, 125**. The pointer becomes an hourglass. A grey **Helbreath** mark sits in the lower left. The main-menu author credits do **not** appear here.

On **Connecting** and **Connected**, the screen you just left stays painted underneath (login, create-account, create-character, roster, or change-password). A full shadow covers it.

On **Waiting for response... Nsec** (Play into the world) the game clears the field first. The same box sits on black. There is no roster under it.

There are **no** buttons. The box is not a verdict.

## The three waits

| Headline | When you see it | Success is |
| --- | --- | --- |
| **Connecting to Server... NSec** plus **Connecting to server. Please wait...** | The socket is opening | The next wait, or a reject box |
| **Connected. Waiting for response...** | The socket opened. The host has not finished | Roster, reject, or the next wait |
| **Waiting for response... Nsec** | Play has handed you toward the world | The 640×480 game view |

The second line is **not** arrival. A reject that names the account or password means the host answered. A wait that never clears is a [connection problem](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting).

After about **seven** seconds the game adds:

**Press ESC key during long time of no** **connection and return to the main menu.**

## Escape

| Wait | This Helbreath Escape |
| --- | --- |
| Connecting | After **1** s, returns to the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu) and drops the socket |
| Connected / waiting for response | After **7** s, same return |
| Waiting for response (Play) | After **7** s, same return |

The Escape hint can appear before Escape will work on the first wait. Wait for the one-second hold.
