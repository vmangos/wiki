# transports Table

Defines transport vehicles (e.g., ships, zeppelins) with their path period and name.

---

## Schema Summary

| Field | Type | Key | Null | Default | Extra |
| :---- | :---- | :--- | :--- | :------ | :---- |
| [`entry`](#f-entry) | mediumint(8) unsigned | PRI | NO | 0 |  |
| [`build`](#f-build) | smallint(5) unsigned | PRI | NO | 0 |  |
| [`name`](#f-name) | text |  | YES |  |  |
| [`period`](#f-period) | mediumint(8) unsigned |  | NO | 0 |  |

---

## Field Breakdown

- <a id="f-entry"></a>**`entry`** - Primary Key. Transport entry ID — references [`gameobject_template`](gameobject_template.md).entry
  of type `MO_TRANSPORT`; other entries are rejected at load.
- <a id="f-build"></a>**`build`** - Primary Key. Client build.
- <a id="f-name"></a>**`name`** - Transport name.
- <a id="f-period"></a>**`period`** - Expected round-trip duration (milliseconds). The core always uses the period it computes from
  the client taxi path; this value is only compared with it, and a difference is logged.
