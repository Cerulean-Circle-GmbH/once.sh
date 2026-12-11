# Your first hour

**Time:** 45–60 minutes · **Prereqs:** oosh installed ([Install](00-install.md)).

## What oosh is

Every oosh tool is a script, and every public function in it is a **method** named
`script.object.verb`. You call it from the shell with spaces (`otmux sessions`) or, inside a script, with
dots (`otmux.sessions`). The dot form is what the code uses; the space form is what you type. A method
shown as `otmux.send.enter` is called as `otmux send enter`.

#### Step 1 — see a tool's methods

**What this does:** ask the completion engine for every public method of `otmux`, then filter to the
`config` family. Read-only.

```bash
c2 function.completion otmux | head -12
c2 function.completion otmux config
```

**What you should see:** an alphabetical list starting with `attach`, then the filtered family:

```
attach
attach.readonly
...
config
config.init
config.reset
config.set
config.set.global
config.show
```

**Why it matters:** this is the authoritative list for your branch. Docs can lag; completion cannot.

#### Step 2 — read a method's parameters

**What this does:** show the `oo` methods in the `mode` family. Read-only.

```bash
c2 function.completion oo mode
```

**What you should see:** `mode`, `mode.align`, `mode.base.get`, `mode.base.set`, `mode.list`,
`mode.setup`, `mode.stage`.

**Why it matters:** a method's help line is generated from the signature comment above its function;
the method name plus its parameters is the whole interface.

#### Step 3 — start a session

**What this does:** create a tmux session named `guide` and attach to it. Read-only with respect to
files; it starts a background process.

```bash
otmux new guide
```

**What you should see:** your terminal switches to the new session and a status bar appears.

**Why it matters:** oosh assumes tmux for long jobs, agent panes, and remote control. Detach with
`Ctrl+b` then `d`; return with `otmux attach guide`.

#### Step 4 — drive the session from outside

**What this does:** check that `guide` exists, type a command into it, and capture the visible pane.
Read-only.

```bash
otmux has guide
otmux send.enter guide "echo hello from oosh"
tmux capture-pane -pt guide
```

**What you should see:** no output from `has` (exit code 0), then `hello from oosh` near the bottom
of the captured pane.

**Why it matters:** `send.enter` plus `capture-pane` is how scripts test interactive tools without a
human at the keyboard.

#### Step 5 — split and clean up

**What this does:** split the current window top/bottom, then destroy the session.

**What changes:** **⚠ destructive** — `otmux kill guide` ends every process in that session. Make
sure nothing you need is running there.

```bash
otmux split v
otmux kill guide
```

**What you should see:** the status bar shows two panes after the split, then no output from `kill`;
`otmux sessions` no longer lists `guide`.

**Why it matters:** sessions outlive terminals; naming them and killing them is what keeps a host
tidy.

#### Step 6 — look at your settings

**What this does:** list the config files, print the per-user file, and read one stored value.
Read-only.

```bash
config discover
config list user
config get CONFIG_PATH
```

**What you should see:** the config directory followed by file names (`user.env`, `oosh.env`,
`log.env`, …), the exports from `user.env`, and `$HOME/config` (stored as written, not expanded).

**Why it matters:** settings that survive a new shell live in `$CONFIG_PATH`, not in your current
environment.

#### Step 7 — understand log levels

**In short:** oosh tools use log levels. **1** shows errors only, **3** is normal user output, **5
and above** add debug traces and may stop in the step debugger. Tests accept the level as their first
argument (`test.suite run c2 1`); tools read `LOG_LEVEL` from the environment. The full reference is
[log.md](../log.md).

**Why it matters:** when a command looks silent, raise the level before assuming it failed; when
output is noisy, lower it.

## Checkpoint

**What this does:** prove the session lifecycle and the install check in one pass. Read-only.

```bash
otmux has guide; echo "has rc=$?"
oo user.check
```

**What you should see:** `has rc=1` after Step 5 (the session is gone) and the `OK:` line from
`oo user.check`.

## Next

Continue with [Daily workflows](02-daily-workflows.md), or go deeper on one tool from the
[guide index](README.md).
