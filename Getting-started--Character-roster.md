# Your character roster

<a id="create-character-roster"></a>

## Create a character from the roster

The roster has **four** slots. A new account starts with all four empty. Creating a character is how you fill one. The name, look, and starting points you pick on the next screen belong on the character creation pages, starting with [choose a character name](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#character-name). The visual guide sits on the [character creation screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Create-character). This page is only how you open that screen and how you know it worked.

<a id="create-character-roster-open-the-create-screen"></a>

### Open the create screen

Log in first. On the four-slot [roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select):

- Click **Make a new character.**
- Or click an empty slot, then click it again (or press Enter while that slot is selected).

Create does nothing when all four slots are filled. Delete a character first if you need a free slot.

Cancel or Escape on the create screen returns to the roster. Nothing is saved.

<a id="create-character-roster-submit-and-return"></a>

### Submit and return

Finish the create screen and confirm. The client talks to the login host again. Wait for the connecting box.

**Success**

- Helbreath: **New character created.**

You return to the roster. The new name is in one of the four slots. That is the cue that creation worked. You are not in the world yet.

**Rejection**

| What you see | What to do |
| --- | --- |
| `Please enter a character name.` | The name box is empty or uses banned punctuation |
| `You need to select your character class.` | The create screen still has unspent points or an unfinished class pick. Those rules are on the creation pages |
| **Cannot create new character!** / **Already existing character name.** / `cannot create character: name already exists` | Pick a different name |
| `cannot create character: account does not exist` or password mismatch | The login session is no longer good. Log in again |
| `cannot create character: world server name was not recognized` | You are pointed at a world the host does not serve |

A connecting wait that never becomes a roster or a message is a connection problem, not a bad name.

Play is a different button. It enters the world with a character that already exists. Do not use Play on an empty slot; that opens create instead (or does nothing if you used the Play lane on an empty selection).

<a id="select-character"></a>

## Select a character

The roster is four fixed slots. An occupied slot shows a walking preview, the character name, the level, and the experience value. Empty slots stay blank. The visual guide sits on the [character selection screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select).

Click a slot once to highlight it. The highlight frame is the selection. You can tell which character you mean by the name under the figure, not by slot number.

<a id="select-character-what-else-the-roster-shows"></a>

### What else the roster shows

When no action lane is hovered, the lower text can include:

- **Last Logout** — date and time of the most recently used character on this account
- The **world title** (ABADDON Server, APOCALYPSE Server, or another name from [select a world](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Select-world))

Those lines describe the account, not a second selection.

Hover **Log in with the selected character.** for the Play help: click the button, or press Enter after the slot is selected.

<a id="select-character-make-the-selection"></a>

### Make the selection

1. Highlight the occupied slot you want.
2. Read the name, level, and preview so it is the right character.
3. Click Play, or click the same occupied slot again, or press Enter.

That starts entry into the world. The wait and the first view of the map are on [enter the game](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#enter-game).

Play on an empty slot opens create instead. Delete and Change Password are different lanes; they do not select a character for play.

Click the occupied slot again.

Cancel / **Back to the main menu.** leaves the roster without entering.

<a id="delete-character"></a>

## Delete a character

Delete removes a character from this account forever. It is not Play, and it is not the same as logging out. The items, level, and name on that slot do not come back.

<a id="delete-character-open-delete"></a>

### Open delete

On the [roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select), highlight the occupied slot you mean. Read the name under the figure.

The hover text is the rule:

- Deleted characters cannot be restored through the character roster.
- You cannot delete a character above **level 50**.
- To remove a character above level 50, the Helbreath help says to send e-mail to the game master.

If the selected character is level 50 or higher, the delete lane does nothing. There is no extra error box. Pick a lower-level character, or leave that slot alone.

Delete on an empty slot also does nothing.

<a id="delete-character-confirm"></a>

### Confirm

A dimmed box titled **Delete Character** shows:

- **Character Name** and the name of the highlighted slot
- **Do you want to delete the character above?**
- Yes and No

Check the printed name. If it is the wrong character, click No or press Escape. That returns to the roster and prints that deletion was cancelled.

Yes talks to the login host. Wait for the connecting box.

<a id="delete-character-after-yes"></a>

### After Yes

| What you see | What it means |
| --- | --- |
| **Character deleted.** / `Character deleted safely.` / `character deleted:` plus the name | The slot is empty. The roster is still there |
| `cannot delete character: character does not exist` | The host no longer has that name. Refresh by logging in again |
| `cannot delete character: password mismatch` or account does not exist | The login session is no longer good. Log in again |
| A wait that never returns to the roster | A connection problem, not a successful delete |

You do not enter the world. You do not change the account password. You only lose that character.

Do not click Play while the delete box is open. The box is the only safe place to confirm or cancel.

<a id="enter-game"></a>

## Enter the game

Play on the roster is the last front-door step. It takes the [selected character](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#select-character) from the four slots into the live map. The visual guide sits on the [character selection screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select).

<a id="enter-game-start-entry"></a>

### Start entry

Highlight an occupied slot, then click **Log in with the selected character.** or press Enter. A second click on that same occupied slot also starts Play.

You should already be logged in. If the host says the character is still in the world, use [force-login](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Force-login) before you try Play again.

<a id="enter-game-what-you-wait-through"></a>

### What you wait through

The connecting box returns. For the visual guide, see [waiting screens](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting).

- **Connecting to server. Please wait...**
- **Connected. Waiting for response...**

Helbreath uses the same connecting art and, after about seven seconds, offers Escape back to the main menu.

Stay on the box until it clears. Do not treat the second line as arrival.

<a id="enter-game-you-have-arrived-when"></a>

### You have arrived when

The 640×480 game view is up: the map around your character, the bottom HelGame shell (HP, MP, SP), and the mouse cursor over the world. [The gameplay HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud) names every region. The playfield itself sits on the [world viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport).

A new character is placed on the starting map `default` (level cap 20, with exits toward both city farms). A returning character appears on the map they last left. The map names themselves live in the [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps).

<a id="enter-game-first-checks"></a>

### First checks

- You can see your character and click the ground. Movement and the rest of the keys are the controls pages.
- F12 opens System if you need sound or detail right away.
- If the wait never becomes the map, treat it as a connection or force-login problem, not a missing character.

You are in the world. The first-hour path starts from here.
