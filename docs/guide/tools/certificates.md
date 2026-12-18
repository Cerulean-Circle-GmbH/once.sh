# certificates — ONCE certificate scenarios

`certificates` works with ONCE's certbot scenarios: it selects a scenario, lists them and reports
status. It is part of server provisioning with ONCE, not daily oosh client work.

## Guided steps

#### Step 1 — show the certificates usage

**What this does:** print the available `certificates` methods and examples. Read-only.

```bash
certificates
```

**What you should see:** a usage table with `once.get.certbot.path`, `once.scenario.list`,
`once.scenario.select` and `status`.

#### Step 2 — show the certificate environment

**What this does:** print the exported environment for the current certificates/ONCE session.
Read-only.

```bash
certificates status
```

**What you should see:** the current environment variables (one `NAME=value` per line), including
the ONCE certbot paths when a scenario is active.

#### Step 3 — list ONCE scenarios

**What this does:** list the certificate scenarios available from ONCE. Read-only (when called
without the select parameter).

```bash
certificates once.scenario.list
```

**What you should see:** the scenario names from the ONCE scenario map (or a scenario-not-found
warning when ONCE is not installed on this host — that is a prerequisite, not a bug).

## Changing the certificate scenario

| Method | Parameters | What it does |
|---|---|---|
| `certificates.once.scenario.select` | `<?scenario> <?log>` | select a certbot scenario for ONCE (**⚠ changes active scenario**) |
| `certificates.once.get.certbot.path` | | resolve the certbot path for the selected scenario |

Run these only inside an ONCE server deployment where you own the certificate configuration.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `certificates.status` | | print the current environment |
| `certificates.once.scenario.list` | `<?scenario> <?load>` | list scenarios |
| `certificates.once.scenario.select` | `<?scenario> <?log>` | select a scenario |
| `certificates.once.get.certbot.path` | | print the certbot path |

Related: [once](once.md) for the ONCE server state machine, [setup](setup.md) for host setup.

Full reference: [certificates.md](../../certificates.md).

## Common mistakes

- Running `certificates once.scenario.list` on a machine without ONCE installed: the scenario map
  does not exist, so you get a path error. Use it only on the ONCE server.
- Selecting a scenario on a production server without reading its certbot configuration first.
- Treating a certificate change as instant: certbot/nginx reloads are handled by the ONCE
  provisioning flow, not by `certificates` alone.
