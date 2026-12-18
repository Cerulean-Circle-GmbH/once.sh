# context — agent context files

`context` validates and manages the per-role agent context files (`session/agents/<role>.context.md`)
against the context schema, tracks their lifecycle (`active` → `saved`), and provides post-compact
recovery. It is for agent operators and script authors; it does not start agents.

## Guided steps

#### Step 1 — show the context schema

**What this does:** print the context file schema (required title, metadata lines and sections).
Read-only.

```bash
context schema
```

**What you should see:** `Agent Context File Schema (v1.0)`, the file location
`session/agents/<role>.context.md`, and the list of required metadata and sections.

#### Step 2 — validate all context files

**What this does:** validate every agent context file against the schema. Read-only.

```bash
context validate.all
```

**What you should see:** one pass/fail line per context file, or a message that no context files
exist when none have been created yet.

#### Step 3 — show lifecycle state

**What this does:** print the context lifecycle state machine for each role. Read-only.

```bash
context lifecycle.status
```

**What you should see:** lifecycle status per role, or
`No lifecycle machines found. Use: context lifecycle.init <role>` on a fresh host.

#### Step 4 — validate one file

**What this does:** validate a specific context file against the schema. Read-only.

```bash
context validate session/agents/oosh-expert.context.md
```

**What you should see:** a valid message, or a list of missing/incorrect fields with the file path.

## Changing lifecycle state

| Method | Parameters | What it does |
|---|---|---|
| `context.lifecycle.init` | `<role>` | create the lifecycle machine for a role (**⚠ writes state**) |
| `context.lifecycle.save` | `<role>` | validate the context file and move to `saved` (**⚠ changes state**) |
| `context.lifecycle.pre.compact` | | pre-compact check (uses `HIVEMIND_ROLE`) |
| `context.lifecycle.recover` | `<role>` | move back to `active` after compact (**⚠ changes state**) |
| `context.recover` | `<role>` | deterministic post-compact recovery output and checklist |

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `context.schema` | | print the schema |
| `context.validate` | `<file>` | validate one file |
| `context.validate.all` | | validate every agent context file |
| `context.lifecycle.init` | `<role>` | create the role lifecycle machine |
| `context.lifecycle.save` | `<role>` | validate and mark saved |
| `context.lifecycle.status` | `<?role>` | show lifecycle state |
| `context.lifecycle.pre.compact` | | pre-compact check |
| `context.lifecycle.recover` | `<role>` | recover after compact |
| `context.recover` | `<role>` | output context and recovery checklist |

Full references: [context.md](../../context.md), [context-schema.md](../../context-schema.md).

## Common mistakes

- Editing a context file to remove a required section: `context validate` will fail until all schema
  sections are present.
- Saving a role whose context file does not exist: `context lifecycle.save` validates first and
  refuses.
- Using `context recover` on a role with no context file: run `context lifecycle.status` first and
  initialise the role with `context lifecycle.init`.
