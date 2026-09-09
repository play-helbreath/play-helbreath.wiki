# Finding and completing quests

<a id="quest-discovery"></a>

## Quest discovery

A mission is found only by **Talk** to **William** in a city hall. There is no journal of available work, no map marker, and no event-list ping that a row is waiting.

How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). Whether a Talk can become an offer is [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility). **Accept** and the F5 card after you take one are the quest guide.

<a id="quest-discovery-the-only-giver"></a>

### The only giver

William stands in `cityhall_1` (Aresden) and `cityhall_2` (Elvine). The query title is **Cityhall Officer**. **Offer** is the civic menu ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)). **Talk** is the mission path.

The event list prints **Talking to Cityhall Officer...** The world then either opens an offer box or a refuse page.

Shop, smith, warehouse, tower, and guild **Talk** are flavor. Guards are [location lines](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue). **Gail** has no Talk button. William is the only ordinary quest giver. Every NPC-to-stage link is [NPC quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-quests). Every start condition is [quest givers](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-givers).

<a id="quest-discovery-how-you-find-the-counter"></a>

### How you find the counter

On the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map), hover until the telescope says **Cityhall**. Street doors are on [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services).

| City | Map | Town label |
| --- | --- | --- |
| Aresden | `cityhall_1` | `aresden` |
| Elvine | `cityhall_2` | `elvine` |

Left-click William (no Ctrl). A skill window already open refuses the query: **Item transaction not finished.**

You Talk from a map whose town label matches your city (first three letters: `are` / `elv`). Your own hall passes. The enemy hall is the wrong-town refuse. William is not on the farm, so farm maps are not a discovery route even when their label would pass.

A traveler on an `aresden` / `elvine` labeled map, including the hall, passes that town test and then gets no matching mission. They do not see the wrong-town page.

<a id="quest-discovery-what-counts-as-a-find"></a>

### What counts as a find

The only positive cue is the Talk box with **Accept** / **Decline**. That box is the offer. There is no list of other matching rows. Helbreath picks **one** matching row at random.

| After Talk | What it means |
| --- | --- |
| Offer box (**Accept** / **Decline**) | A live row was rolled |
| Refuse page (**OK**) | A gate failed. Exact wording is in the client contents pack |
| No talk box | Finished William Talk. Helbreath pays. That is not a new find |

The four refuse cases (already on a mission, wrong town, criminal, no matching row) are [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility).

**Decline** only closes. Talk again for another roll. **Accept** takes that asked row ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)).

<a id="quest-discovery-routes-that-do-not-exist"></a>

### Routes that do not exist

These surfaces never tell you a mission is available.

| Surface | What you actually see |
| --- | --- |
| F5 **Quest** with nothing held | **You are not on a quest.** |
| F5 **Quest** after Accept | The held card. That is tracking, not a bulletin |
| Civic **Cancel the Quest.** | Lights only when you already hold one. Grey means none |
| Event list before Talk | Nothing about available rows |
| Guide-map hunt pip | A monster event, not William’s catalogue |
| Other civic Talk | Flavor or Guard lines |

<a id="quest-discovery-hidden-requirements"></a>

### Hidden requirements

You do not preview the catalogue. Talk either rolls a row or refuses. The hidden part is which rows exist for you right now.

| You might expect work | What Talk does |
| --- | --- |
| Level **1–10** | No matching mission. First hunt band is **11–20** |
| Traveler | No city rows (side **0**) |
| PK-Count above **0** | Criminal refuse |
| Already holding William’s mission | Already-on-mission refuse |
| Holding a non-William mission | No matching mission (this file never assigns one) |
| Observe work | Rows start at level **50** |
| Crusade rear-invasion | Only while Crusade is on, level **31–120** |

Side, contribution floors and ceilings, and assign type are the rest of the row gates. For they, see [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility).

<a id="quest-discovery-event-context"></a>

### Event context

When [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) notices appear, Helbreath Talk no longer rolls everyday hunts or observe rows. Only assign-type **1** remains: the rear-invasion jump (quest type **10**).

