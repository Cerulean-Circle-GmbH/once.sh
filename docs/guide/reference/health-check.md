# Is it broken?

Two different questions get confused:

- **Is the installation broken?** — the tool itself cannot run or has lost its config, links or branch.
- **Is a capability missing?** — the tool is fine, but there is no Docker, no `claude` CLI, no SSH host, or no network.

Only the first is a broken tool. This page gives a read-only check for each, plus how to tell whether a
Docker image is usable or broken.

## Check the installation

**What this does:** run the six core health checks. Every one is read-only.

```bash
command -v oo
env | grep '^OOSH_DIR=' || echo "OOSH_DIR NOT exported"
oo mode
oo user.check
config validate user
ogit layout.status
test.suite run c2 1
```

**What you should see:**

| Check | Healthy | Broken |
|---|---|---|
| `command -v oo` | a path under `~/oosh` | no output → shell hook or PATH |
| `env` `OOSH_DIR` | prints `OOSH_DIR=/home/you/oosh` | `OOSH_DIR NOT exported` → children cannot source oosh |
| `oo mode` | `Mode:`, `Path:`, `Base:`, branch line | error, empty mode, or a path that does not exist |
| `oo user.check` | last line starts with `OK:` | `FAIL:` or a missing variable/symlink report |
| `config validate user` | no output, exit 0 | a report naming a logic line in `user.env` |
| `ogit layout.status` | one line per folder, all the same shape | exit 1, or mixed `clone`/`worktree` |
| `test.suite run c2 1` | summary with `Failed: 0` | failures or a runner error |

If all seven pass, the installation is healthy. A later refusal is a prerequisite or a specific tool,
not a broken install. `Test Cases: 0` in the summary is normal for tests that assert directly; the
verdict is the `Failed` count and the exit code. See
[testing](../tools/testing.md#reading-the-summary).

### When many tests fail with `rc 127` or empty values

A suite run full of `rc 127`, empty host names, or "command not found" deep inside a test is usually
one environment problem: `OOSH_DIR` is set in the current shell but not **exported**, so every child
`bash -c` inherits an empty `OOSH_DIR` and runs `source /this`.

**What this does:** export the anchor for this shell and re-run one test. Read-only with respect to
files; it only fixes the environment the child processes see.

```bash
export OOSH_DIR="$HOME/oosh"
test.suite run config 1
```

**What you should see:** the same failures disappear; the summary reports `Failed: 0`. To make it
permanent, start a login shell or source `~/config/oosh.env` in the shell that runs the tests, and
check that your `.bashrc` loads the oosh environment.

## Check one tool

**What this does:** exercise the read-only entry point of each tool. None of these changes anything.

```bash
otmux sessions
ossh config.list >/dev/null; echo "ossh_rc=$?"
odocker workspace.get
platform list
promote status
hiveMind roles
```

**What you should see:** a session list (possibly empty), `ossh_rc=0`, a workspace path and usability
line, a platform table, the promotion state, and three role names.

- `otmux` fails → tmux missing or no session server; `otmux install` fixes the package.
- `ossh` fails → `~/.ssh` permissions or layout; `ossh rights.fix`.
- `odocker` fails → Docker missing, or your user cannot reach the socket.
- `platform list` fails → the checkout or `platform` script is damaged.
- `promote status` fails → checkout/pipeline state, not the tool.
- `hiveMind roles` fails → role files are missing from the checkout.

## Check a Docker image

A Docker image can be valid and still be broken **for oosh**: `odocker container.run` starts `bash`,
so an image without bash cannot be used by that method even though Docker runs it fine.

**What this does:** read the image's platform and default command. Read-only.

```bash
docker image inspect <image> --format '{{.Os}}/{{.Architecture}}'
docker image inspect <image> --format 'entrypoint={{.Config.Entrypoint}} cmd={{.Config.Cmd}}'
docker image ls --digests <image>
```

**What you should see:** a platform such as `linux/amd64`, the entrypoint and command (possibly
empty), and the image with its digest. A digest proves you are testing the image you think you are.

**What this does:** prove the image starts and has the shell oosh needs. Read-only (containers are
removed with `--rm`).

```bash
docker run --rm <image> echo image-ok
docker run --rm --entrypoint /bin/sh <image> -c 'echo sh-ok'
docker run --rm --entrypoint /bin/bash <image> -c 'echo bash-ok'
```

**What you should see:** `image-ok`, `sh-ok`, `bash-ok`. If only the last one fails, the image is
usable by Docker but not by `odocker container.run`.

### Reading the failure

| Message or exit code | Meaning | What to do |
|---|---|---|
| `no matching manifest for linux/amd64` | the image has no build for your platform | pick another tag/image, or use an emulated platform |
| `exec format error` | wrong CPU architecture | same as above |
| exit 126 | the entrypoint is not executable | inspect the entrypoint; override it with `--entrypoint` |
| exit 127 | the command or shell is not in the image | use an image with `/bin/sh` or `/bin/bash` |
| `permission denied` | the entrypoint/user cannot run the file | check the image's `USER` and file modes |
| exit 137 | the container was killed (often memory) | give it more memory or a smaller job |
| exit 139 | the process crashed (segfault) | rebuild the image; it is not an oosh problem |
| `docker: command not found` | Docker is not installed or not on PATH | install Docker; not an image problem |
| `permission denied /var/run/docker.sock` | your user cannot reach Docker | add the user to the Docker group |
| container exits immediately | the image's default command finished | normal for `hello-world`; use a long-running command |

### Use odocker's own view

**What this does:** list images and start the image the way oosh does, under a scratch name.

**What changes:** **⚠ destructive** — starts a container named `guide-image-check`; remove it
afterwards.

```bash
odocker image.list
odocker container.run <image> guide-image-check
# inside: echo bash-ok; exit
odocker container.remove guide-image-check
```

**What you should see:** the image table, a bash prompt inside the container, `bash-ok`, then the
container removed. A failure here after the `bash-ok` test above points at `odocker`, not the image.

## The short version

- **Broken install:** `oo user.check` fails or `oo mode` cannot name a real folder.
- **Broken config:** `config validate user` fails.
- **Broken checkout:** `oo mode` points at the wrong folder, or `ogit layout.status` reports a
  mixed layout.
- **Broken code/tests:** `test.suite core 1` fails.
- **Broken image for oosh:** the image starts but has no `/bin/bash`.
- **Everything else:** a missing prerequisite or a host setting, not a broken tool.

For fixes, continue to [Troubleshooting](troubleshooting.md).
