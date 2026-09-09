# Connection troubleshooting

Start with the last screen or message you reached. A login error, an unavailable world, and a game-entry failure require different responses.

| What happens | What to check |
| --- | --- |
| The client does not reach the main menu | Use the installation instructions for your server's client and check that its game assets are present. |
| Connecting never finishes | Check your network and the server's availability notices. Retry once the service is available. |
| The account or password is rejected | Check the spelling and selected server. See [login messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Login#common-messages). |
| A version-mismatch message appears | Use the client supplied for the server you selected. |
| Login succeeds, but a character is already in use | Let a previous logout finish; read [force-login](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Force-login). |
| The roster opens, but entry reports that the game server is unavailable | The account service answered, but the destination world area is unavailable. Wait for service to resume. |
| Play disconnects during a map change | Reconnect, then select the same character. Check service notices if the destination repeatedly fails. |
| The server is full | Wait and retry. Changing the password cannot free a place. |

A **connection lost** screen means the session has ended. Return to the main menu and reconnect rather than continuing to issue movement or inventory commands. Avoid repeatedly forcing a session while a previous logout is still completing.
