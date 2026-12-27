# Trainer & Vendor Setup Guide

Everything needed to build functional trainers and vendors. Sources:
`ObjectMgr::LoadNPC*` in `src/game/ObjectMgr.cpp`, tables
[`npc_trainer`](world/npc_trainer.md)/[`npc_vendor`](world/npc_vendor.md) and their templates.

---

## Trainers

### Requirements on the NPC

1. [`creature_template`](world/creature_template.md).npc_flags must include `TRAINER` (0x10).
2. `trainer_type` selects the trainer window (`enum TrainerType`,
   `src/game/Objects/CreatureDefines.h`):
   | Value | Type |
   | :---: | :--- |
   | 0 | Class trainer |
   | 1 | Mounts trainer |
   | 2 | Tradeskills (professions) |
   | 3 | Pets |
3. `trainer_class` (for class trainers) restricts which players may use the NPC.
4. `trainer_spell` - spell that identifies the profession taught (tradeskill trainers).
5. Optional greeting text via [`npc_trainer_greeting`](world/npc_trainer_greeting.md).

### Teaching Spells

```sql
INSERT INTO npc_trainer (entry, spell, spellcost, reqskill, reqskillvalue, reqlevel)
VALUES (90001, 1173 /*teaches Fireball rank 2 (143)*/, 100, 0, 0, 6);
```

- `spell`: the id of a **teaching** spell (one with the *Learn Spell* effect), not of the ability itself.
  `1173` teaches Fireball rank 2 (`143`); using `143` directly is rejected at load as a "non-learning spell".
- Every rank needs its own row; ranks are not added automatically.
- `reqskill`/`reqskillvalue`: profession requirement (e.g. requires 150 Enchanting).
- `reqlevel`: character level gate.

### Templates

Instead of repeating lists per NPC, bind many NPCs to one list:

```sql
UPDATE creature_template SET trainer_id = 42 WHERE entry IN (90001, 90002);
INSERT INTO npc_trainer_template (entry, spell, spellcost, reqlevel) VALUES
(42, 1173, 100, 6), (42, 1198 /*teaches Fireball rank 3 (145)*/, 600, 12);
```

A trainer offers its own [`npc_trainer`](world/npc_trainer.md) rows **and** those of its `trainer_id` template combined.

---

## Vendors

### Basic Setup

```sql
UPDATE creature_template SET npc_flags = npc_flags | 4 WHERE entry = 90003;

INSERT INTO npc_vendor (entry, item, maxcount, incrtime)
VALUES (90003, 2589 /*Linen Cloth*/, 0, 0);
```

- `maxcount = 0` → unlimited stock.
- `maxcount > 0` + `incrtime` → restocking limited supply (items sold per interval).
- `condition_id` gates visibility per player ([conditions](world/conditions.md)).

### Pricing

The price comes from the item's `buy_price`; there is no `extended_cost` column.

### Templates

Same idea as trainers: set [`creature_template`](world/creature_template.md).vendor_id, fill
[`npc_vendor_template`](world/npc_vendor_template.md) with the shared stock.

---

## Common Mistakes

| Symptom | Cause |
| :--- | :--- |
| "I don't trade with you" | missing npc_flag, or faction hostility |
| Items invisible for some players | a `condition_id` filtering them out |
| Trainer window empty | wrong `trainer_type`/`trainer_class`, or spell not in `Items.dbc`/trainer list |
| Rank N+1 offered before rank N | broken [`spell_chain`](world/spell_chain.md) links |

---

## Related Pages

- [npc_trainer](world/npc_trainer.md) · [npc_vendor](world/npc_vendor.md)
- [Trainer greeting texts](world/npc_trainer_greeting.md)
