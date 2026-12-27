# Guild System

Guilds are stored entirely in the characters database; the default ranks are created by the core.

---

## Creation

- A player buys a guild charter from a petition NPC (`GUILD_CHARTER_COST` = 1000 copper / 10 s)
  and collects `MinPetitionSigns` signatures (config, 0-9, default 9; the client caps at 9)
  (`PetitionsHandler.cpp`):
  [`petition`](characters/petition.md) + [`petition_sign`](characters/petition_sign.md).
- One signature per account (`player_account` guard).
- Turning in the completed charter creates the guild rows.

---

## Data Model

| Table ([characters DB](Characters-Database.md)) | Purpose |
| :--- | :--- |
| [`guild`](characters/guild.md) | Guild header: name, leader, creation date, info/MOTD and tabard design. |
| [`guild_rank`](characters/guild_rank.md) | Rank names/rights per guild, one row per rank. |
| [`guild_member`](characters/guild_member.md) | Roster: member guid, rank, public/officer notes. |
| [`guild_eventlog`](characters/guild_eventlog.md) | Recent join/leave/leadership events (capped). |

Tabard designs have no separate table: they are the `emblem_*`, `border_*` and `background_color` columns
of [`guild`](characters/guild.md).

---

## NPC Side

- Petition vendors are normal creatures with `npc_flags = UNIT_NPC_FLAG_PETITIONER` (`0x200`);
  guild tabard NPCs use `UNIT_NPC_FLAG_TABARDDESIGNER` (`0x400`).
- Greeting text comes from the [gossip system](Gossip-System.md).

---

## Related Pages

- [guild](characters/guild.md)
- [Security & RBAC](Security-RBAC.md) - who may create/delete guilds via commands
