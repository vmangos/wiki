# Tools & Deployment

Helper tooling shipped in the repository beyond the two server binaries.

---

## Build & CI

### Docker build (`contrib/docker-build/`)

Builds Linux binaries inside a container without touching your host toolchain:

```bash
docker build -t vmangos-build .          # from contrib/docker-build/
docker run --rm -v /opt/vmangos/out:/root/vmangos/out vmangos-build
```

The container pulls the latest development sources, compiles and drops binaries into the
mounted folder.

### git_id (`contrib/git_id/`)

Standalone helper that writes `revision_nr.h` / `revision_sql.h`. The normal build does not use it: the
revision in the logs and in [`uptime`](realmd/uptime.md).revision comes from the `revision.h` that CMake
generates.

---

## Data Tools

| Tool | Purpose |
| :--- | :--- |
| `contrib/extractor` | Client MPQs → `maps/` + DBC files |
| `contrib/vmap_extractor` / `contrib/vmap_assembler` | Collision/LOS geometry → `vmaps/` |
| `contrib/mmap` (+ `mmap_extract.py`, `config.json`) | Navigation meshes → `mmaps/` |
| `contrib/model_reader` | Debug-dumps M2/WMO model geometry to Wavefront `.obj` for inspection |

See [Maps & Pathfinding](Maps-and-Pathfinding.md) for usage and tuning.

### RealmMerge (`contrib/RealmMerge/`)

Standalone utility that prepares **two character databases for merging**:

- It renumbers the ids in the **second** database (characters, items, pets, guilds, groups, instances, mail,
  auctions, tickets…) so they no longer collide with the first. It copies no rows and does not touch
  accounts; moving the data over is a separate step.
- On name collisions it renames the character in the second database to its guid and tries to set a rename
  flag in `at_login_flags`. That column no longer exists in the current schema, so this step needs fixing
  before use.
- It changes the second database in place; always take backups first.

---

## Watchdog Scripts (`src/mangosd/`)

- `run-mangosd` - restarts the world server in an endless loop whenever it exits, appending to
  `crash.log` and `serverlog`. It does not use `screen`; start it inside `screen`/`tmux` if you want to detach.
- `monitor-mangosd` - cron-friendly watchdog: kills the process when it exceeds 95 % CPU
  (stuck-loop guard) and appends the event to a `serverlog` file. As shipped it looks for a process named
  `mangos-worldd`; change that to `mangosd` or it never finds the server.

## Runtime Interfaces

For remote administration options (console, RA on port 3443, SOAP on port 7878) see
[Server Architecture](Server-Architecture.md#remote-interfaces).

---

## Related Pages

- [Database Setup & Migrations](Database-Setup.md)
