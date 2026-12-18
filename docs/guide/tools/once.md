# once — ONCE server deployment

ONCE is the server side of the project: it provisions a host with nginx, certbot/Keycloak,
repositories and an ONCE configuration. The installer is `init/once` in the oosh checkout. It is a
policy-driven **state machine** (42 states) that walks a server from `not.installed` to a running
ONCE installation.

The client oosh tools in this guide do not need ONCE; this chapter is only for deploying an ONCE
server.

## Guided steps

#### Step 1 — check the ONCE installer state and version

**What this does:** print the ONCE state, state list and installer version without changing
anything. Read-only.

```bash
./init/once v
```

**What you should see:** `ONCE_STATE[0]=not.installed` on an untouched host, the state list or
version line such as `./init/once version: …`, and instructions that `once install` is needed.
This does not install anything.

**Why it matters:** the installer is a resumable state machine; this shows where the host stands
before running the next install step.

#### Step 2 — print the ONCE state machine

**What this does:** run the installer with no arguments to print the 42 states and the next
required state. Read-only.

```bash
./init/once
```

**What you should see:** `ONCE_STATES` entries from `not.installed` through `domain.set`,
`privileges`, `user`, `root`, `repo.checkedout.scenario.branch`, `docker.installed`,
`nginx.started`, `certbot.started`, `keycloak.started` and the final certificates-installed state,
ending with the warning that `once install` is required.

## Installing ONCE (server / disposable hosts only)

Run as **root** on the server you intend to provision:

| Step | Command | What it does |
|---|---|---|
| install | `sudo ./init/once install` | first install: creates the ONCE state and runs the state machine |
| version | `once v` | version/state check after install |
| domain | `once domain.set <your.domain.com>` | sets the ONCE domain (use `localhost` for development) |
| discover | `once domain.discover` | discovers the domain from host configuration |
| next | follow the state machine | `once init` prints what to do next |

Use a fresh VM/container: ONCE changes nginx, Docker, Keycloak, certificates and the host's
accounts. Never run the install steps on a machine with work you care about.

## Command reference

| Command | What it does |
|---|---|
| `./init/once v` | print installer version and state |
| `./init/once` | print the ONCE state machine |
| `sudo ./init/once install` | install ONCE and enter the state machine (**⚠ destructive**) |
| `once v` | version check |
| `once init` | initialise/continue the ONCE configuration |
| `once domain.set <domain>` | set the ONCE domain |
| `once domain.discover` | discover the domain from host configuration |

See the [README § Advanced usage: ONCE Server](../../../README.md) for the full installation
narrative and the [outline](../../outline.md) for the project map.

## Common mistakes

- Running `init/once install` without root: the installer requires root.
- Expecting ONCE to be installed by the oosh one-liner: they are separate; oosh is the client
  environment, ONCE is the server deployment.
- Skipping states or editing ONCE state files by hand: the state machine is resumable; rerun it and
  fix the reported missing prerequisite instead.