Crusade off hides those type-**1** rows.

Duty pick (**Change the part of total war.**) is not a quest find. It is William’s civic menu.

<a id="quest-discovery-repeat-availability"></a>

### Repeat availability

You may hold **one** mission.

| After this | Talk again? |
| --- | --- |
| **Decline** | Yes. A new random matching row |
| Civic **Cancel the Quest.** | Yes, after the card clears |
| Finished Talk that paid | Yes |
| Crusade type-**10** Accept | Yes. That Accept is a one-shot jump and clears |
| Unfinished held mission | No. Already-on-mission until you finish or cancel |

There is no cooldown and no leftover hunt item to return.

<a id="quest-eligibility"></a>

## Quest eligibility

A **mission** is one mission list row William may offer. How Talk opens is [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services). Hunt ticks are [hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services). This page is the shared gates before an offer exists.

<a id="quest-eligibility-before-any-row-is-tested"></a>

### Before any row is tested

These refuses happen first. They are not “no matching row.”

| Gate | Helbreath |
| --- | --- |
| You already hold William’s unfinished mission | Already-on-mission |
| You hold a mission that is not William’s | No matching mission |
| You are not on a safe-town map | Wrong-town |
| PK-Count above **0** | Criminal |

Helbreath safe-town test compares the first three letters of your affiliation to the map’s town label (`aresden` / `elvine`). The hall uses that label, so your own city’s hall passes. An Elvine citizen in Aresden’s hall is the wrong-town refuse. **Side** then picks the rows that remain.

A traveler has no city rows (side **0**). If they pass the town gate they still get no matching mission. They do not get the wrong-town page in the game.

Finished William Talk is pay, not a new offer ([complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete)).

<a id="quest-eligibility-row-gates"></a>

### Row gates

A live offer must match **all** of these. Helbreath then picks **one** matching row at random.

| Gate | What it asks |
| --- | --- |
| Giver | `from` **4** (William). This catalogue has no other giver. For rows, see [quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quests) |
| Side | **1** Aresden or **2** Elvine. Same as your city |
| Level | **min ≤ level ≤ max** (inclusive) |
| Contribution floor | Your contribution is at least the row’s required amount (this file’s hunts use **0**) |
| Contribution ceiling | Your contribution is **not above** the row’s limit |
| Skill | If a skill number is set, that skill’s mastery must meet the floor. This file’s rows are all **−1** (no skill) |
| Assign type | See Crusade below |

There is no item check and no clock on the offer. The unused time field is not a player gate.

A row that fails any gate is omitted. If none remain: no matching mission.

<a id="quest-eligibility-crusade"></a>

### Crusade

Assign type **1** is the rear-invasion jump (quest type **10**). Everyday hunts and observe rows are not type **1**.

| Mode | Helbreath |
| --- | --- |
| Crusade off | Everyday rows only. Type-**1** omitted |
| Crusade on | Type-**1** only |

<a id="quest-eligibility-level-bands-in-this-file"></a>

### Level bands in this file

The first hunt band is **11–20**. Level **1–10** has no row. Observe rows start at **50**. Rear-invasion rows are **31–120** and only while Crusade is on.

Aresden and Elvine are paired copies of the same bands. You never see the other city’s side.

<a id="quest-eligibility-what-a-refuse-looks-like"></a>

### What a refuse looks like

The Talk box wording is in the client contents pack. The four cases are on [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue) and [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services).

Cancel clears the held mission so you may Talk again ([cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel)).

<a id="quest-accept"></a>

## Accept a quest

**Accept** turns William’s asked row into the mission you hold. How that offer appears is [quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery). Whether Talk could roll a row is [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility). The visual guide sits on the [quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog).

<a id="quest-accept-what-you-must-have"></a>

### What you must have

Accept is only live on an offer box (**Accept** / **Decline**). A refuse page is **OK**. Flavor Talk is **OK** or **Next**. None of those take a mission.

