# ossh — SSH without the guesswork

`ossh` owns the SSH layout: Host blocks in `~/.ssh/config`, keys under `~/.ssh`, and
`authorized_keys` rebuilt from the public keys. Use it to inspect a host, run one command remotely,
create a config (including ProxyJump), and repair permissions.

## Guided steps

#### Step 1 — list your hosts

**What this does:** print the SSH config, block by block. Read-only.

```bash
ossh config.list
```

**What you should see:** zero or more blocks starting with `Host <name>`, each followed by
`User`, `HostName`, `Port`, `IdentityFile` and any options.

#### Step 2 — turn a repo URL into a config

**What this does:** parse an SCP-style URL into user, host, port and a suggested identity. Read-only.

```bash
ossh config.parse.url "git@github.com:Cerulean-Circle-GmbH/once.sh.git"
```

**What you should see:** a block with `User git`, `Port 22`, `HostName github.com`, and an
`IdentityFile` line.

#### Step 3 — read one host and one field

**What this does:** print the Host block named `<host>` and only its hostname. Read-only.

```bash
ossh config.get <host>
ossh config.field.get <host> hostName
```

**What you should see:** the whole block, then the hostname. Field names are case-sensitive
(`hostName`, not `HostName`).

#### Step 4 — check a connection and the key name

**What this does:** report whether a persistent connection is open, and compute the conventional key
name for this user and host. Read-only.

```bash
ossh connection.status <host>
ossh key.get.name
```

**What you should see:** `open` or `closed`, then a dotted name such as
`alice.laptop.example`. A `config.save` notice can precede the name.

#### Step 5 — run one remote command

**What this does:** execute a command on a configured host over SSH.

**What changes:** **⚠ destructive** — the command runs on the remote machine. Use a read-only
command until you trust the host.

```bash
ossh exec <host> "uptime"
```

**What you should see:** the remote uptime line and a zero exit code.

#### Step 6 — create and delete a scratch host (disposable host only)

**What this does:** add a Host block, read it back, then remove it.

**What changes:** **⚠ destructive** — writes and then edits `~/.ssh/config`. Run it only on a
throwaway host or after backing up the file.

```bash
cp ~/.ssh/config /tmp/ssh.config.bak
ossh config.create guide-test user@127.0.0.1:22
ossh config.get guide-test
ossh config.delete guide-test
```

**What you should see:** the new block from `config.get`, then no block for `guide-test` after the
delete. Restore with `cp /tmp/ssh.config.bak ~/.ssh/config` if needed.

#### Step 7 — add a ProxyJump

**What this does:** describe a host reachable through a bastion, in one config line.

```bash
ossh config.create myvm admin@192.168.64.5 proxyJump macstudio
```

**What you should see:** a Host block for `myvm` with `ProxyJump macstudio`; connecting to `myvm`
hops through `macstudio`.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `ossh config.list` | `<?file>` | print the SSH config |
| `ossh config.get` | `<host> <?file> <?sshDir>` | print one Host block |
| `ossh config.field.get` | `<host> <field>` | read one field (`user`, `port`, `hostName`, `identityFile`, `proxyJump`) |
| `ossh config.parse.url` | `<url> <?method>` | parse a URL into config values |
| `ossh config.create` | `<?name> <?url> <?id> <?identitiesOnly> <?proxyJump>` | create a Host block (**⚠ writes**) |
| `ossh config.delete` | `<host> <?file>` | remove a Host block (**⚠ writes**) |
| `ossh config.push` / `ossh config.pull` | `<host> <?name>` | copy a Host block to or from a remote |
| `ossh connection.status` | `<host>` | `open` or `closed` |
| `ossh exec` | `<host> <command>` | run a command remotely |
| `ossh key.get.name` | | compute the conventional key name |
| `ossh key.push` | `<host> <?keyName>` | authorise your key on a host (**⚠ writes remotely**) |
| `ossh rights.fix` | `<?sshDir>` | canonical permissions on `~/.ssh` |
| `ossh folder.fix` | `<?email> <?sshDir> <?mode>` | converge the `~/.ssh` layout |

## Common mistakes

- `Bad owner or permissions on ~/.ssh/config`: run `ossh rights.fix`.
- Using `HostName` as the field: it is `hostName`.
- Deleting a Host block you still need: back up `~/.ssh/config` first; `config.delete` is immediate.
- Running `key.push` on a host you do not own: it changes that host's `authorized_keys`.

Full reference: [ossh.md](../../ossh.md).
