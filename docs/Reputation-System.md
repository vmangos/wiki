# Reputation System

How reputation works: faction definitions, gain rates and spillover. Sources:
`src/game/ReputationMgr.cpp`, tables [`faction`](world/faction.md),
[`faction_template`](world/faction_template.md).

---

## The Two Tables

- **[`faction`](world/faction.md)** - one row per *reputation group* players can hold standing with
  (e.g. Stormwind). Defines base standings and flags per race/class.
- **[`faction_template`](world/faction_template.md)** - the combat-side faction of every creature/GO
  ([`creature_template`](world/creature_template.md).faction). Its friendly/hostile masks decide hostility; its
  `faction_id` names the [`faction`](world/faction.md) row it belongs to.

Hostility is evaluated through `FactionTemplateReaction`: hated→hostile … friendly→friendly;
players react to creatures via these templates, not via the rep table directly.

---

## Gaining Reputation

| Mechanic | Where configured |
| :--- | :--- |
| Kill credit | [`creature_onkill_reputation`](world/creature_onkill_reputation.md) per creature entry |
| Quest rewards | `quest_template.RepObjectiveFaction/Value`, plus `RewRepFaction*` |
| Items | item spells granting rep |
| Rate multipliers | [`reputation_reward_rate`](world/reputation_reward_rate.md) per faction & zone type |

`Rate.Reputation.Gain` in `mangosd.conf` scales everything globally.

---

## Ranks

Ranks run Hated → Exalted (`REP_HATED=0 … REP_EXALTED=7`, `SharedDefines.h`).
The standing cut-offs between ranks are hardcoded in the core
(`ReputationMgr::PointsInRank`) and are the same for every faction; conditions can test them with
`CONDITION_REPUTATION_RANK_MIN/MAX` ([conditions](world/conditions.md)), e.g.
[vendor items](Trainer-Vendor-Guide.md) visible only at Exalted.

---

## Spillover

[`reputation_spillover`](world/reputation_spillover_template.md) defines which other factions also receive
a fraction of a gain (e.g. Stormwind reputation partially raises the other Alliance cities):

- `faction` - the faction whose gain spills over,
- `faction1`-`faction4` - up to four factions that receive a share,
- `rate_1`-`rate_4` - the share as a multiplier of the original gain,
- `rank_1`-`rank_4` - highest rank with that faction at which the player still receives spillover.

---

## Character Side

Standing per player persists in [`character_reputation`](characters/character_reputation.md)
(faction → standing + flags such as "at war").

---

## Related Pages

- [faction](world/faction.md) · [faction_template](world/faction_template.md)
- [Quest System](Quest-System.md) - quest rep rewards
