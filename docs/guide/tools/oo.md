# oo — the management interface

`oo` is the entry point for the oosh environment: it updates the code, switches branch folders,
repairs the user links, and creates new scripts. Use it when you are changing the environment, not
when you are doing daily work inside it.

## Guided steps

#### Step 1 — see the environment

**What this does:** print the banner, the install location, the lifecycle, and every public `oo`
method. Read-only.

```bash
oo
```

**What you should see:** `You started`, `$OOSH_DIR is where it is installed: <path>`, the five-step
lifecycle, and a method table.

#### Step 2 — see the mode and branch position

**What this does:** show the active branch folder, its base, and its position against its upstream.
Read-only.

```bash
oo mode
```

**What you should see:** `Mode: <branch>`, `Path: <folder>`, `Base: <base>`, and
`## <branch>...origin/<branch> [ahead N]`.

#### Step 3 — check the install without changing it

**What this does:** run the diagnostic half of the repair tool: symlinks, required variables, the
shared dev group. Read-only.

```bash
oo user.check
```

**What you should see:** `OK: <home>/config carries every required variable and agrees with the
checkout`, or a `FAIL:` line naming the problem.

#### Step 4 — update the active branch

**What this does:** fetch and fast-forward the active branch folder to its upstream.

**What changes:** **⚠ destructive** — tracked files are updated. Commit or stash local changes
first.

```bash
oo update
```

**What you should see:** git's fetch/merge summary and the oosh update message, or a refusal that
names the reason.

#### Step 5 — repair the user links

**What this does:** re-point `~/config` and `~/oosh` at the canonical tree. Idempotent.

**What changes:** **⚠ destructive** — the two symlinks may be replaced. Config files are not
deleted.

```bash
oo user.fix
oo user.check
```

**What you should see:** one line per link (already correct or repaired), then the `OK:` line.

#### Step 6 — work in another branch folder

**What this does:** clone a branch into its own folder, switch to it, and switch back.

**What changes:** **⚠ destructive** — `oo checkout` writes a folder; `oo mode` changes the active
checkout for new shells.

```bash
oo checkout testing
oo mode testing
oo mode dev
```

**What you should see:** the checkout path, then `Mode: testing`, then `Mode: dev`.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `oo mode` | `<?branch>` | show the mode, or switch to an existing branch folder |
| `oo mode.base.get` | | print the components base |
| `oo checkout` | `<version>` | clone a remote branch as its own folder |
| `oo checkout.remove` | `<version>` | remove a branch folder (the GitHub branch stays) |
| `oo update` | | pull the active branch folder |
| `oo user.check` | `<?username>` | read-only install diagnostics |
| `oo user.fix` | `<?username>` | repair the `~/config` and `~/oosh` symlinks |
| `oo user.init` | `<?username>` | ensure the symlinks match a canonical install |
| `oo shared.init` | | repair shared config ownership and permissions |
| `oo stage` | `<stage> <?reset>` | promote a stage forward (gated; see [testing](testing.md)) |
| `oo new` | `<class>` | create a new script class (script authors; see [oo.md](../../oo.md)) |

## Common mistakes

- Running `oo update` with local changes: commit or stash first; the pull refuses or carries them.
- Assuming `oo mode testing` clones the folder: it does not; run `oo checkout testing` first.
- Running `oo user.fix` on a healthy install: harmless, but `oo user.check` is the read-only answer.
- Running promotion commands to "see what happens": `oo stage` is gated but real. Use
  `promote status` instead.

Full reference: [oo.md](../../oo.md).
