# otmux — sessions and panes

`otmux` wraps tmux with oosh method names. A **session** survives the terminal that created it; a
**window** holds **panes**. Most daily work is: create a session, send commands into it, capture the
output, and kill it when done.

## Guided steps

#### Step 1 — check tmux

**What this does:** print the tmux version. Read-only.

```bash
tmux -V
```

**What you should see:** `tmux 3.x` or newer. If tmux is missing, `otmux install` installs it
(**⚠ destructive**: installs a package).

#### Step 2 — create a session

**What this does:** create a session named `demo` and attach to it when you are not already inside
tmux. Inside tmux the same command creates it detached.

```bash
otmux new demo
```

**What you should see:** your terminal switches into `demo` and the status bar appears. Detach with
`Ctrl+b` then `d`.

#### Step 3 — list and test sessions

**What this does:** list sessions and ask whether `demo` exists. Read-only.

```bash
otmux sessions
otmux has demo; echo "has_rc=$?"
```

**What you should see:** `demo` in the list and `has_rc=0`.

#### Step 4 — send a command and read the result

**What this does:** type a command into `demo`, press Enter, then print the visible pane.

```bash
otmux send.enter demo "echo hello from otmux"
tmux capture-pane -pt demo
```

**What you should see:** `hello from otmux` near the bottom of the captured pane.

#### Step 5 — split the current window

**What this does:** split the current window top/bottom. Run it inside the session.

```bash
otmux split v
tmux list-panes -t demo
```

**What you should see:** two panes listed for `demo`.

#### Step 6 — attach, detach, and kill

**What this does:** return to the session from any shell, leave it, then destroy it.

**What changes:** **⚠ destructive** — `otmux kill demo` ends every process in the session.

```bash
otmux attach demo
# Ctrl+b d to detach
otmux kill demo
otmux has demo; echo "after_kill_rc=$?"
```

**What you should see:** the session UI, your original prompt after detaching, then
`after_kill_rc=1`.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `otmux new` | `<?name> <?command>` | create a session; attaches unless already inside tmux |
| `otmux attach` | `<?target>` | attach to a session |
| `otmux detach` | | detach from the current session |
| `otmux sessions` | | list sessions |
| `otmux has` | `<target>` | exit 0 when the session exists |
| `otmux send` | `<target> <keys>` | send raw keys to a pane |
| `otmux send.enter` | `<target> <text>` | send text and press Enter |
| `otmux send.keys` | `<target> <keys>` | send a key sequence such as `"ls -la" Enter` |
| `otmux split.v` | `<?command>` | split top/bottom |
| `otmux split.h` | `<?command>` | split side by side |
| `otmux kill` | `<target>` | destroy a session (**⚠ destructive**) |
| `otmux install` | | install tmux and initialise the config (**⚠ installs**) |

## Common mistakes

- `sessions should be nested with care`: you are already inside tmux; `otmux new name` still works,
  it just stays detached.
- `no current client`: the split/attach commands need a client; run them inside an attached session.
- Killing the wrong session: list first (`otmux sessions`) and use exact names; `kill` accepts a target
  name, not a pattern.
- Expecting the command to run in your pane: `send.enter` targets the named session, not the pane
  you are looking at.

Full reference: [otmux.md](../../otmux.md).
