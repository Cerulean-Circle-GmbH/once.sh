# Method placement: `user` vs `ossh`

Which method belongs in which script, and why. This is a design reference, not
a migration ticket: it records the rule the code already follows, calls out the
places that break it, and gives a decision checklist for new methods.

**Status:** written 2026-12-07 against the `dev` tree. Line numbers drift; the
method names are the stable reference.

---

## 1. The rule the code already follows

```
init/oo          repair, install, update (orchestration)
   └── user      accounts, homes, inbound access, per-user provisioning
          └── ossh      outbound SSH: keys, config, identities, transport
                 └── os  platform facts (OS, service manager, package manager)

osshLayout      shared command: canonical ~/.ssh tree, roles, perms
```

Evidence in the sources:

- `user` sources `ossh` (`user:1927`) — **user is above ossh**.
- `ossh` sources only `this`, `ogit`, `line`, `os` (`ossh:4239-4243`). It must
  never source `user`, `oo` or `config`: that would be a cycle.
- When `ossh` needs something above it, it **runs a command**, never a
  function: `user authorized.keys.update` (`ossh:1709`),
  `user get basehome root` (`ossh:914`), `user ssh.init` (`ossh:1774`).
- `osshLayout` is not sourced by `ossh` either; it is run as a command
  (`ossh:1790`, and `ossh.rights.fix` at `ossh:1723`).

Two consequences drive every recommendation below:

1. **Upward calls are subprocesses.** They return only stdout + rc; `RESULT`,
   `RETURN_VALUE` and any shell state are lost. An upward call cannot be
   checked at load time, so a rename in the upper script fails only at run
   time.
2. **A primitive must live low.** If `ossh` needs a fact, put it in `os` (below
   both) rather than calling up into `user` for it.

## 2. Ownership charters

| Owner | Owns | Typical methods |
|---|---|---|
| **`ossh`** | **Outbound** SSH: client config, identities, key files, known_hosts, connections, remote transport, remote install/admin over SSH | `config.*`, `connection.*`, `id.*`, `key.push/pull/revoke`, `dir.*`, `known.hosts.*`, `tunnel`, `exec`, `cmd`, `pm.discover`, `prereqs.install`, `harden.*`, `install*`, `config.shared.*`, `folder.fix`, `rights.fix`, `status` |
| **`user`** | **The account**: create/delete/groups/password/home, **inbound** access (`authorized_keys`), per-account SSH provisioning, per-user oosh install, home backups | `create`, `delete`, `group.*`, `password.set`, `login`, `as`, `get`, `oosh.install`, `ssh.init`, `authorized.keys.update`, `ssh.identity.*`, `ssh.backup/restore/list` |
| **`osshLayout`** | The canonical `~/.ssh` tree, role keypairs and perms — shared by `user` and `ossh`, so neither sources the other | `build`, `perms.tighten`, `role.*`, `staged.*` |
| **`os`** | Platform facts both need | `os.check`, `os.commands.env`, service status, user-add commands |
| **`oo` / `init`** | Cross-script repair, install and update | `oo.user.init` (symlinks), `config init.*` wrappers, the install state machine |

The short version: **`ossh` decides how this machine talks to other machines;
`user` decides who this account is and who may log into it.**

### Do not "fix" these

`ossh.authorized.keys.update` (`ossh:1703`) is a thin wrapper that shells out to
`user authorized.keys.update`. It looks inverted (the lower script calling the
upper one), but the ownership is deliberate: `authorized_keys` is **inbound
account policy**, not transport. `test/test.ossh:3619-3624` locks that shape —
one rebuild, in `user`, with `private.user.authorized.keys.rebuild`.

Likewise `ossh.install` vs `user.oosh.install` is correct: remote host
provisioning vs local account provisioning. `ossh.install.user.remote` reaches
into user provisioning only because it runs on **another host**, where the local
`user` script is not available in-process.

## 3. Correct placements (keep)

**`ossh`** — transport and client state:

