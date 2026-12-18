# os and osx — operating system and macOS helpers

`os` detects the running operating system, reports host details and switches system services.
`osx` collects macOS-only helpers: Finder aliases, Homebrew/bash checks, Spotlight and Time Machine.

## Guided steps

#### Step 1 — show OS details

**What this does:** print a summary of this machine: shell level, script, directory, hostname, CPU
type, OS family, distribution name and version. Read-only.

```bash
os info
```

**What you should see:** a labelled block with `hostname:`, `type:`, `OS:` and `Name:` lines.

#### Step 2 — check whether you are in a container

**What this does:** report `inside a container (docker)`, `inside a container (podman)` or
`not a container`; rc 0 inside, rc 1 outside. Read-only.

```bash
os container.is; echo "container_rc=$?"
```

**What you should see:** the message and the exit code (`container_rc=1` on a normal host).

#### Step 3 — detect the OS into the environment

**What this does:** when `OOSH_OS` is empty, set it from the OS family getter. It only fills an
empty value.

```bash
os check.env
```

**What you should see:** no output on success; `echo "$OOSH_OS"` prints the family (for example
`linux-gnu` or `darwin`).

## Changing services (root / disposable hosts only)

| Method | Parameters | What it does |
|---|---|---|
| `os.service.on` | `<service>` | start a service now and at boot (**⚠ changes the host**) |
| `os.service.off` | `<service>` | stop a service now and at boot (**⚠ changes the host**) |

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `os.info` | `<?verbose>` | host and OS summary; add a value for more detail |
| `os.container.is` | `<?root>` | container detection |
| `os.check.env` | | fill an empty `OOSH_OS` |
| `os.check` | `<method>` | true when an OS was detected |
| `os.service.on` / `os.service.off` | `<service>` | switch a system service |
| `os.platform.list` / `os.platform.test*` | | moved to `platform` (see [testing](testing.md)) |

### macOS helpers (`osx`)

`osx` is macOS-only. Its methods include:

| Method | Parameters | What it does |
|---|---|---|
| `osx.alias.show.target` | `<alias>` | print an alias's target |
| `osx.alias.create` | `<path> <file>` | create a Finder alias |
| `osx.alias.to.link` | `<alias>` | convert an alias to a symbolic link |
| `osx.alias.find.all` | | find all aliases |
| `osx.file.metadata.list` | | list file metadata |
| `osx.brew.fix` | | check/fix Homebrew paths |
| `osx.install.homebrew` / `osx.install.bash5` | | install Homebrew / bash 5 |
| `osx.spotlight` | | Spotlight helpers (completion by name/size/kind) |
| `osx.timemachine.list` / `osx.timemachine.settings` | | Time Machine status and settings |

Full references: [os.md](../../os.md), [osx.md](../../osx.md).

## Common mistakes

- Running `osx` on Linux: every method is macOS-specific and will fail.
- Assuming `os check.env` overwrites `OOSH_OS`: it only fills an empty value.
- Running `os service.on/off` on a host you do not own: it changes boot configuration.
