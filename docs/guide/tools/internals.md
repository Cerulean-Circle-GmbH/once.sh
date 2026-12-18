# internals — framework and script-authoring helpers

These are the building blocks oosh's own scripts are written from. You do not need them to use the
tools in this guide; use this page when reading script source or writing a new method. Every
command still works from the shell and can be inspected with its own banner.

## Guided steps

#### Step 1 — see a helper's methods

**What this does:** print the usage table of `line`, the text-processing helper used across oosh
scripts. Read-only.

```bash
line
```

**What you should see:** a usage header and a method table with names such as `split`, `join`,
`find`, `filter`, `replace`, `quote`, `unquote`, `into`, `count`, `add` and `prepend`.

#### Step 2 — see the loop helper

**What this does:** print `loop`'s usage and commands. Read-only.

```bash
loop
```

**What you should see:** usage lines for `loop list` and its options (`:`, `command`, `item`).

## The helper tools

| Tool | What it is for | Reference |
|---|---|---|
| `this` | the framework kernel: sourcing/boot, method dispatch (`this.start`, `this.call`, `this.load`), `create.result`, anchors and validators, path helpers | [this.md](../../this.md) |
| `line` | line/text helpers: `split`, `join`, `find`, `filter`, `replace`, `quote`, `unquote`, `into`, `count`, `add`, `prepend`, `remove` | [line.md](../../line.md) |
| `loop` | iterate over a list and run a command per item (`loop list`) | [loop.md](../../loop.md) |
| `replace` | replace text in files/lines/words with rollback support | [replace.md](../../replace.md) |
| `check` | assertion/check primitives used in scripts (`check file`, `check directory`, `check function`, `check condition`, `check not`) | [check.md](../../check.md) |
| `debug` | breakpoints, traps, stack trace, step debugger support (`debug`/`private.debug.*`) | [debug.md](../../debug.md) |
| `map` | map/helper methods (no separate public completion surface) | [map.md](../../map.md) |
| `status` | the shell/environment discovery banner printed by `this.start` | [status.md](../../status.md) |
| `index` | create/link directory index helpers | [index.md](../../index.md) |
| `headless` | headless setup helper script used by provisioning | — |
| `mycmd` | the sample command class used to demonstrate method patterns — copy it when creating a new script | [mycmd.md](../../mycmd.md) |
| `otest` | test-authoring helper (`list`, `newTest`, `run`, `updateGolden`, `browser.open`, `deploy`) | [otest.md](../../otest.md) |
| `webitem` | `.webloc` bookmark helpers (`create`, `webloc2json`, `webloc2url`, `webloc2xml`) | [webitem.md](../../webitem.md) |
| `parameterTestScript` | completion/parameter test helper | [parameterTestScript.md](../../parameterTestScript.md) |
| `osshLayout` | internal SSH directory layout and ownership validator | [osshLayout.md](../../osshLayout.md) |
| `ng/2c` | legacy completion engine (the current one is `c2`) | — |

`claudeFlow` is documented in [claudeFlow.md](../../claudeFlow.md) but is not shipped on every
branch (the same check is shown in [agents](agents.md)).

## How the pieces fit

- A **script** is a class: its public functions are `script.method` and optional
  `script.method.completion.param` functions provide argument completion.
- A **method** signature comment above the function is the single source for help, the banner and
  completion.
- `this.start` dispatches from the command line; `this.call` resolves a method name and can load it
  from a script when needed; `line`/`loop`/`check` are the primitives scripts use inside methods.
- `config`, `ogit`, `ossh`, `odocker`, `user`, `oo` are ordinary scripts built on the same kernel;
  their chapters in this guide are the user-facing layer over these helpers.

## Common mistakes

- Using these helpers in an interactive shell for daily work: prefer the tool chapter that wraps
  them (`path`, `config`, `ogit`, …). The helpers are low-level.
- Sourcing a script without reading its `start`; some scripts source dependencies and dispatch on
  source.
- Treating `status` or `headless` as tools with their own command line: they are support scripts
  for other oosh code.
