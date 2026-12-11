# config — persisted settings

`config` reads and writes the environment files that survive a new shell. There are two tiers:
`user.env` is yours, `oosh.env` belongs to the checkout. Read before you write.

## Guided steps

#### Step 1 — find the files

**What this does:** list the config directory and its files. Read-only.

```bash
config discover
```

**What you should see:** the path (usually `~/config`) followed by `user.env`, `oosh.env`, `log.env`
and any add-ons.

#### Step 2 — read the user tier

**What this does:** print `user.env` and one value from it. Read-only.

```bash
config list user
config get CONFIG_PATH
```

**What you should see:** the exports in `user.env`, then `$HOME/config` (stored as written, not
expanded).

#### Step 3 — read the checkout tier

**What this does:** print `oosh.env`, the values that follow the checkout. Read-only.

```bash
config list oosh
```

**What you should see:** `OOSH_DIR`, `OOSH_OS`, `OOSH_PM`, the host name, and a line that sources the
session file.

#### Step 4 — write and remove a value in a sandbox

**What this does:** copy `user.env` to a temporary directory, point `config` at the copy, set a
value, read it back, and remove it. Your real config is untouched.

```bash
mkdir -p /tmp/oosh-sandbox/config
cp "$CONFIG_PATH/user.env" /tmp/oosh-sandbox/config/user.env
(
  export CONFIG_PATH=/tmp/oosh-sandbox/config
  export CONFIG=$CONFIG_PATH/user.env
  config set GUIDE_VALUE hello
  config get GUIDE_VALUE
  config unset GUIDE_VALUE
)
```

**What you should see:** `hello` from the `get`; `set` and `unset` are silent on success.

**Why it matters:** the sandbox is how you try a config change before making it permanent.

#### Step 5 — validate a file

**What this does:** prove an env file contains only data (exports, comments, blank lines). Read-only.

```bash
config validate user
```

**What you should see:** no output and exit code 0 when the file is valid; otherwise a report naming
the first logic line.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `config discover` | | list the config files and their locations |
| `config list` | `<name:$CONFIG>` | print one config file |
| `config get` | `<variable>` | print a stored value |
| `config set` | `<variable> <value>` | add or replace a value in the user tier (**⚠ writes**) |
| `config unset` | `<variable>` | remove a value (idempotent, **⚠ writes**) |
| `config save` | `<?name> <?ENV_PREFIX>` | write matching environment variables to a file |
| `config validate` | `<?name:user>` | verify a file is pure data |
| `config init.env` | | regenerate `user.env`, `oosh.env`, `log.env` |
| `config add` / `config delete` | `<name>` | add or remove a config file from `user.env` |

## Rules of thumb

- Prefer `config set` over editing `user.env` by hand; `config save` can rewrite the file.
- `user.env` wins over `oosh.env`; use the user tier for your overrides.
- Run `config validate user` after any manual edit.
- `config clean` reinitialises a clean config and removes add-ons; it is **⚠ destructive**.

Full reference: [config.md](../../config.md).
