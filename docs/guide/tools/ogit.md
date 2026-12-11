# ogit — the git wrapper

Every git call inside oosh goes through `ogit`, never raw `git`. That rule is what makes behaviour
testable and reversible: one wrapper owns branch, index, commit, remote, stash and safety checks.
You can use the same wrapper for your own work.

## Guided steps

#### Step 1 — read the branch and the tree

**What this does:** print the current branch, the local branches, and the short status. Read-only.

```bash
ogit branch.get
ogit branch.list local
ogit status.show
```

**What you should see:** your branch name (`dev` in a dev checkout), the same name in the branch
list, and `## <branch>...origin/<branch>` plus one line per changed file.

#### Step 2 — ask a yes/no question

**What this does:** exit 0 when the working tree and index are clean, 1 otherwise. Read-only.

```bash
ogit status.check; echo "clean_rc=$?"
```

**What you should see:** `clean_rc=0` on a clean tree; `clean_rc=1` when something is modified.

#### Step 3 — read history and compare branches

**What this does:** show the last three commits in one-line form and a three-dot diff stat between
two branches. Read-only.

```bash
ogit commit.log.show HEAD 3 oneline
ogit diff.show dev testing stat
```

**What you should see:** three `<short-sha> <subject>` lines and, when the branches differ, file
names with changed-line counts.

#### Step 4 — inspect the folder layout

**What this does:** one line per branch folder: shape (clone or worktree), dirtiness, ahead/behind,
sharing and trust. Read-only.

```bash
ogit layout.status
```

**What you should see:** `dev`, `main`, `prod`, `testing` (or your set) with `clone` or `worktree`
and the flags for each.

#### Step 5 — commit in a scratch repository

**What this does:** create a throwaway repo under `/tmp`, stage a file with `ogit`, commit it, and
read the log. Nothing in your real checkout is touched.

```bash
repo=/tmp/oosh-ogit-sandbox
rm -rf "$repo"; mkdir -p "$repo"; cd "$repo"; git init -q
printf 'one\n' > file.txt
ogit status.show short "$repo"
ogit index.add all "$repo"
ogit commit.create "guide: scratch commit" "" "" "$repo"
ogit commit.log.show HEAD 1 oneline "$repo"
```

**What you should see:** `?? file.txt`, then `guide: scratch commit` in the one-line log. The empty
`""` arguments are the optional author email and name; an empty message would open an editor.

#### Step 6 — prove the only-caller rule

**What this does:** scan the tracked tree for raw `git` calls outside `ogit`. Read-only.

```bash
ogit caller.validate
```

**What you should see:** an `OK:` verdict and exit code 0. An `INVALID:` line names the file and the
missing exception marker.

#### Step 7 — fix a dubious-ownership error

**What this does:** trust the repository folders for the calling user.

**What changes:** **⚠ destructive** — writes the global git `safe.directory` list. Only do this for
folders you own.

```bash
ogit safeDirectory.ensure
```

**What you should see:** the folders added or already trusted; `git status` then works without the
"dubious ownership" error.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `ogit branch.get` | `<?dir:$OOSH_DIR>` | print the current branch, sanitised |
| `ogit branch.list` | `<?source:local> <?dir>` | list local, remote, or all branches |
| `ogit status.show` | `<?format:short> <?dir>` | short status or porcelain |
| `ogit status.check` | `<?dir>` | exit 0 when the tree and index are clean |
| `ogit diff.show` | `<a> <b> <?format:stat> <?dir>` | three-dot diff between two refs |
| `ogit commit.log.show` | `<?range> <?limit> <?format> <?dir>` | log lines, oneline or custom |
| `ogit commit.create` | `<?message> <?email> <?name> <?dir>` | commit the index |
| `ogit index.add` | `<?scope:all> <?dir> <?paths...>` | stage all, updated, or named paths |
| `ogit stash.push` | `<message> <?dir>` | stash the working tree |
| `ogit layout.status` | `<?base>` | branch-folder shape, dirtiness and trust |
| `ogit caller.validate` | `<?treeRoot>` | prove no script calls raw git |
| `ogit safeDirectory.ensure` | | trust the repo folders (**⚠ writes global config**) |

## Common mistakes

- `not a git repository`: `ogit` defaults to `$OOSH_DIR`; pass the directory only after the earlier
  optional arguments (for example `status.show short "$repo"`).
- `ogit status` is not a method: use `ogit status.show` or `ogit status.check`.
- Staging everything by accident: `index.add` defaults to `all`; name paths for a smaller stage.
- Running `safeDirectory.ensure` for a folder you do not own: it is a trust decision, not a fix-all.

Full reference: [ogit.md](../../ogit.md).
