# forbidden_items Table

Items that cannot be obtained in certain patches. The core uses it to filter loot and vendors; it does not stop players from using items they already have.

---

## Schema Summary

| Field | Type | Key | Null | Default | Extra |
| :---- | :---- | :--- | :--- | :------ | :---- |
| [`entry`](#f-entry) | mediumint(8) unsigned | PRI | NO | 0 |  |
| [`patch`](#f-patch) | tinyint(3) unsigned |  | NO | 0 |  |
| [`after_or_before`](#f-after_or_before) | tinyint(3) unsigned | PRI | NO | 0 |  |

---

## Field Breakdown

- <a id="f-entry"></a>**`entry`** - Primary Key. Item ID. (see [`item_template`](item_template.md).entry)
- <a id="f-patch"></a>**`patch`** - Patch version.
- <a id="f-after_or_before"></a>**`after_or_before`** - `0` = item removed at `patch`; forbidden from that patch onward. `1` = item forbidden up to **and including** `patch`; available from the next patch.
