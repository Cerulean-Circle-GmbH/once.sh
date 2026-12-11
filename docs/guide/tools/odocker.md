# odocker — images, containers and workspaces

`odocker` wraps Docker with oosh names and adds workspaces. A **workspace** is a folder with a
Dockerfile; an **image** is its build result; a **container** is a running instance. Name scratch
objects and remove them when done.

## Guided steps

#### Step 1 — find the workspace root

**What this does:** report the Docker workspaces directory and whether it is usable. Read-only.

```bash
odocker workspace.get
```

**What you should see:** a path such as `.../DockerWorkspaces` and a usable/not-usable line.

#### Step 2 — list workspaces and images

**What this does:** list Dockerfile workspaces with build state, then list local images. Read-only.

```bash
odocker workspace.list
odocker image.list
```

**What you should see:** zero or more `<workspace> <built|not built>` lines, then Docker's image
table with repository, tag, size and ID.

#### Step 3 — list containers

**What this does:** list running containers and then every container, including stopped ones.
Read-only.

```bash
odocker container.list.running
odocker container.list.all
```

**What you should see:** Docker's container table, or an empty list.

#### Step 4 — start a scratch container

**What this does:** run an image attached and interactive under the name `guide-test`. The wrapper
runs `bash` inside the container, so the image must contain bash.

**What changes:** **⚠ destructive** — starts a container. Use a name you chose; never reuse someone
else's.

```bash
odocker container.run <image> guide-test
```

**What you should see:** a shell prompt inside the container. Run `echo hello` and then `exit`; exit
stops the container.

#### Step 5 — see and remove it

**What this does:** show the stopped container, then delete it.

**What changes:** **⚠ destructive** — `container.remove` deletes the container named `guide-test`.

```bash
odocker container.list.all
odocker container.remove guide-test
```

**What you should see:** a `guide-test` row with status `Exited`, then Docker's removal output; the
next list has no such row.

#### Step 6 — reset a scratch container

**What this does:** stop, remove, clear the SSH host key and start fresh. Use it only on a container
you created.

**What changes:** **⚠ destructive** — removes and recreates the container; state inside it is lost.

```bash
odocker container.reset <image> 0 no guide-test
```

**What you should see:** the old container removed, then a fresh one started with the same image.
The arguments are image, port/offset, withDocker, then the name.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `odocker workspace.get` | `<?path>` | report the workspace root and usability |
| `odocker workspace.list` | | list workspaces and build state |
| `odocker workspace.build` | `<workspace>` | build an image from a workspace Dockerfile |
| `odocker workspace.build.all` | | build every workspace that has a Dockerfile |
| `odocker image.list` | | list images |
| `odocker container.list.running` | | list running containers |
| `odocker container.list.all` | | list every container |
| `odocker container.run` | `<image> <?name> <?withDocker>` | run attached and interactive (**⚠ starts**) |
| `odocker container.run.sshd` | `<image> <?name> <?port> <?withDocker>` | run with SSH port mappings |
| `odocker container.exec` | `<container> <?shell>` | exec into a running container |
| `odocker container.stop` / `remove` | `<container>` | stop / delete a container (**⚠ destructive**) |
| `odocker container.reset` | `<image> <?port> <?withDocker> <?name>` | stop, remove, clear host key, start fresh |
| `odocker system.prune` | `<?force>` | remove unused data (**⚠ never on a shared host**) |

## Common mistakes

- The image has no `bash`: `container.run` fails; pick an image with bash or use
  `container.exec` with another shell. See [Is it broken?](../reference/health-check.md) for the
  image checks.
- `permission denied /var/run/docker.sock`: your user is not in the Docker group; see
  [odocker.md](../../odocker.md) § Docker Socket Permission Denied.
- Reusing a fixture name: `container.remove` deletes *that* container. Choose `guide-*` names.
- Running prune to "clean up": it removes everyone's unused objects. Never on a shared host.

Full reference: [odocker.md](../../odocker.md).
