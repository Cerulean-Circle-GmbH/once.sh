# c2 and log — completion and output levels

Two small tools that make every other tool discoverable and readable: `c2` answers "what can this
script do?" and the log system answers "how much should it print?".

## Completion with c2

#### Step 1 — list a script's methods

**What this does:** print every public method of a script, one per line. Read-only.

```bash
c2 function.completion otmux
```

**What you should see:** an alphabetical list of method names (`attach`, `attach.readonly`,
`buffer.*`, …).

#### Step 2 — filter by prefix

**What this does:** list only methods whose name starts with a word. Read-only.

```bash
c2 function.completion otmux config
```

**What you should see:** the filtered family, one method per line:

```
config
config.init
config.reset
config.set
config.set.global
config.show
```

#### Step 3 — use it outside the checkout

**What this does:** pass the full path when you are not in the oosh checkout. Read-only.

```bash
c2 function.completion "$OOSH_DIR/otmux"
```

**What you should see:** the same method list.

## Log levels

Every oosh tool writes through the log system. The level decides what you see:

| Level | Shows | Use |
|---|---|---|
| 1 | errors and test results | CI, clean runs |
| 3 | normal user output (default) | daily use |
| 5 | debug traces | diagnosing a failure |
| 6–7 | very verbose traces | only when asked |

#### Step 4 — run a command at a chosen level

**What this does:** set `LOG_LEVEL` for one command. Read-only.

```bash
LOG_LEVEL=1 oo mode
LOG_LEVEL=5 oo mode
```

**What you should see:** the same mode block at level 1, and additional debug lines at level 5. If
level 5 drops into the step debugger, send `c` to continue or `q` to quit.

**Why it matters:** a silent command is usually just below the level you are watching; raising the
level is cheaper than guessing.

#### Step 5 — read a method's signature

**In short:** the line above each function documents its parameters. Read it in the script:

```
oo.mode() # <?branch> # switch oosh to a branch folder under the base (cloned when missing), or show current mode
```

The three parts are: the method name, the parameters (`<required>`, `<?optional:default>`), and the
description. `c2` and the generated help tables are built from this line.

## Rules of thumb

- Use `c2 function.completion` as the source of truth; docs can lag a branch.
- Keep daily commands at level 3; drop to 1 for scripts and CI.
- Raise to 5 only for the failing command, not the whole session.
- Never filter oosh test output with `head`/`tail`; use the test runner's log level instead.

Full references: [completion-system.md](../../completion-system.md), [log.md](../../log.md).
