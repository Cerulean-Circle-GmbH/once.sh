# agents — claudeCode and hiveMind

`claudeCode` manages Claude Code sessions on this host. `hiveMind` runs a team of real Claude agents
in tmux panes. Both cost tokens; both need the `claude` CLI.

> **Cost and safety:** `hiveMind init` launches real agents, and `train`/`broadcast` send them work.
> Run these only when you own the session and accept the cost. `hiveMind kill` stops the whole team.

## Guided steps

#### Step 1 — list Claude sessions

**What this does:** list the Claude Code sessions on this host as a tree. Read-only.

```bash
claudeCode list
```

**What you should see:** a session tree, or `No Claude projects directory found: ...` if this host
has never run Claude.

#### Step 2 — resume a session

**What this does:** resume a specific session by role name or UUID.

```bash
claudeCode join <session>
```

**What you should see:** the Claude Code UI for that session. If the argument is ambiguous, the
completion offers the available names.

#### Step 3 — see the team roles

**What this does:** list the role definitions hiveMind can teach. Read-only.

```bash
hiveMind roles
```

**What you should see:** `agent-teacher`, `oosh-expert`, `scrum-master`, and a count.

#### Step 4 — check what is already running

**What this does:** list the registered agents in the active team and show the session overview.
Read-only.

```bash
hiveMind list
hiveMind status
```

**What you should see:** nothing when no team is running, or one row per agent with role, pane and
state, plus a one-line overview.

#### Step 5 — start a small team

**What this does:** create panes, launch the Claude CLI, and teach each role. Skip it when Step 4
already shows agents.

**What changes:** **⚠ destructive** — starts real agents and spends tokens. `kill` ends them.

```bash
hiveMind init orchestrator,coder
hiveMind list
```

**What you should see:** pane-creation output, then two rows for `orchestrator` and `coder`.

#### Step 6 — send work and watch it

**What this does:** send one message to every agent, capture one agent's pane, and optionally teach
a role.

**What changes:** **⚠ destructive** — `broadcast` and `train` send work to real agents (cost).

```bash
hiveMind broadcast "report status in one line"
hiveMind monitor orchestrator
hiveMind train orchestrator
```

**What you should see:** the recipient list, the agent's recent output, and training progress ending
in a verdict.

#### Step 7 — stop the team

**What this does:** stop every agent and the hiveMind session.

**What changes:** **⚠ destructive** — ends the whole team.

```bash
hiveMind kill
hiveMind list
```

**What you should see:** shutdown messages, then an empty list.

#### Step 8 — check for claudeFlow

**What this does:** ask whether this checkout ships the optional `claudeFlow` wrapper. Read-only.

```bash
command -v claudeFlow || echo "claudeFlow not installed on this branch"
```

**What you should see:** a path when present, or the fallback message. The wrapper and its commands
are documented in [claudeFlow.md](../../claudeFlow.md), but not every branch ships it.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `claudeCode list` | `<?--json>` | list sessions on this host |
| `claudeCode join` | `<session>` | resume a session by name or UUID |
| `claudeCode fork` | `<sessionId>` | fork a session with a new ID |
| `hiveMind roles` | | list role definitions |
| `hiveMind list` | | list agents in the active team |
| `hiveMind status` | | one-line session overview |
| `hiveMind init` | `<?agents> <?workdir>` | create and teach a team (**⚠ cost**) |
| `hiveMind broadcast` | `<message>` | send a message to every agent (**⚠ cost**) |
| `hiveMind monitor` | `<?name-or-lines> <?session-or-lines>` | capture a pane |
| `hiveMind send.message` | `<name> <message>` | send to one agent safely |
| `hiveMind train` | `<role> <?session>` | verify reading list and train a role (**⚠ cost**) |
| `hiveMind handoff` | `<target> <?session>` | compact and hand off a session |
| `hiveMind kill` | | stop the team (**⚠ destructive**) |

## Common mistakes

- `claude: command not found`: install the Claude CLI or skip the write steps; Steps 1–4 are still
  useful.
- Starting a second team on top of a running one: check `hiveMind list` first.
- Killing someone else's team: `hiveMind kill` is global for the session; confirm ownership.
- Treating `claudeFlow` as present: check with Step 8 before following its docs.

Full references: [claudeCode.md](../../claudeCode.md), [hivemind.md](../../hivemind.md),
[claudeFlow.md](../../claudeFlow.md).
