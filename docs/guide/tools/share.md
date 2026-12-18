# share and snet — file sharing and network services

`share` sets up and checks Samba file sharing on this host. `snet` manages network service helpers
(Docker service status/install, service start/stop/status, updates). Both are host-administration
tools: most methods need root and change the machine.

## Guided steps

#### Step 1 — check Samba sharing status

**What this does:** report the Samba service status and version. Read-only.

```bash
share samba.status
```

**What you should see:** Samba version lines, PID/username/session headings, and either active
sessions or `samba` not installed/not running when it is absent.

#### Step 2 — list the network helper methods

**What this does:** print the usage block of `snet` (its banner lists the available service
commands when run through help/completion). Read-only.

```bash
snet
```

**What you should see:** the `snet` usage header and examples (`snet v`, `snet init`).

## Changing sharing and services (root / disposable hosts only)

| Method | Parameters | What it does |
|---|---|---|
| `share.samba.install` | | install Samba (**⚠ installs packages**) |
| `share.samba.restart` | | restart Samba (**⚠ changes running service**) |
| `share.samba.config.edit` | | edit the Samba config in an editor (**⚠ writes config**) |
| `share.samba.service` | `<serviceCmd>` | run a service command for Samba (**⚠ changes state**) |
| `snet.service.install` / `snet.service.start` / `snet.service.stop` | | install/start/stop a network service (**⚠ changes host**) |
| `snet.install` / `snet.update` | | install/update helpers (**⚠ changes host**) |
| `snet.docker.service.status` | | report Docker service status (read-only) |

## Command reference

### share

| Method | Parameters | What it does |
|---|---|---|
| `share.samba.status` | | Samba status and version |
| `share.status` | | overall sharing status |
| `share.samba.service` | `<serviceCmd>` | service command passthrough |
| `share.samba.install` / `.restart` / `.config.edit` | | install / restart / configure Samba |

### snet

| Method | Parameters | What it does |
|---|---|---|
| `snet.service.status` | | service status helper |
| `snet.service.install` / `.start` / `.stop` | | manage a network service |
| `snet.docker.service.status` | | Docker service status |
| `snet.install` / `snet.update` | | install/update helpers |

Full references: [share.md](../../share.md), [snet.md](../../snet.md).

## Common mistakes

- Running `share samba.install` or `share samba.restart` on a machine where sharing must not be
  interrupted.
- Editing `/etc/samba/smb.conf` without checking `share samba.status` first.
- Using `snet.service.stop` without knowing what the service is: it changes the running host.
