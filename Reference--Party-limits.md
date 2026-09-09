# Party limits

A party can contain up to **eight members**, subject to citizenship and membership restrictions.

A party is same-side only. Travelers can group with travelers.

## Boundaries

| Boundary | Value |
| --- | --- |
| Members | **8** |
| Minimum to stay | **2**. One remaining member dismisses the party |
| One-member create | Legal after `/createparty` until someone else joins |
| Parties per character | **One**. Already in a party cannot join or create |
| Invite | **None**. The outsider asks **Join a party.** |
| Kick / transfer | **None** |
| Leader title | **None** |
| Pending join | One ask at a time. Busy targets refuse |
| Same-side | Required. Other city fails |
| Peace | Both must be peace for the F5 ask |

The Helbreath Gate list is sized **9** so index **0** stays empty. The player lid is still **8**.

## Full and duplicate

| Ask | Result |
| --- | --- |
| Ninth name | **Failed in joining the party...** |
| You already have a party | Same fail box |
| Target already handling a join | Same fail box |
| Target is attack mode or other city | Same fail box |
| You click empty ground, yourself, or an NPC | **A character for party member has not been selected. You can not join party.** |
| `/createparty` while you already have a party | Silence |

A name cannot sit in two parties. Gate refuses a create if you are already listed.

## How the count falls

| Path | What happens |
| --- | --- |
| **Withdraw from the party.** | You leave. Others stay if **2+** remain |
| Logout / failed server change | Gate removes you |
| Citizenship | The whole party breaks |
| Remaining members would total **1** | **Your party has been dismissed.** / **If the number of members is 1 the party dismisses automatically.** |

Nobody is promoted. Dead, other-map, and Pretend-Corpse members still occupy a seat.

## Creation failures

Party creation can fail if the server cannot allocate another party. The ordinary player-facing party size remains **8**.

## Related reading

[create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) · [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party) · [party leadership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#party-leadership)
