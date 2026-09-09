# Event items

This is every bag icon whose use depends on a scheduled mode, a dated booking, or a war menu (**19** names). It is not a catalogue type of its own.

For how you book an arena, plant a flag, or hire a soldier, see [event items (guide)](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items). For named wars, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README). For **SummonScroll** dice, see [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls). Names sit on the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items).

Keepers do **not** stock these rows. Crusade does **not** put a unique prize in F6.

## How to read a row

| Column | Meaning |
| --- | --- |
| Event | Which clock or menu issues it |
| Does | What a successful use tries |
| Extra | Catalogue **e2** when it matters |
| Price | Catalogue Gold. Negative is **not for sale** |

## Arena tickets

Dated papers. A booking starts with **50**. Pickup, jump, and leave: [Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-tickets).

| Name | Arena | Extra | Price |
| --- | ---: | ---: | ---: |
| `ArenaTicket` | **1** | **11** | **100** NFS |
| `ArenaTicket(2)` | **2** | **12** | **100** NFS |
| `ArenaTicket(3)` | **3** | **13** | **100** NFS |
| `ArenaTicket(4)` | **4** | **14** | **100** NFS |
| `ArenaTicket(5)` | **5** | **15** | **10** NFS |
| `ArenaTicket(6)` | **6** | **16** | **10** NFS |
| `ArenaTicket(7)` | **7** | **17** | **10** NFS |
| `ArenaTicket(8)` | **8** | **18** | **10** NFS |
| `ArenaTicket(9)` | **9** | **19** | **10** NFS |

MAGIC kind **4** (ticket). An expired paper is still spent and does not move you. **fightzone9** is an additional arena outside the booking menu; the hall books **1–8**.

## Occupy flags

Target-use city poles. Gail sells the ordinary pair for **10** EK. Plant rules: [event items (guide)](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items).

| Name | City | Master leftover | Price |
| --- | --- | --- | ---: |
| `AresdenFlag` | Aresden | No | **100** NFS |
| `AresdenFlag(Master)` | Aresden | Yes | **100** NFS |
| `ElvineFlag` | Elvine | No | **100** NFS |
| `ElvineFlag(Master)` | Elvine | Yes | **100** NFS |

The Master rows exist. This client menu does **not** sell them. A legal plant spends the icon. The pole is map state, not a second bag item. Heldenian end removes planted poles. Leftover bag flags stay.

## Heldenian soldier scrolls

Bound hires. MAGIC kind **5**. For rows and **e2** **9–14**, see [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls). Gail’s spend table stays on the [guide](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items).

`SummonScroll(ATK)`, `SummonScroll(BAR)`, `SummonScroll(DSK)`, `SummonScroll(ELF)`, `SummonScroll(HBT)`, `SummonScroll(SOR)`.

Each lists **300** NFS. The scroll is stamped to you and that Heldenian. Unused copies stay after the mode ends.

## What looks like an event item and is not

| Name | Details |
| --- | --- |
| **BleedingIslandTicket** | [Special activities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-activities) |
| **LuckyPrizeTicket** | [Lottery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Lottery) (dead) |
| **Songpyon** / **BeefRibSet** / **Wine** | [Map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources) |
| **SantaCostume** | [Clothing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Clothing) |
| **GuildAdmissionTicket** / **GuildSecessionTicket** | Guild paper, later |
| **RecallScroll** and the other study/MAGIC pages | [Scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls) |
| William **Gold** prize | [Quest items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-items) |
