# agentRoom — agent room and registry

`agentRoom` is the management UI/server for a room of agents: it starts and stops a backend, lists
running agents with their ports, PIDs, roles and workdirs, shows logs and health, and updates or
rebuilds the room installation. It is a service/management tool; most actions start or stop
processes.

## Guided steps

#### Step 1 — list the agents in the room

**What this does:** print the agent registry table: agent, port, PID, role and workdir, plus the
total count. Read-only.

```bash
agentRoom list
```

**What you should see:** a table with columns `AGENT PORT PID ROLE WORKDIR` and a
`Total: N running agents` line (zero rows on a host with no room agents).

#### Step 2 — list agent IDs and ports

**What this does:** print the ID list and port list separately. Read-only.

```bash
agentRoom list.ids
agentRoom list.ports
```

**What you should see:** one ID and one port per line (empty when no agents are running).

#### Step 3 — read room health and logs

**What this does:** report room health and show recent logs. Read-only.

```bash
agentRoom health
agentRoom logs
```

**What you should see:** a health summary and the recent room log lines. Add a follow mode with
`agentRoom logs.follow`.

## Starting and managing the room (owns the room / disposable hosts)

| Method | Parameters | What it does |
|---|---|---|
| `agentRoom.backend.start` / `.stop` / `.status` | | manage the room backend process (**⚠ starts/stops services**) |
| `agentRoom.agent.start` / `.stop` / `.status` | | manage one room agent (**⚠ starts/stops processes**) |
| `agentRoom.start.all` / `.stop.all` / `.restart.all` | | manage every agent (**⚠ changes all processes**) |
| `agentRoom.setup` / `.install` / `.update` / `.rebuild` | | install or update the room (**⚠ changes installation**) |
| `agentRoom.chat` | | open the room chat/UI |

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `agentRoom.list` | | agent registry table |
| `agentRoom.list.ids` | | running agent IDs |
| `agentRoom.list.ports` | | running agent ports |
| `agentRoom.discover` | | discover room information |
| `agentRoom.health` | | room health summary |
| `agentRoom.logs` / `agentRoom.logs.follow` | | recent logs / follow logs |
| `agentRoom.agent.status` | | status of one agent |
| `agentRoom.backend.status` | | status of the room backend |
| `agentRoom.chat` | | room chat interface |

Full reference: [agentRoom.md](../../agentRoom.md).

## Common mistakes

- Running `agentRoom.stop.all` or `rebuild` while agents are doing work: it stops or replaces the
  whole room.
- Confusing `agentRoom` with `hiveMind`: `hiveMind` manages Claude Code agents in this tmux session;
  `agentRoom` manages the room backend and its agent registry.
- Expecting `list` to show zero agents as an error: an empty room is normal on a fresh host.