The world already stored the asked row and one prize slot when Talk succeeded. Accept does not roll again. It does not check town, PK-Count, level, or Crusade a second time. You do not need Gold or a free bag slot. You do not need to still stand next to William.

**Decline** only closes. The asked row stays until the next Talk overwrites it. You hold nothing.

You may hold **one** mission. The client will not show a second Accept while a William mission is unfinished.

<a id="quest-accept-offer-review"></a>

### Offer review

The box is the review. The prize name is not printed. Contribution is.

| Kind | What the box adds |
| --- | --- |
| Hunt (type **1**) | **Objective: slay N Name**, **Location: Anywhere** or **Map: …**, optional **Position: X,Y within N blocks**, **Contribution:NPoints**, then **I will appreciate it if you succeed.** / **So, would you?** |
| Observe (type **7**) | **Objective: Observe the enemy**, the same location lines, **Contribution: NPoints**, then the same two ask lines |
| Crusade jump (type **10**) | **Operation plan: Enemy rear invasion**, the four plan lines, **Teleport destination: …** or **presuposition unknown**, then **Would you try this quest?** |

William offers these three kinds of mission. Use the displayed map and objective to distinguish them.

<a id="quest-accept-confirmation"></a>

### Confirmation

Click **Accept**. The box closes. There is no second confirm and no waiting line.

Helbreath then writes the mission and sends the Quest card plus a remain count. Civic **Cancel the Quest.** lights. F5 **Quest** stops saying **You are not on a quest.**

| Everyday Accept writes | Starting value |
| --- | --- |
| Held row | The asked index |
| Remain count | The slay count (hunts). Observe has no Rest Monster line |
| Completed | No |
| Prize slot | The one Talk already stored |

Helbreath waits for a later step or login check (tracking and complete pages).

<a id="quest-accept-the-crusade-jump"></a>

### The Crusade jump

Assign-type **1** Accept is not a held mission. Helbreath clears quest status and jumps to the listed target (`huntzone1` for Aresden, `huntzone2` for Elvine in this file). The painted coordinates are **−1**, so you land on a free tile, not a marked square. There is no F5 card and no turn-in.

<a id="quest-accept-timers"></a>

### Timers

No clock starts. The unused time field on the row is not a countdown ([quest time limits](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-time)).

<a id="quest-accept-persistence"></a>

### Persistence

Helbreath writes the held row, quest ID, remain count, prize slot, and completed flag into the character file ([character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving)). Enter and map reload send the card again. Logout with an unfinished mission keeps it.

A type-**10** Accept writes nothing to hold. You are already off the hall.

<a id="quest-accept-failures"></a>

### Failures

| Case | Helbreath |
| --- | --- |
| **Decline** | Box closes. No mission |
| Crusade type-**10** | Jump and clear |
| Already holding William’s mission | Talk refuses. No new Accept box |

A later login can abort a held row if the catalogue ID no longer matches ([quest invalidation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-invalidation)).

<a id="quest-track"></a>

## Track a quest

The F5 **Quest** card is the only live tracker. Accept fills it. You open it yourself. How Accept writes the hold is [accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept). What ticks a hunt remain is [hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services). The visual guide sits on the [quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog).

<a id="quest-track-how-you-open-it"></a>

### How you open it

On **F5** Character Info, the **Quest** lane opens the card and closes the status sheet. For the button, see [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog). The card is not a list. It shows the one mission you hold, or **You are not on a quest.**

Accept does not force the window open. Enter and map reload send the contents again; you still open F5 **Quest** to read them.

A Crusade type-**10** Accept never writes a card. There is nothing to track.

<a id="quest-track-hunt-card"></a>

### Hunt card

| Line | Meaning |
| --- | --- |
| **You are on a monster conquering quest.** | Still open |
| **You accomplished the monster conquering quest.** | Remain hit **0**. Talk to William |
| **Rest Monster: N** | Named kills still needed |
| **Client: Cityhall Officer** | William is the giver |
| **Objective: slay N Name** | The body and the original count |
| **Map: …** | Only that map counts |
| **Location: Anywhere** | Any map (this file’s hunts all name a map) |
| **Contribution: N** | What the turn-in will add |

