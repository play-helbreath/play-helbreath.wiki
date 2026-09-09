# Cross-game server travel

**Cross-game server travel** is a map change whose target is **not** loaded on this gameplay server. You leave the old tile here, save, drop, and enter the same character on another game server.

[Same-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel) is the reload that never drops you. [Server changes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) is what the character file and the reconnect must keep. This page is the travel sequence.

Any door, [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport), [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall), [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall), or event gate can take this path. You do not pick the host. The notify carries the target map and the login address.

City halls and streets often share a game server with their farm. Middleland, deep dungeon, Apocalypse, and Heldenian maps often live elsewhere. [Regions and game server families](https://github.com/play-helbreath/play-helbreath/wiki/World--Regions) names the Helbreath host for every map. The [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps) names the target.

## The sequence

1. The target map is not here. You vanish. Nearby players see you leave.
2. Helbreath writes the character ([character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving)) **without** a logout count. Walks and another teleport are refused until that write answers.
3. The gameplay socket closes. The connecting box returns: **Connecting to server. Please wait...**
4. The client asks to enter with the “map lives elsewhere” type. [Enter the game](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#enter-game) is the same box from the roster; this time you skip the roster.
5. You appear on the target map. Bag, stats, and appearance are the saved character.

Helbreath also clears poison and slate buffs on this handoff. A trade already in progress was cancelled when the jump started.

## While you wait

Do not click a second Play and do not open another client on the same character. That is a duplicate session.

If the write never answers, Helbreath leaves you in the wait: you are already gone from the old tile and have not arrived yet. Close and use the roster. Recovery lines (**Character in Use**, **Account logging out**) are on [server changes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes).

Party can sit in a short “changing server” wait on Gate.

Gold taken for a charged teleport is not refunded if this handoff then fails.

## When you have arrived

The 640×480 playfield is up on the target map. The [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window is new. Target **−1, −1** means a start tile of that map.

If you land on a farm or town you did not ask for, the target refused you (level or war lock). [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) and the door page own those dumps.
