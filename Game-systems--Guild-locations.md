# Guild locations

A Helbreath guild does **not** own a house. There is no guild map you buy or decorate. What exists are civic halls, a stored home city, a short arena booking, and Crusade structures.

The hall counter is [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services). What the world remembers is [guild records](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-records).

## The kinds

| Kind | Who sets it | How long | Details page |
| --- | --- | --- | --- |
| City **Guild Hall** | The city. Not your guild | Always there | [Guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services) |
| Founding city | Create copies your city. Join copies the master’s | Until leave or disband | [Create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild) |
| Arena booking | GuildMaster, **Reserve the arena** | This two-hour window | [Fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations) |
| Crusade teleport marker | Commander (**Middleland teleport position set**) | While Crusade uses that marker | [Crusade guild teleport](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-teleport) |
| Crusade construct marker | Commander (**Middleland construction building set**) | While Crusade uses that marker | [Crusade construction locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-construct-loc) |
| Occupy poles | Anyone who plants a city flag | Map state until the mode clears them | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |

Occupy poles are **city** flags. They are not a guild plot.

## Civic hall

Aresden `gldhall_1` and Elvine `gldhall_2`. Both doors of a city open the same interior. **Kennedy** stands there. You do not register that building to the guild. You walk in.

## Founding city

Create must happen in **your** city’s hall. The Helbreath guild file stores that city. A join copies the master’s city label onto you. That is affiliation, not a tile you own.

## Arena

Only a GuildMaster can book. **1500** Gold. One numbered `fightzone` for the current even-hour window. Tickets are how others enter. The booking dies with the window. It is not a guild headquarters.

## Crusade structures

While [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade) is on, a commander (GuildMaster, duty **3**) can set:

- A **teleport** tile (**Click and select the teleport location.**). Guild fighters with a duty can take **Teleport to the selected area**. Not from `middleland`. Not a William hall jump.
- A **construction** tile (**Select the construction area and click.**). Constructors see **Construction location: map near x,y**. Towers must stay near that marker.

Helbreath can also tell other game servers. The click-by-click Crusade menu is [Crusade commander](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-commander).

## Loss

| What ends | What happens |
| --- | --- |
| You leave or are `/ban`’d | Hall and Crusade guild tools stop matching you |
| [Disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) | The guild file (and its city) goes. Markers keyed to the old id are unused |
| Crusade ends | Construction / summon points reset. Markers are event state, not a house |
| Arena window rolls | **Your reservation has been canceled because of time out.** |