- config: `create`, `get`, `set`, `push`, `pull`, `delete`, `parse`, `field.get`,
  `show.last`, `save.last`, `shared.*`, `edit`, `list`
- connections: `connection.open/close/status`
- identities/keys: `id.create`, `id.create.fromKey`, `id.push`, `id.pull`,
  `key.push`, `key.pull`, `key.revoke`, `key.get.name`, `key.set.name`,
  `list.ids`, `publicId.get`
- remote transport: `dir.push/pull`, `ssh.parameter.get`, `url.get`,
  `server.*`, `known.hosts.remove`, `tunnel`, `exec`, `exec.tty`, `cmd`,
  `pm.discover`, `prereqs.install`, `login`, `list.open.ports`
- remote admin: `harden.*`, `install`, `install.continue/finish/log`,
  `install.user.remote`
- tree health: `folder.fix`, `folder.fix.check`, `rights.fix`, `status`,
  `isInstalled` (see §4 for the mutation caveat)

**`user`** — account and inbound access:

- accounts: `create`, `delete`, `list`, `list.all`, `login`, `as`, `get`, `id`
- groups/passwords: `group.*`, `password.set`
- per-account provisioning: `oosh.install`, `ssh.init`
- inbound access: `authorized.keys.update`
- identity selection: `ssh.identity.use`, `ssh.identity.current`
  (enumeration should delegate — see §4)
- home data: `ssh.backup`, `ssh.restore`, `ssh.backup.list`,
  `ssh.backup.legacy.*`

**`osshLayout`** — `build`, `perms.tighten`, `role.*`, `staged.*`.
**`os`** — everything read through `os.check`; `user.get` delegates there
(`user:532`), which is the pattern to follow.

## 4. Methods that are in the wrong place (or should change)

Ordered from safest to largest. "Risk" is about behaviour change, not the size
of the diff.

### 4.1 `private.user.get.sshDir` — duplicate helper

- **Now:** `user:313`; a second copy of `private.get.sshDir` (`ossh:2331`).
- **Should be:** deleted; `user` calls `private.get.sshDir`.
- **Why:** one resolution rule (`CURRENT_SSH_DIR` → `$HOME/.ssh`), two copies.
  Private functions from `ossh` are in scope in `user` because `user` sources
  it. The copies will drift.
- **Risk:** low (behaviour identical today).

### 4.2 `user.ssh.identity.list` — enumerate in `ossh`

- **Now:** `ls $RESULT/ids` (`user:1446`).
- **Should be:** `ossh.list.ids` (`ossh:793`).
- **Why:** the `ids/` layout is `ossh`'s. Selection stays in `user`
  (`ssh.identity.use` sets `CURRENT_SSH_DIR` in config — a user preference), but
  enumeration is ssh state.
- **Risk:** low. Keep `user.ssh.identity.current` and `use` where they are.

### 4.3 `ossh.isInstalled` — a predicate that mutates

- **Now:** `ossh:2702`. When `public_keys/` is missing it `mkdir`s and copies
  the keypair.
- **Should be:** read-only predicate. Repair belongs to `ossh.folder.fix`
  (`ossh:1727`) or `ossh.key.folders.create` (`ossh:1036`).
- **Why:** used by `init/once` (its two `ossh.isInstalled` checks) and
  `user.ssh.init` (`user:337`) as a "does it exist?" check. A hidden write makes the answer unreliable and
  duplicates the creation branch in `user.ssh.init`. If a caller wants healing,
  it should ask for it explicitly.
- **Risk:** medium — callers that rely on auto-heal must move to the explicit
  ensure path.

### 4.4 `private.ossh.user.homes.get` — account discovery in the wrong script

- **Now:** globs `$basehome/*` (`ossh:520`), plus a hand-added root home.
- **Should be:** `user list.all` + `user get home` (commands), or an `os`
  helper.
