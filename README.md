# World Events

Polestar community guides for the world events in WoW: Forever. In the guide menu they are
under Community guides, World Events, with a folder per event. New events arrive as updates.

| Event | Guide | When |
| --- | --- | --- |
| Stranglethorn Fishing Extravaganza | one for both factions | every Sunday |
| Darkmoon Faire | Alliance; the Horde guide follows | one week each month |
| Feast of Winter Veil | one for each faction | December 15 to January 2 |

## Feast of Winter Veil

Each guide covers, for the levels you have reached:

- a level check first, listing which parts open at levels 1, 10, 20, 30 and 40, with a tip on what to do first if the event is about to end
- the shopping list: the Auction House, then the vendors
- the presents under the tree in Ironforge or Orgrimmar (from December 25)
- the city quests, from level 10
- the Abominable Greench in Alterac Mountains, from level 30
- Metzen the Reindeer in Searing Gorge or Tanaris, from level 40
- optional extras: the Hero of the Day and Winter Revelers

Quest, item and place data was checked on December 29, 2026 against the WoW Forever pages of
[Wowhead](https://www.wowhead.com/forever) and [Icy Veins](https://www.icy-veins.com/wow-forever/).

## Changing the guides

Every event has its own file in `guides/`; Winter Veil's are `guides/alliance.guide` and
`guides/horde.guide`. The pack began as the Winter Veil guide, so its id
stays `winter-veil` and every guide id starts with `winter-veil/`. Do not change it: players' installed
addon and progress depend on it.

Every pull request checks them with
Polestar's own tools (`.github/workflows/check.yml`). To publish, raise `version` in `pack.json` and
push a matching tag, such as `v1.0.0`.
