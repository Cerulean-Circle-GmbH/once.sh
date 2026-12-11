# Safety: what changes and what is safe

Every example in this guide marks commands that change something. This page collects the rules.

## The three markers

| Marker | Meaning |
|---|---|
| **⚠ destructive** | changes files, config, containers, branches, agents, or a remote host |
| **optional** | not needed for the happy path; safe to skip |
| **Read-only** | prints or inspects; changes nothing |

A read-only command is safe on any host. A destructive one needs an owner, a backup, and a reason.

## Commands to treat with care

| Command | What it changes | Read-only alternative |
|---|---|---|
| `oo update` | tracked files in the active branch folder | `oo mode`, `ogit status.show` |
| `oo mode <branch>` | the active checkout for new shells | `oo mode` |
| `oo checkout <branch>` | creates a branch folder | `ogit layout.status` |
| `oo user.fix` / `oo user.init` | the `~/config` and `~/oosh` symlinks | `oo user.check` |
| `oo shared.init` | shared config ownership and permissions | `oo user.check` |
| `oo stage` / `promote …` | shared branches | `promote status`, `promote report` |
| `config set` / `config unset` | `user.env` | `config list`, `config get` |
| `otmux kill` | a session and its processes | `otmux sessions`, `otmux has` |
| `ogit safeDirectory.ensure` | the global git trust list | `git config --global --get-all safe.directory` |
| `ossh config.create` / `delete` | `~/.ssh/config` | `ossh config.list`, `config.get` |
| `ossh key.push` | a remote `authorized_keys` | `ossh key.get.name` |
| `odocker container.run` / `remove` / `reset` | containers | `container.list.*` |
| `odocker system.prune` | every unused Docker object | `docker system df` |
| `hiveMind init` / `train` / `broadcast` | starts or feeds real agents (cost) | `hiveMind roles`, `hiveMind list` |
| `hiveMind kill` | the whole agent team | `hiveMind list` |
| `platform test` | a Docker container, not your host | `platform list` |
| `oo user.delete`, `user create` | real accounts | `oo user.check` |

## Before a destructive run

**What this does:** snapshot the things the command can change.

```bash
mkdir -p /tmp/oosh-safety
cp -a ~/.ssh/config /tmp/oosh-safety/ssh.config.bak 2>/dev/null
cp -a "$CONFIG_PATH/user.env" /tmp/oosh-safety/user.env.bak 2>/dev/null
tmux ls > /tmp/oosh-safety/tmux.before 2>/dev/null
docker ps -a --format '{{.Names}}' > /tmp/oosh-safety/containers.before 2>/dev/null
ogit status.show > /tmp/oosh-safety/git.before
```

**What you should see:** no output when the files exist and are copied; a missing optional file
(for example `~/.ssh/config`) is ignored by `2>/dev/null`.

## Never on a shared host

- `odocker system.prune`, `container.prune.*`, `image.prune`, `volume.prune`, `network.prune`.
- `hiveMind kill` when the team is not yours.
- `oo mode` / `oo checkout` when others rely on the active checkout.
- Promotion commands (`oo stage`, `promote …`) unless you are releasing.
- Any `user delete` or `password.set` against a real account.

## After a destructive run

Check that the expected change happened and nothing else did:

```bash
oo mode
oo user.check
ogit status.show
tmux ls
docker ps -a --format '{{.Names}}'
```

**What this does:** re-read the five surfaces a destructive command can touch. Read-only.
**What you should see:** the mode you intended, a healthy config, the git state you expected, only
your sessions, and only the containers you expect.
