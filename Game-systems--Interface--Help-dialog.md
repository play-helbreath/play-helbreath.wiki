# Help dialog

This is the **F1** menu and the text pages it opens. For keys, see [shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Shortcuts). Crusade help buttons reuse the same text box. For those doors, see [Crusade duty dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crusade-duty-dialog) and [event dialogs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-dialogs).

## How the menu opens

**F1** toggles it. For the F-key range, see [function-key shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Function-keys). **Ctrl+H** does the same while you are not typing chat.

The menu is **258×339** at **358, 65**. You can drag it. **F11** can fade the art.

On a fresh enter, the event list prints **Press F1 for news and help.** If your level is below **42**, this menu opens by itself.

**F1** again closes the menu **and** any open text page.

## The topic list

Hover is white. Idle is navy. A click opens the text box. The menu stays up.

| Line | Text page |
| --- | --- |
| **News** | `contents1000` |
| **Helbreath World?** | `contents900` |
| **How to move** | `contents901` |
| **Attack, Defence, Enemy, Friend** | `contents902` |
| **Interface** | `contents903` |
| **Magic** | `contents904` |
| **Specific Point, Skill System** | `contents905` |
| **Guilds** | `contents906` |
| **Items** | `contents907` |
| **Communication** | `contents908` |
| **What's the Crusade?** | `contents909` |
| **Commands** | `contents910` |
| **F.A.Q.** | `contents911` |
| **Beginner's Guide** | `contents912` |

Those files live in the client `contents\` folder. A missing file opens an empty page.

**OK** (right) closes only the menu.

## The text page

The reader is the same **258×339** text window. It parks at **20, 65**. You can drag it.

Up to **17** lines show at once. Longer files grow a scrollbar. The wheel scrolls when this box is on top.

A line that starts with `_` paints white. `;` paints navy. Other lines are brown.

**OK** (right) closes only this reader. The menu stays if it was still open.

There are no clickable links inside the text. One topic, then **OK**.

## Other doors into the same reader

Crusade start can open `contents800` (traveler), `contents801` (Aresden), or `contents802` (Elvine) by itself.

The duty picker **Help** plate opens `contents813`.

After you pick, and on the duty toolkit, other `contents803`– `contents812` pages open. Those buttons sit on the Crusade help screens, not this menu.