- **Why:** account discovery is `user`'s. Globbing the basehome reimplements it
  by directory convention and silently misses a user outside it. Used by
  `ossh.ssh.replicate` (`ossh:3377`) and the GitHub-copy cleanup.
- **Risk:** low, but watch performance on hosts with many homes.

### 4.5 `private.ossh.users.basehome` — an OS fact reached upwards

- **Now:** `user get basehome root` (`ossh:903`); the implementation lives in
  `user:604` (`private.user.basehome.system.get`).
- **Should be (optional):** an `os basehome.get` primitive, so `ossh` and
  `user` both call **down**. Keep `user get basehome` as the user-facing
  property.
- **Why:** home-base convention is a platform fact (`OS` / `$OOSH_USERS_BASEHOME`
  / macOS), not account data. Moving it down removes an upward subprocess from
  a hot path and removes the "inline copy on another host" workaround.
- **Tradeoff:** the current comment declares `user` the "ONE source". That is
  coherent; the cost is the upward call. Not a bug — a deliberate boundary that
  can be improved.
- **Risk:** low-medium (one script move, several call sites).

### 4.6 `user.ssh.init` writes the WODA Host blocks

- **Now:** heredocs for `WODA.test`, `WODA.dev.root`, `WODA.dev` with literal
  IPs/hostnames and `IdentityFile`s (`user:382-411`).
- **Should be:** `user ssh.init` keeps keypair creation and ordering; the blocks
  are written by `ossh.config.woda.ensure` (or `ossh.config.create` with a
  template).
- **Why:** the account-level intent ("this user needs ssh set up") is `user`;
  the exact client-config content is `ossh`. It also duplicates the
  `ossh.config.create` idempotency contract (append-if-missing per `Host`
  header).
- **Risk:** medium — output/name changes affect `test.ssh.config.woda` and
  `test.ssh.config.invariant`.

### 4.7 `ossh.key.folders.create` / `delete` — legacy repair

- **Now:** `ossh:1036` / `ossh:1054`. Create makes only the flat
  `public_keys/` + `private_key/`, then copies the detected key. Delete is
  `rm -rf public_keys private_key`.
- **Should be:** `create` folds into `ossh.folder.fix` (which also builds
  `ids/` and tightens perms); `delete` becomes an explicit `reset` or is
  retired.
- **Why:** it produces the pre-`ssh.<id>` layout, misses `ids/`, and its delete
  can destroy the only copy of a key. `folder.fix` is the canonical repair.
- **Risk:** medium — public names; keep them as aliases for one release if
  anything outside the tree calls them.

### 4.8 `ossh.status` — reports and mutates

- **Now:** `ossh:2654` installs `tree`/`openssh-server`, lists the tree, then
  checks (and restarts) sshd.
- **Should be:** `status` reports; `ossh.prereqs.install` / a new
  `ossh.service.ensure` mutates.
- **Why:** a status command that installs packages and restarts a daemon is
  surprising, needs privileges, and its rc means "service", not "status". The
  `key.folders.create` call was removed for exactly this reason.
- **Risk:** medium — install flows may rely on the side effects.

### 4.9 `ossh.ssh.replicate` — privileged cross-account copy

- **Now:** copies root's whole `~/.ssh` (private keys included) into every
  normal user (`ossh:3377`).
- **Should be:** the mechanism can stay in `ossh`, but the user list must come
  from `user` (§4.4) and the authorization from `oo`/`init`. It is an admin
  operation, not a casual ssh verb.
- **Risk:** low to move the discovery; the operation itself is inherently
  dangerous and already warns.

### 4.10 `ossh.harden.*`, `cmd`, `pm.discover`, `prereqs.install`

- **Now:** in `ossh`.
- **Should be:** keep while small. If the remote-admin surface grows, split a
  `harden`/remote-exec script. `pm.discover` ideally asks the remote `os`
  instead of reimplementing package-manager detection.
- **Why:** these are remote **administration**, not SSH state. `ossh` is simply
  the only script with a remote channel today.
