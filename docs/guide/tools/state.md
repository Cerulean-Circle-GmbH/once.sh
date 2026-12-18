# state — state machines

`state` reads and drives **state machines**: named sets of numbered states stored in
`$CONFIG_PATH/stateMachines/<machine>.states.env`. A state whose value is a number is a
transition to that state ID. The active machine name is kept in
`$CONFIG_PATH/current.state.machine.env`. oosh's own install and promotion workflows are state
machines, and you can inspect them or create your own.

## Guided steps

#### Step 1 — list the available machines

**What this does:** print the name of every `<machine>.states.env` in `$CONFIG_PATH/stateMachines`,
one per line. Read-only.

```bash
state machine.list
```

**What you should see:** the machine names present on this host, for example:

```
PDCA
PROMOTE
SETUP_SERVER
```

**Why it matters:** the names are the argument to every other `state` command.

#### Step 2 — check that a machine exists

**What this does:** exit 0 when `<machine>.states.env` exists, 1 when it does not. Read-only.

```bash
state machine.exists PDCA; echo "exists_rc=$?"
state machine.exists NO_SUCH_MACHINE; echo "missing_rc=$?"
```

**What you should see:** no output from the check itself; `exists_rc=0` and `missing_rc=1`.

#### Step 3 — read a machine's declaration

**What this does:** source the machine file and print its state array, current state ID and custom
script. Read-only.

```bash
state machine.declaration PDCA
```

**What you should see:** a `declare -ax PDCA_STATES=(...)` block with `[id]="name"` and transition
entries, followed by `PDCA_STATE_ID=<n>` and `PDCA_CUSTOM_SCRIPT=<script>`. The IDs and names
depend on the machine.

#### Step 4 — read the current state by name and ID

**What this does:** print the machine's current state name, then its numeric state ID. Read-only.

```bash
state name PDCA
state id PDCA
```

**What you should see:** the name of the state `PDCA_STATE_ID` points at (for example `checking`)
and the same ID as a number.

#### Step 5 — list a machine's states

**What this does:** print the state list and the current state for one machine. Read-only.

```bash
state list PDCA
```

**What you should see:** the states after the current one, ending with a line such as
`PDCA_STATES has 13 states (and 3 transition states)`.

#### Step 6 — select the current machine

**What this does:** set `<machine>` as the current machine for commands that omit the machine
argument (`state next`, `state list` without a name, …).

**What changes:** **⚠ destructive** — rewrites `$CONFIG_PATH/current.state.machine.env` to point at
`<machine>`. It changes the active machine pointer, not the workflow's state.

```bash
state of PDCA
state current
```

**What you should see:** `state of PDCA` prints the selected machine and its current state;
`state current` prints the contents of the current-machine cache file.

## Changing states (only when you own the workflow)

These commands mutate a machine. Do not run them on `PROMOTE`, `SETUP_SERVER`, or a machine a
workflow is using.

| Method | Parameters | What it does |
|---|---|---|
| `state.next` | `<?machine> <state>` | advance the machine to its next state |
| `state.stage` | `<?machine> <state>` | move to a named state |
| `state.set` | `<?machine> <state>` | set the current state ID directly |
| `state.add` | `<?machine> <newStateName> <print>` | add a state (machine must be in `setup`) |
| `state.rename` | `<?machine> <allStates> <newStateName> <print>` | rename a state |
| `state.machine.create` | `<machine> <?script>` | create a new machine |
| `state.machine.init` | `<machine> <?script>` | initialise an existing machine |
| `state.machine.delete` | `<machine>` | delete a machine **without warning** |
| `state.check` | `<?machine> <allStates> <?script>` | validate whether a state may be set |
| `state.find` | `<?machine> <allStates> <alwaysReturnId>` | return the state ID for a name |

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `state.machine.list` | `<?nameFilter>` | list machine names (prefix filter) |
| `state.machine.exists` | `<machine>` | rc 0 when the machine exists |
| `state.machine.declaration` | `<?machine>` | print the state array and metadata |
| `state.machine.start` | `<?machine> <script>` | check whether the machine can start |
| `state.machine.edit` | `<machine>` | edit the machine file |
| `state.list` | `<?machine> <listOption:all>` | list states |
| `state.name` | `<?machine>` | print the current state name |
| `state.id` | `<?machine>` | print the current state ID |
| `state.of` | `<machine> <?method>` | select the current machine, or return its state ID |
| `state.current` | `<print>` | load the current-state cache |
| `state usage` | | print the usage block |

Full reference: [state.md](../../state.md).

## Common mistakes

- **`state list` shows a machine you did not pick.** It uses the current-machine cache; select your
  machine explicitly with `state of <machine>` or pass the name (`state list PDCA`).
- **Running `state next` on a workflow you do not own.** It advances real install/promotion state;
  treat it like running the workflow itself.
- **`state machine.delete` has no confirmation.** Back up the `.states.env` file first if its
  history matters.
- **A state name is not an ID.** Commands that take `<state>` accept the state, while `state of`
  returns the numeric ID.
- **Editing a machine file by hand.** Use `state add` / `state rename` while the machine is in
  `setup`; a malformed array breaks every command for that machine.
