# Troubleshooting

Start with [Is it broken?](health-check.md) — six read-only checks separate a broken install from a
missing prerequisite.

Start read-only. `oo user.check` and the command's own banner answer most problems before anything
is changed.

## Symptom map

| Symptom | First command | Then |
|---|---|---|
| `oo: command not found` | `ls -l ~/oosh ~/config` | open a new shell; `oo user.fix`; reinstall if the folders are gone |
| `oo mode` shows the wrong folder | `oo user.check` | `oo mode` again; `oo checkout <branch>` if the folder is missing |
| config value not seen in a new shell | `config list user` | `config validate user`; `config init.env` |
| `Bad owner or permissions on ~/.ssh/config` | `ossh config.list` | `ossh rights.fix` |
| `~/.ssh` layout looks wrong | `ossh key.get.name` | `ossh folder.fix` (conservative), then re-check |
| `dubious ownership` from git | `ogit layout.status` | `ogit safeDirectory.ensure` (only folders you own) |
| branch folders have different shapes | `ogit layout.status` | read [oo.md](../../oo.md) § clone layout |
| a test fails | `test.suite run <test> 1` | re-run at level 5; fix the first failure |
| many tests fail with `rc 127` or empty values | `env | grep '^OOSH_DIR='` | `export OOSH_DIR="$HOME/oosh"`, re-run |
| promotion refuses | `promote status` | fix the state number it names, re-run |
| container missing or stuck | `odocker container.list.all` | `container.stop` / `remove`; reset only scratch |
| agent stuck | `hiveMind list` | `hiveMind unblock <name>`; `agent.handoff <name>` |
| tmux session gone | `otmux sessions` | `otmux new <name>`; check whether the host rebooted |

## Guided checks

#### Step 1 — check the install

**What this does:** report symlinks, required variables and the shared group. Read-only.

```bash
oo user.check
```

**What you should see:** `OK: ...` or a `FAIL:` line naming the broken item.

#### Step 2 — check the folder layout

**What this does:** show each branch folder's shape, dirtiness and trust. Read-only.

```bash
ogit layout.status
```

**What you should see:** one line per folder; all folders share a shape (`clone` or `worktree`).

#### Step 3 — validate a config file

**What this does:** prove an env file is pure data. Read-only.

```bash
config validate user
```

**What you should see:** no output on success; a report naming the first logic line otherwise.

#### Step 4 — repair permissions, then re-check

**What this does:** tighten `~/.ssh` permissions and re-run the install check.

**What changes:** **⚠ destructive** — changes the mode of files under `~/.ssh`.

```bash
ossh rights.fix
oo user.check
```

**What you should see:** the permission changes, then the `OK:` line.

## When to ask for help

Collect these before reporting a problem:

```bash
oo mode
oo user.check
ogit layout.status
command -v oo otmux ogit ossh odocker platform promote test.suite
```

**What this does:** capture the environment in one block. Read-only.
**What you should see:** the mode, the health line, the folder layout, and a path (or nothing) for
each tool.

Include the exact command, its output, and the exit code. Full repair reference:
[repair-toolkit.md](../../repair-toolkit.md).
