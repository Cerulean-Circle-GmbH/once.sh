# path — PATH management

`path` lists and edits the shell `PATH`, saves it in `~/paths`, and writes the new value into the
saved config (`$CONFIG`). It is the supported way to add or remove a PATH directory without editing
env files by hand.

## Guided steps

#### Step 1 — list the current PATH

**What this does:** split `PATH` on `:` and print one quoted entry per line. Read-only.

```bash
path list
```

**What you should see:** each PATH entry on its own line in single quotes, for example:

```
'/usr/local/bin'
'/usr/bin'
'/bin'
```

#### Step 2 — print an export line

**What this does:** build an `export PATH=...` line in `RESULT` and print it. Read-only.

```bash
path env
```

**What you should see:** `export PATH=` followed by the current colon-separated PATH, wrapped by the
`RESULT` output block.

#### Step 3 — read the saved PATH line

**What this does:** print the `export PATH=` line stored in the active config file (`$CONFIG`).
Read-only.

```bash
path show.oosh.path
```

**What you should see:** the saved line, e.g. `export PATH="$HOME/oosh:$HOME/oosh/ng:…"`.

#### Step 4 — append a directory to the saved PATH

**What this does:** add `<dir>` to the end of `PATH`, remove duplicates of it, and save the result
into `$CONFIG` through `config.save`.

**What changes:** **⚠ destructive** — rewrites the `PATH` line in `$CONFIG` for future shells.
This shell's current `PATH` is not updated; open a new shell (or re-source `$CONFIG`) to use it.

```bash
path append /opt/example
```

**What you should see:** the updated PATH and the "Path updated in OOSH config" message with the
reconfigure instructions.

#### Step 5 — prepend or remove a directory

**What this does:** put `<dir>` at the front of `PATH`, or remove it, and save the result.

**What changes:** **⚠ destructive** — rewrites the `PATH` line in `$CONFIG` for future shells.

```bash
path prepend /opt/example
path remove /opt/example
```

**What you should see:** the same update message after each command; a new shell can then run
`path list` to confirm the entry is first or gone.

#### Step 6 — save and load the user list `~/paths`

**What this does:** `path save` writes the current PATH entries, one per line, to `~/paths`;
`path load` reads `~/paths`, joins it into a PATH value in the result file, and updates the config.

**What changes:** **⚠ destructive** — `path save` overwrites `~/paths`; `path load` updates config.
These are for the `main`-style paths file and git-only workflows; most users use `path append`.

```bash
path save
path load
```

**What you should see:** `path save` creates/overwrites `~/paths` with one entry per line;
`path load` prints its result and the config update message.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `path list` | | print PATH entries, one quoted entry per line |
| `path env` | | put `export PATH=...` in `RESULT` and print it |
| `path append` / `path add` / `path push` | `<dir>` | append a directory, de-duped, and save config |
| `path prepend` / `path put` | `<dir>` | prepend a directory, de-duped, and save config |
| `path remove` / `path rm` | `<dir>` | remove all occurrences and save config |
| `path save` | | write current PATH entries to `~/paths` |
| `path load` | | read `~/paths` into PATH/result and update config |
| `path file.global` | | print `/etc/paths` (macOS) |
| `path file.user` | | print `~/paths` |
| `path file.custom` | `<file>` | print a custom paths file |
| `path file.use.global` | | copy `/etc/paths` to `~/paths` |
| `path file.user.set` | | apply `~/paths` to PATH/result and update config |
| `path show.oosh.path` | | print the `export PATH=` line in `$CONFIG` |
| `path show.once.path` | | print the PATH line from `~/.once` |
| `path status` | | compare the OOSH and ONCE PATH settings |
| `path edit` | | edit `~/paths` in vim |

Completion after `path append `, `path prepend `, `path remove ` and `path file.custom ` completes
directories on the current filesystem.

Full reference: [path.md](../../path.md).

## Common mistakes

- **Expecting the current shell to change immediately.** `path append`/`prepend`/`remove` write the
  config; open a new shell or re-source `$CONFIG` to load the new PATH.
- **Adding a directory with a trailing order assumption.** `append` puts it at the end; use
  `prepend` to override tools earlier on PATH.
- **Running `path save` over a `~/paths` you edited.** It overwrites the file with the current PATH.
- **Editing `user.env`'s PATH line by hand.** Use `path append` / `path remove` so duplicates and
  quoting are handled by the tool.