**Rest Monster** starts at the slay count. Each legal kill refreshes **N** on the card. That refresh is silent. It does not print an event-list line.

Hunt objectives name a required map without a smaller coordinate area.

<a id="quest-track-observe-card"></a>

### Observe card

| Line | Meaning |
| --- | --- |
| **You are on an observation quest** | Still open |
| **You accomplished observation quest.** | You stood in range. Talk to William |
| **Client: Cityhall Officer** | William is the giver |
| **Objective: Observe the enemy** | Go to the listed place |
| **Map: …** and **Position: X, Y Range: N block** | The target box |
| **Contribution: N** | What the turn-in will add |

There is no remain number and no distance meter. The card does not say whether you are on the right map yet. When the box completes is [location objectives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-location).

<a id="quest-track-status-messages-that-are-not-the-card"></a>

### Status messages that are not the card

| Signal | When |
| --- | --- |
| **Congratulations! You completed your quest!** | Remain hits **0**, or the observe box is done. The card also reopens |
| Civic **Cancel the Quest.** lights | You hold a mission (open or accomplished) |
| **Your quest has been cancelled.** | After civic cancel. The card opens on that page |

A voice clip plays on complete. Cancel does not print a separate event-list line beyond the card page.

<a id="quest-track-what-the-tracker-never-shows"></a>

### What the tracker never shows

| Missing | Where it actually lives |
| --- | --- |
| The prize | Hidden until William pays |
| A deadline | No player timer on these rows |
| Other available missions | There is no bulletin ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)) |
| A map marker or compass | Walk using **Map: …** and the optional position |
| Whether this map matches | Hunt ticks only on the named map. The card does not flip a “here” flag |
| Party or summon credit | It does not. For hunt ticks, see [hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services) |
| Type-**10** progress | There is none. The Accept was the jump |


<a id="quest-track-persistence"></a>

### Persistence

Helbreath stores the held row, remain, and accomplished flag with the character ([character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving)). Log out and the next enter still has the card.

<a id="quest-location"></a>

## Location objectives

A location objective is quest type **7**: **Objective: Observe the enemy**. William rolls it at level **50+** with a contribution floor. How Talk offers it is [quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery). This page is only whether standing somewhere finishes it.

Helbreath checks the tile you are leaving.

<a id="quest-location-what-must-be-true"></a>

### What must be true

| Check | Rule |
| --- | --- |
| You hold a type-**7** mission | Hunts and type-**10** never use this box |
| The map matches | First **10** letters. This file names `elvine` or `aresden` (the other city) |
| Your tile is inside the box | **X** and **Y** each within **Range** blocks, inclusive |
| You take a Helbreath step while already inside | Or you enter / log in already inside. |

Peace, bag space, and Gold are not required. A party member in the box does not finish your mission.

<a id="quest-location-the-box"></a>

### The box

The F5 card prints **Map: …** and **Position: X, Y Range: N block** ([track a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track)). There is no compass and no “you are here” flag.

This file’s observe rows all use range **3**. Example Aresden targets on `elvine`: **166,136**, **200,193**, **202,108**. Elvine targets on `aresden`: **244,136**, **218,180**, **179,97**. Helbreath rolls one matching row.

**Location: Anywhere** exists in the client. These rows do not use it.

<a id="quest-location-when-helbreath-checks"></a>

### When Helbreath checks

On a legal walk or run, the world tests the quest **before** it writes the new tile. The step that first enters the box does not complete. The next step does, even if that step leaves the box.

Enter and login test the tile you already occupy. A recall or target jump that lands you inside completes on that enter, or on the next step if only the move check runs.

<a id="quest-location-party-and-summons"></a>

### Party and summons

Only your body. A follower or party member standing on the target does nothing for you.