- **Risk:** none now; a split is a larger refactor.

## 5. Why placement matters — failures seen in practice

All three are boundary bugs, not logic bugs.

1. **A rename broke a cross-script call silently.** `user.init` →
   `user.ssh.init` (`d760f433`). Three sites kept the old name:
   `ossh:1774` (`ossh folder.fix`), `ossh:1470`
   (`ossh.install.continue.local`), and `user:1161` (`user.oosh.install`,
   inside the `bash -c` string it runs as the target user) — all three now
   call `user ssh.init`. The dispatcher fell through to `/usr/sbin/init`
   (`source: /usr/sbin/init: cannot execute binary file`) and returned **0**, so
   `|| warn.log` never fired and no WODA blocks were written. Caught by
   `T-FOLDER-FIX-WRITES-WODA` (`test/test.ossh`).
2. **A cross-process function call is not a call.** `ossh.folder.fix` called
   `private.osshLayout.perms.tighten` directly while `ossh` does not source
   `osshLayout`: `command not found`, rc 127, every `folder.fix` red after doing
   its work.
3. **A helper copied instead of shared drifts.** `osshLayout` tightened only
   `ids/ssh.*`; `folder.fix.check` walks every dir. `folder.fix` said
   "canonical" while the check found six 775 dirs. Fixed in `osshLayout:121`.

The sweep `T-USER-SSH-INIT-NO-STALE-CALL` (`test/test.ossh`) is the guard:
it scans `user`, `ossh`, `init/once`, `config` and `oo` for the old name,
ignores comments and the dated history note, and must stay green. `user:1161`
is why it has to see inside quoted `bash -c` strings, not just command lines.

## 6. Decision rule for any new method

1. Does it open a connection, or read/write SSH **client** state (`config`,
   `ids/`, `public_keys/`, `known_hosts`, perms)? → **`ossh`**
2. Does it create/delete an account, provision its home/oosh, or decide **who
   may log in as it** (`authorized_keys`)? → **`user`**
3. Is it the canonical tree/roles/perms both need? → **`osshLayout`** (as a
   command)
4. Does it orchestrate several scripts or machines, or repair the install? →
   **`oo` / `init`**
5. Is it a platform fact both need (home base, service, package manager)? →
   **`os`** — put it low, call it down

Hard rules:

- **Never** call *up* from `ossh` for a **primitive**. Upward calls lose
  `RESULT`/`RETURN`, and cannot be rename-checked. Call up only for
  orchestration, with explicit arguments and a checked rc.
- When `ossh` genuinely needs a user-domain fact, **move the primitive down**
  (`os`) rather than adding another upward command.
- When a method must cross a script boundary, prefer **command + stdout + rc**,
  and never rely on a private function existing in the other process.

### Quick checks when you move or rename a method

```bash
# What exists on each side
./c2 function.completion ./user
./c2 function.completion ./ossh

# Cross-script callers, including the ones inside bash -c strings
grep -rn "user [a-z]" ossh init/once config oo user | grep -v '^[[:space:]]*#'
grep -rn "ossh [a-z]" user init/once config oo | grep -v '^[[:space:]]*#'

# Private helpers that another process will not see
grep -rn "private\.osshLayout\|private\.user\." ossh

# The relevant suites
./test.suite run ossh 1
./test.suite run osshLayout 1
./test.suite run user 1
```

A cross-script call is only safe when it is a **command** whose **rc is
checked**. A private function name typed in another script is never safe, even
when it works today because the script happens to be sourced.

## 7. Related

- [ossh](ossh.md), [user](user.md), [os](os.md) — method matrices
- [repair-toolkit](repair-toolkit.md) — `ossh rights.fix` / `folder.fix`
- [OOSH architecture](oosh-architecture.md) — boot and dispatch
- `test/test.ossh:3619` — the deliberate `authorized_keys` placement
- `test/test.ossh:1762` — `T-FOLDER-FIX-PERMS-RUNS` (permissions converge)
