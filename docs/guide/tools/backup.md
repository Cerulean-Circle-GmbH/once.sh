# backup — configured rsync backups

`backup` manages per-directory `.backup.env` configs (`from`, `to`, strategy) and runs rsync
backups, diffs and restores. Inspecting configs is read-only; saving configs and running backups
change files.

## Guided steps

#### Step 1 — see whether a backup is running

**What this does:** report current backup status and the last log line. Read-only.

```bash
backup status
```

**What you should see:** `No backup currently running` (or the active run details) and a last-log
line.

#### Step 2 — find the active backup config

**What this does:** walk up from the current directory and print the first `.backup.env` found.
Read-only.

```bash
backup config.discover
```

**What you should see:** the path to `.backup.env`, or nothing when no config exists above you.

#### Step 3 — inspect the registered backup configs

**What this does:** print the active config source/target and list all registered backup configs.
Read-only.

```bash
backup list
backup config.list.all
```

**What you should see:** the active config path and its `from`/`to` lines, then the registered
configs.

#### Step 4 — compare source and target without copying

**What this does:** compare the source and target directories (`diff` is flat; `full.diff` is
recursive). Read-only.

```bash
backup diff
backup full.diff
```

**What you should see:** the differences between source and target (or no output when they match).
`full.diff` can take a while on large trees.

## Changing backups (only for directories you own)

| Method | Parameters | What it does |
|---|---|---|
| `backup.config.save` | `<?scope:local\|global>` | write `.backup.env` (**⚠ writes config**) |
| `backup.config.create` | `<?target>` | create a config for the current directory (**⚠ writes config**) |
| `backup.to` / `backup.from` | `<directory>` | set target / source (**⚠ rewrites config**) |
| `backup.strategy` | `<value>` | set the sync strategy (**⚠ rewrites config**) |
| `backup.run` / `backup.here` / `backup.run.mv` | | run the rsync backup (**⚠ copies/deletes files**) |
| `backup.sync.and.remove` | | sync then remove source (**⚠ destructive**) |
| `backup.config.unregister` / `.disable` | `<path>` | stop tracking a config |
| `backup.config.repair` / `normalize.*` | | repair/normalise recorded paths |

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `backup.status` | | is a backup running? |
| `backup.list` / `backup.config.list` | | list configs |
| `backup.config.discover` / `backup.config.which` | | find the nearest/active `.backup.env` |
| `backup.config.list.all` | | every registered config |
| `backup.config.register` / `.unregister` | `<path>` | add/remove a config from the registry |
| `backup.config.enable` / `.disable` | `<path>` | rename to/from `disabled.backup.env` |
| `backup.diff` / `backup.full.diff` | `<?directory>` | compare source and target |
| `backup.verify.sync` | | verify sync state |
| `backup.file.list.*` | | list files missing/extra/different |
| `backup.stop` | | stop a running backup |
| `backup.result.list.lastDiff` / `.lastRaw` | | read last result |

Full reference: [backup.md](../../backup.md).

## Common mistakes

- Running `backup run.mv` or `backup sync.and.remove` by mistake: they remove source files after
  copying. Use `backup diff` first.
- Editing `.backup.env` by hand: use `backup from` / `backup to` / `backup strategy` so the config
  stays valid.
- Running `backup config.save` without arguments in the wrong directory: it writes `.backup.env` in
  the current directory.
