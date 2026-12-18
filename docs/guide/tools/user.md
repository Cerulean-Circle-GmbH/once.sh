# user — accounts, groups and SSH identity

`user` manages local accounts, groups, passwords and the SSH identity layout on a host. Most
methods change the system and need root or sudo; the read-only ones are safe anywhere.

## Guided steps

#### Step 1 — see who you are and where your home is

**What this does:** print the current user, home directory and the `~/.ssh` layout summary.
Read-only.

```bash
user info
```

**What you should see:** `Current user: <name>`, `Home directory: <path>`, and a tree of `~/.ssh`
when that folder is laid out by oosh.

#### Step 2 — read one account's properties

**What this does:** `user id` shows your UID/GID and groups; `user get home <username>` prints one
property (`home`, `basehome`, `shell`, `info` or `name`) for an account. Read-only.

```bash
user id
user get home "$USER"
```

**What you should see:** `uid=… gid=… groups=…` and your home directory path.

#### Step 3 — list accounts and groups

**What this does:** list local user accounts (system accounts starting with `_` omitted) and local
groups. Read-only.

```bash
user list
user group.list
```

**What you should see:** one account name and one group name per line.

## Changing accounts and SSH (root / disposable hosts only)

| Method | Parameters | What it does |
|---|---|---|
| `user.create` | `<username> <?password> <?uid> <?gid>` | create a user with home and auto-install oosh (**⚠ destructive**) |
| `user.delete` | `<username>` | remove a user and their files; refuses root/self/unknown (**⚠ destructive**) |
| `user.password.set` | `<username> <password>` | set or reset a password (**⚠ destructive**) |
| `user.login` | `<userName>` | switch to a login shell as that user |
| `user.as` | `<username> <command...>` | run a command as that user |
| `user.oosh.install` | `<username> <?branch>` | install oosh for a local user (**⚠ destructive**) |
| `user.group.add` | `<groupName> <?toUsername>` | create a group if missing and add the user |
| `user.ssh.init` | | initialise the `~/.ssh` layout and WODA host aliases (**⚠ writes `~/.ssh`**) |
| `user.ssh.identity.use` | | select the active SSH identity (**⚠ writes config**) |
| `user.authorized.keys.update` | `<?sshDir>` | rebuild `authorized_keys` from `public_keys/` (**⚠ destructive**) |
| `user.ssh.backup` / `user.ssh.restore` | | back up / restore the SSH directory (**⚠ destructive**) |

Never run `user delete`, `user password.set` or `user oosh.install` against a real account unless
that account is a scratch account you created.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `user.info` | | current user and home |
| `user.id` | `<?options>` | uid/gid and groups |
| `user.list` / `user.list.all` | | accounts without / with system accounts |
| `user.get` | `<property> <username>` | one account property |
| `user.group.list` | | all groups |
| `user.group.check` | `<groupName>` | rc 0 when the group exists |
| `user.group.member.list` | `<groupName>` | members plus users whose primary group it is |
| `user.group.member.pending` | `<group> <?user>` | rc 0 when membership is in the database but not this process |
| `user.ssh.identity.current` | | active SSH identity path |
| `user.ssh.identity.list` | | available identities |
| `user.ssh.backup.list` | | SSH backups |
| `user.ssh.backup.legacy.status` / `.migrate` | | legacy SSH backup status / migration |

Full reference: [user.md](../../user.md).

## Common mistakes

- Running `user.delete` on root, yourself, or an unknown account: all three return rc 1 and change
  nothing, but never rely on that with a real account name.
- Editing `/etc/passwd` or `~/.ssh/authorized_keys` by hand: use `user.ssh.init` /
  `user.authorized.keys.update` so permissions and the key layout stay canonical.
- Expecting a newly added group to apply to the current shell immediately: use
  `user.group.member.pending` or log out and back in.
