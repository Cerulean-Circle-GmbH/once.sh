# OOSH User Guide

This guide is for people who **use** oosh: install it, run commands, work in tmux, manage
branches, reach other machines, use containers, run tests and steer agents. It is not about
writing oosh scripts.

## Choose your path

| You are… | Read |
|---|---|
| **New to oosh** | [Install](00-install.md) → [Your first hour](01-first-hour.md) → [Daily workflows](02-daily-workflows.md) |
| **Using it daily** | [Daily workflows](02-daily-workflows.md) → the tool chapter you need |
| **Looking for a command** | [Finding any method](reference/method-discovery.md) → the tool chapter → `c2` |

The tool chapters are short and link to the full reference docs:

| Tool | What it is for |
|---|---|
| [oo](tools/oo.md) | the management interface: update, mode, checkout, repair |
| [config](tools/config.md) | persisted settings and the user/shared tiers |
| [otmux](tools/otmux.md) | tmux sessions and panes |
| [ogit](tools/ogit.md) | every git operation oosh performs |
| [ossh](tools/ossh.md) | SSH configs, keys and remote commands |
| [odocker](tools/odocker.md) | images, containers and workspaces |
| [agents](tools/agents.md) | `claudeCode` and `hiveMind` |
| [testing](tools/testing.md) | `test.suite`, `platform`, `promote` |
| [state](tools/state.md) | state machines: inspect and advance multi-step workflows |
| [path](tools/path.md) | list and edit PATH entries safely |
| [user](tools/user.md) | accounts, groups, passwords and SSH identity |
| [os and osx](tools/os.md) | OS detection, services and macOS helpers |
| [disk](tools/disk.md) | disk inventory, space and size conversion |
| [backup](tools/backup.md) | configured rsync backups and diffs |
| [certificates](tools/certificates.md) | ONCE certificate scenarios |
| [share and snet](tools/share.md) | Samba file sharing and network services |
| [once](tools/once.md) | ONCE server deployment state machine |
| [setup](tools/setup.md) | headless host provisioning (install state 50) |
| [agentRoom](tools/agentRoom.md) | agent room backend and registry |
| [scrumMaster](tools/scrumMaster.md) | PDCA workflow manager and team metrics |
| [context](tools/context.md) | agent context file schema and lifecycle |
| [internals](tools/internals.md) | script-authoring helpers: `this`, `line`, `loop`, `check`, `debug`, … |
| [completion and log](tools/c2-log.md) | completion and log levels |

Reference:

- [Finding any method](reference/method-discovery.md)
- [Is it broken?](reference/health-check.md) — install, tool and Docker image checks
- [Safety: what changes and what is safe](reference/safety.md)
- [Troubleshooting](reference/troubleshooting.md)
- [Glossary](appendix-glossary.md)

## How to read the examples

Commands are shown as a sequence. Run them in order.

**What this does:** explains the command, its flags, and what it touches.

```bash
oo mode
```

**What you should see:** the block below is the real output; short outputs are shown in full.

```
Mode: dev
Path: /home/you/oosh
Base: /home/you
## dev...origin/dev
```

**Why it matters:** examples explain why a step exists when it is not obvious.

**What changes:** a command that changes something is marked **⚠ destructive** and says exactly
what it updates. Read that line before running it. A read-only alternative is given where one
exists.

## Platforms

Examples are Linux-first. Commands that differ on macOS carry a `> macOS:` callout (Homebrew bash,
`brew install`, host naming). Docker-specific steps say so; the rest works without Docker.

## Safety in one paragraph

Read-only commands are safe anywhere. Commands that write to your config, checkout, `~/.ssh`,
Docker, or an agent team are marked **⚠ destructive**. Never run those on a machine you do not own,
and never run `promote` or `oo stage` unless you intend to change a branch. The full list is in
[Safety](reference/safety.md).

## If you get stuck

Start with `oo user.check` and the [Troubleshooting](reference/troubleshooting.md) map. For any
script, run it with no arguments to see its banner, or read its method list with
`c2 <script>`.