<a id="quest-location-finish"></a>

### Finish

The event list prints **Congratulations! You completed your quest!** The card switches to **You accomplished observation quest.** Talk to William ([complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete)).

These rows use proportional experience (`−2`). The prize math is [quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-rewards).

A type-**10** Accept is a jump, not a stand-in-box objective ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)).

<a id="quest-time"></a>

## Quest time limits

William’s missions in the game catalogue have **no** player timer. Accept does not start a clock. The F5 card does not show one. Nothing expires the hold.

<a id="quest-time-what-the-file-stores"></a>

### What the file stores

Each mission list row has a time field. Everyday hunts and observe rows store **−1**. Crusade type-**10** rows store **−1** as well.

Helbreath reads that number into the row and never tests it on Talk, Accept, move, login, or pay. It is not a hidden countdown.

<a id="quest-time-what-you-do-not-see"></a>

### What you do not see

| Surface | Timer |
| --- | --- |
| Offer box | None |
| F5 **Quest** card | None |
| Event list | No warning, no “time remaining,” no expiry line |
| Character file | No quest-clock field |

Logout keeps the hold for as long as the row ID still matches ([quest invalidation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-invalidation)). Days later, Talk still pays an accomplished hunt.

<a id="quest-time-outcomes-that-are-not-a-quest-timer"></a>

### Outcomes that are not a quest timer

| Clock | Details |
| --- | --- |
| Civic logout count | [Logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout) |
| Force-recall on a map | [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| Crusade start / end | [Events](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade). A held everyday hunt is kept |
| Type-**10** Accept | Instant jump. Not a deadline ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)) |

If a later catalogue puts a positive time on a row, the server still would not enforce it. Treat that as **Unknown** until a build is shown to use the field.

<a id="quest-complete"></a>

## Complete a quest

A hunt or observe mission finishes in two steps. The objective becomes **accomplished**. Then **Talk** to William pays and clears. How the card flips is [track a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track). Prize families are [quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-rewards). For the state table, see [quest rewards (reference)](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Quest-rewards). The visual guide sits on the [quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog).

<a id="quest-complete-when-it-becomes-accomplished"></a>

### When it becomes accomplished

| Kind | Trigger |
| --- | --- |
| Hunt (type **1**) | **Rest Monster** hits **0** on a legal killing blow ([monster-hunt objectives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-monster-hunt)) |
| Observe (type **7**) | You stand inside the target box ([location objectives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-location)) |
| Crusade jump (type **10**) | **Accept** was the whole quest. There is no turn-in ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)) |

The event list prints **Congratulations! You completed your quest!** The F5 card switches to the accomplished line and reopens.

You still hold the mission. Talk again is pay, not a new offer. Civic **Cancel the Quest.** would drop it with no prize ([cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel)).

<a id="quest-complete-who-you-talk-to"></a>

### Who you Talk to

Left-click William. **Talk**, not **Offer**. The query title is still **Cityhall Officer**.

Turn-in does **not** reuse the offer town gate. Either city’s William will pay a finished William mission. A traveler who somehow holds one is paid the same way. PK-Count is not checked on this Talk.

You must still be able to open Talk ([NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue)).

<a id="quest-complete-what-talk-pays"></a>

### What Talk pays

There is no second confirm. The world pays the slot that Talk stored at offer time, then adds the row’s contribution, then clears the hold.

| Prize slot | What you see |
| --- | --- |
| Experience (`−1`, or proportional `−2`) | **Prize: Experience N points** |
| An item | **Prize: N Name** |
| Contribution only | No prize name |

The English client also computes **Contribution ascent to N points.** (or descent). It then inserts a blank line instead of that sentence. F5 still shows the new contribution total.

A successful pay clears the F5 card. You may Talk again for a new random matching row ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)).

<a id="quest-complete-leftover-states"></a>

### Leftover states

