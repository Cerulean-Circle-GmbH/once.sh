# Daily workflows

**Time:** 30–45 minutes · **Prereqs:** [Your first hour](01-first-hour.md).

These are the jobs people actually do. Each recipe shows the commands, what they change, and what
success looks like. Follow the link under each recipe for the full chapter.

## Update your checkout

#### Step 1 — see where you are, then update

**What this does:** print the active mode and branch, then fetch and fast-forward that branch folder.

- `oo mode` reads the current mode, folder and branch position.
- `oo update` fetches and fast-forwards the active folder to its upstream.

**What changes:** **⚠ destructive** — `oo update` updates tracked files. Commit or stash local
changes first.

```bash
oo mode
oo update
```

**What you should see:** the mode block, then git's fetch/merge summary and the oosh update message.
A refusal tells you why the fast-forward could not happen.

More: [oo](tools/oo.md), [ogit](tools/ogit.md).

## Switch branches

#### Step 2 — create or switch a branch folder

**What this does:** bring a branch into its own folder and switch new shells to it.

- `oo checkout testing` clones the `testing` branch into `<base>/testing` if it is missing; an
  existing folder is aligned, not pulled.
- `oo mode testing` switches the environment to that folder.
- `oo mode dev` switches back.

**What changes:** **⚠ destructive** — `oo checkout` writes a new folder and `oo mode` changes which
checkout every new shell uses. Do not run this on a shared host without agreement.

```bash
oo checkout testing
oo mode testing
oo mode dev
```

**What you should see:** the checkout line for the new folder, `Mode: testing` then `Mode: dev`, and
the matching branch status under each.

More: [oo](tools/oo.md), [config](tools/config.md).

## Run a long job without holding the terminal

#### Step 3 — start a session and send the job

**What this does:** create a named session, run a command inside it, and read the result later.

- `otmux new jobs` creates and attaches a session (inside tmux it stays detached).
- `otmux send.enter jobs "<command>"` types the command and presses Enter in that session.
- `tmux capture-pane -pt jobs` prints the visible pane, including the result.

```bash
otmux new jobs
otmux send.enter jobs "sleep 2; echo job finished"
sleep 3
tmux capture-pane -pt jobs
```

**What you should see:** `job finished` near the bottom of the captured pane. Detach with
`Ctrl+b d`; return with `otmux attach jobs`.

More: [otmux](tools/otmux.md).

## Check git state without changing it

#### Step 4 — ask ogit four safe questions

**What this does:** read the branch, the working tree, a yes/no cleanliness check, and the folder
layout. All read-only.

- `ogit branch.get` prints the sanitised branch name.
- `ogit status.show` is `git status --short --branch`.
- `ogit status.check` exits 0 when clean and 1 when dirty; `echo $?` shows the code.
- `ogit layout.status` lists every branch folder, its shape, dirtiness, ahead/behind and trust.

```bash
ogit branch.get
ogit status.show
ogit status.check; echo "clean_rc=$?"
ogit layout.status
```

**What you should see:** `dev` (or your branch), a short status, `clean_rc=0` on a clean tree, and
one line per branch folder with `clone` or `worktree`.

More: [ogit](tools/ogit.md).

## Reach another machine

#### Step 5 — inspect a configured host and run one command

**What this does:** show the SSH hosts oosh knows about, print one Host block, and run `uptime` on
it.

- `ossh config.list` prints `~/.ssh/config`.
- `ossh config.get <host>` prints the named Host block.
- `ossh exec <host> "uptime"` runs the command over SSH.

**What changes:** **⚠ destructive** — `ossh exec` runs a command on the remote host. Use a read-only
command such as `uptime` until you are sure.

```bash
ossh config.list
ossh config.get <host>
ossh exec <host> "uptime"
```

**What you should see:** your Host blocks, the chosen block again, and the remote uptime line.

More: [ossh](tools/ossh.md).

## Run a container

#### Step 6 — start a scratch container and remove it

**What this does:** list images, start one interactively under a scratch name, then remove it.

- `odocker image.list` lists local images.
- `odocker container.run <image> guide-test` runs the image attached (`-it`), so you get its shell.
- `exit` leaves the shell and stops the container.
- `odocker container.list.all` shows stopped containers too.
- `odocker container.remove guide-test` deletes the scratch container.

**What changes:** **⚠ destructive** — starts and then deletes the container named `guide-test`.
Never use a name you did not choose.

```bash
odocker image.list
odocker container.run <image> guide-test
# inside the container: echo hello; exit
odocker container.list.all
odocker container.remove guide-test
```

**What you should see:** a container shell, `hello`, then a row for `guide-test` with status
`Exited`, then the Docker removal output.

More: [odocker](tools/odocker.md).

## Run tests and read the pipeline

#### Step 7 — one test, one platform list, one status

**What this does:** run a single fast test, list supported platforms, and read the promotion state.
The first two are read-only; `promote status` is read-only as well.

```bash
test.suite run c2 1
platform list
promote status
```

**What you should see:** a test summary with counts, one line per platform with tier info, and the
promotion state machine position plus branch status.

**Why it matters:** these three commands answer "does it work?", "where can it install?", and "where
are we in the pipeline?" without changing anything.

More: [testing](tools/testing.md).

## Start agents

#### Step 8 — create a small team, watch it, stop it

**What this does:** list roles, start two agents, read their registry and one pane, then stop them.

- `hiveMind roles` lists the role files.
- `hiveMind init orchestrator,coder` creates panes, launches the Claude CLI and teaches each role.
- `hiveMind list` shows the registered agents.
- `hiveMind monitor orchestrator` captures that agent's recent output.
- `hiveMind kill` stops every agent and the hiveMind session.

**What changes:** **⚠ destructive** — starts real Claude agents (token cost) and `kill` ends the
whole team. Only run it when you own the session and accept the cost. If a team already exists, skip
the `init` and use the existing agents.

```bash
hiveMind roles
hiveMind init orchestrator,coder
hiveMind list
hiveMind monitor orchestrator
hiveMind kill
```

**What you should see:** three role names, pane-creation output, two agent rows, the agent's recent
output, and shutdown messages; `hiveMind list` is empty afterwards.

More: [agents](tools/agents.md).

## Next

Pick the tool chapter for the job in front of you, or keep the
[method-discovery reference](reference/method-discovery.md) open while you work.
