# Install oosh

**Time:** 10–20 minutes · **Prereqs:** a terminal and network access.

## Before you start

oosh needs three things: a shell, a way to download files, and git. You need bash 4 or newer;
macOS ships bash 3.2, so install a newer bash with Homebrew first.

#### Step 1 — check the prerequisites

**What this does:** print the bash and git versions and check which download tool is available.
Read-only.

```bash
bash --version | head -1
git --version
command -v curl || command -v wget || command -v fetch
```

**What you should see:** `GNU bash, version 4.x` or `5.x`, a git version, and one path for curl,
wget or fetch. If bash is 3.x on macOS, run `brew install bash` before continuing.

**Why it matters:** the installer checks bash and git, but it needs one of the three download tools
to fetch itself.

#### Step 2 — run the installer

**What this does:** download the POSIX installer from the `dev` branch and run it. It installs
oosh under your home directory, writes the shell hooks, and re-execs a clean shell when it finishes.

**What changes:** **⚠ destructive** — creates or updates `~/oosh` and `~/config`, and edits your
shell startup files. It may ask for your sudo password on Linux.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Cerulean-Circle-GmbH/once.sh/dev/init/oosh)"
```

**What you should see:** installer progress ending with a completion message and a fresh shell with
an oosh prompt. Without curl, substitute `wget -O-` or `fetch -o -` for `curl -fsSL`.

**Why it matters:** this is the only installation command; everything else runs from the installed
environment. This installs the `dev` branch; replace `dev` with `prod` in the URL for a stable
install.

> **macOS:** the installer looks for a Homebrew bash and reports how to install one if it is
> missing. After `brew install bash`, run the same one-liner.

#### Step 3 — confirm the install

**What this does:** print the `oo` banner, the install location, and the public commands. Read-only.

```bash
oo
```

**What you should see:** `You started`, the line `$OOSH_DIR is where it is installed: /home/you/oosh`,
the five-step lifecycle, and a method table. A trailing `xargs: unmatched single quote` warning can
appear while the help table is generated; it is harmless.

**Why it matters:** if this prints a command-not-found error, the shell hook did not load; open a
new terminal and try again.

#### Step 4 — check the mode and the install health

**What this does:** show which branch folder is active, then run the read-only half of the repair
tool (symlinks, required variables, shared group). Nothing is changed.

```bash
oo mode
oo user.check
```

**What you should see:** `Mode:`, `Path:`, `Base:` and a `## <branch>...origin/<branch>` line from
the first command; `OK: /home/you/config carries every required variable and agrees with the
checkout` from the second.

**Why it matters:** `oo mode` answers "which code am I running?", and `oo user.check` is the first
command to run when something feels broken.

#### Step 5 — repair the user links, only if Step 4 failed

**What this does:** re-point `~/config` and `~/oosh` at the canonical shared tree.

**What changes:** **⚠ destructive** — replaces the two symlinks if they point elsewhere. It does not
delete config files and is safe to run twice.

```bash
oo user.fix
oo user.check
```

**What you should see:** one line per link saying it is already correct or was repaired, then the
`OK:` line from Step 4.

**Why it matters:** a broken link is the most common cause of "command not found" and missing config
after installation.

#### Step 6 — update to the latest code (optional)

**What this does:** fetch and fast-forward the active branch folder to its upstream.

**What changes:** **⚠ destructive** — updates tracked files in the active folder. Commit or stash
local changes first.

```bash
oo update
```

**What you should see:** git's fetch/merge summary and the oosh update message, or a clear refusal
when the tree cannot be fast-forwarded.

**Why it matters:** `oo update` is how you get fixes; it never merges between branches (that is the
promotion pipeline's job).

## Next

Continue with [Your first hour](01-first-hour.md).