| After accomplished | What remains |
| --- | --- |
| You have not Talked yet | The mission stays. **Cancel the Quest.** is still lit |
| You keep hunting | Helbreath can still subtract remain. Pay first if you care |
| Full bag on an item prize | **You cannot carry anymore items.** The mission stays. Contribution does not move |
| Type-**10** Accept | Nothing to turn in. You are already on the target |

Logout keeps an unfinished or accomplished hold ([character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving)).

<a id="quest-cancel"></a>

## Cancel a quest

**Cancel the Quest.** drops the mission you hold. It is William’s civic **Offer** line, not Talk. How the menu opens is [city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall). Pay instead is [complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete). The visual guide sits on the [quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog).

<a id="quest-cancel-when-the-line-lights"></a>

### When the line lights

The line is live when the F5 card holds a quest type. Grey means **You are not on a quest.**

You can cancel an open hunt, an open observe, or an **accomplished** mission that you have not turned in. A Crusade type-**10** Accept already cleared the hold, so there is nothing to cancel.

The F5 **Quest** card cannot abandon. It only closes.

<a id="quest-cancel-confirmation"></a>

### Confirmation

Click **Cancel the Quest.** Confirm **Do you want to cancel** / **current quest?**

| Button | Result |
| --- | --- |
| Yes | The world clears the hold |
| No | Back to the civic menu. Nothing changes |

There is no Gold cost and no experience cut.

<a id="quest-cancel-what-you-lose"></a>

### What you lose

Remain, the accomplished flag, and the stored prize slot are wiped. There is no leftover hunt item to return ([quest items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-items)).

The card opens on **Your quest has been cancelled.** That page is the notice. There is no extra event-list line.

Helbreath writes the empty hold on the next character save.

<a id="quest-cancel-what-you-keep"></a>

### What you keep

Bag items you already had. Contribution you already had. Kills you already made do not become a new remain.

Talk again for a new random matching row ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)). There is no cooldown.

<a id="quest-cancel-where-it-works"></a>

### Where it works

You must open **Offer** on William. Either city's hall can offer cancellation, regardless of your PK count. You cannot cancel from the farm or from Middleland unless a William menu is open.

<a id="quest-invalidation"></a>

## Quest invalidation

A held mission is almost never taken away for you. Voluntary drop is [cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel). Pay-and-clear is [complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete). This page is the involuntary cases, and the things that look like they should wipe a hold but do not.

<a id="quest-invalidation-what-actually-aborts-the-hold"></a>

### What actually aborts the hold

The world checks the held row when you enter, when you change map, and when you Accept. Two faults send the same abort as civic cancel.

| Fault | What you see |
| --- | --- |
| The row’s quest ID no longer matches the file you were assigned | **Your quest has been cancelled.** |
| The held index is **35–40** (removed rows in this lineage) | Same card |

There is no extra event-list line. Remain and the prize slot are wiped. Talk again for a new offer ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)).

A quest can be canceled if its available mission definition changes. This is separate from its ordinary time limit.

<a id="quest-invalidation-what-does-not-drop-the-hold"></a>

### What does not drop the hold

| Event | Held mission |
| --- | --- |
| Death, Restart, or resurrection | Kept |
| Logout and the next enter | Kept (Helbreath file). |
| Walking, recall, or a target jump | Kept. Only kills on the required map count |
| Leveling out of the offer band | Kept. Accept does not re-test level |
| PK-Count rising after Accept | Kept |
| Crusade starting while you hold an everyday hunt | Kept. New Talks then only roll type-**10** |
| Crusade ending | Kept if you still hold an everyday row |
| The unused time field on the row | Not a deadline ([quest accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)) |
| A full bag on turn-in | Kept and still accomplished |

A type-**10** Accept already cleared before the jump. That is not an abort.

<a id="quest-invalidation-recovery"></a>

### Recovery

After the cancelled card, you hold nothing. Civic **Cancel the Quest.** is grey. F5 **Quest** says **You are not on a quest.**

Talk to William when you again pass [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility). There is no penalty and no leftover item.
