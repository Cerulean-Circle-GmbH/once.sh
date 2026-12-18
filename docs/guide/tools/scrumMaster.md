# scrumMaster — PDCA workflows and team metrics

`scrumMaster` runs a PDCA (Plan → Do → Check → Act) state machine and measures agent-team
performance: context health, token burn, velocity, velocity alerts and subscription quotas. It is
the workflow/tooling layer above agent sessions, not a daily oosh client command.

## Guided steps

#### Step 1 — show the current PDCA state

**What this does:** print the current state of the PDCA machine. Read-only.

```bash
scrumMaster pdca.state
```

**What you should see:** one state name such as `FINISHED`, `PLANNING`, `DOING` or `CHECKING`.

#### Step 2 — evaluate team health

**What this does:** run a quick health evaluation and print the computed metrics. Read-only.

```bash
scrumMaster health.evaluate
```

**What you should see:** `EVALUATE_RESULT=…`, burn-rate and alert lines, and an
`EVALUATE_TIMESTAMP=…` line.

#### Step 3 — read one agent's context health

**What this does:** print context health and token consumption for a named agent. Read-only.

```bash
scrumMaster context.read orchestrator
```

**What you should see:** context percentage, token usage and health details for that agent (or a
not-found message when no agent of that name is running).

## Driving a PDCA cycle (owns the workflow only)

| Method | Parameters | What it does |
|---|---|---|
| `scrumMaster.pdca.start` | `<?machine:PDCA> <?errorCount:0>` | create and start a PDCA machine (**⚠ changes workflow state**) |
| `scrumMaster.pdca.next` | `<?machine:PDCA>` | advance one PDCA state (**⚠ changes state**) |
| `scrumMaster.pdca.run` | `<?machine:PDCA> <?errorCount:0>` | run the cycle until finished or max iterations (**⚠ changes state**) |
| `scrumMaster.pdca.reset` | `<?machine:PDCA>` | reset the PDCA machine (**⚠ destructive**) |
| `scrumMaster.cycle` | `<?session> <?interval:0>` | one measure + sweep + unblock + reconcile cycle (**⚠ acts on agents**) |
| `scrumMaster.swipe` | | perform a swipe action |
| `scrumMaster.rewind.mark` / `.unmark` | | mark/unmark a rewind point |

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `scrumMaster.pdca.state` | `<?machine>` | current PDCA state |
| `scrumMaster.pdca.iteration` | `<?machine>` | current Check→Act iteration count |
| `scrumMaster.pdca.errors` | `<?machine> <?count>` | get/set the Check error count |
| `scrumMaster.health.evaluate` / `.health.check` | | quick / full health check |
| `scrumMaster.context.read` | `<agent> <?session>` | context health for one agent |
| `scrumMaster.metrics.collect` | `<?session>` | collect KPIs for all agents |
| `scrumMaster.pane.capture` / `.pane.measure` | `<agent> <?session>` | capture/measure one agent pane |
| `scrumMaster.team.capture` / `.team.measure` | | capture/measure the whole team |
| `scrumMaster.dashboard` | `<?session>` | write `session/dashboard.md` |
| `scrumMaster.velocity.*` | | velocity history, rate, target, alerts and checks |
| `scrumMaster.subscription.*` | | subscription usage scanning and status |
| `scrumMaster.rewind.list` | | list rewind points |
| `scrumMaster.speed.check` / `scrumMaster.pulse` | | speed/health pulses |

Full reference: [scrumMaster.md](../../scrumMaster.md).

## Common mistakes

- Running `pdca.run` or `cycle` on a team you do not own: they drive agents and change tracked
  workflow state.
- Treating `pdca.state` as a status of the shell: it is the PDCA workflow machine
  (`$CONFIG_PATH/stateMachines/PDCA.states.env`), independent of the `state` command.
- Reading stale metrics after agents stopped: run `health.evaluate` or `metrics.collect` again.
