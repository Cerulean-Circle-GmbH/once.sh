# setup — headless machine setup (install state 50)

`setup` (the script `su/setup` in the checkout, on `PATH` as `setup`) is what oosh install state 50
runs to turn a fresh host into a headless workstation: Docker, Node/nvm, VNC / Screen Sharing,
Samba file sharing, browser helpers and shell prerequisites.

It is a **provisioning** tool. Most actions install packages and change system services, so run it
only on a new or disposable machine.

## Guided steps

#### Step 1 — print the setup usage

**What this does:** print the list of setup actions and examples. Read-only.

```bash
setup
```

**What you should see:** a `Usage:` header naming the available methods (`all`, `chromium`,
`docker`, `headless`, `nodejs`, `npm`, `nvm`, `pacstall`, `samba.password`, `samba.support`,
`snapAppStore`, `vnc.password`) and examples such as `setup all`.

## Provisioning actions (disposable hosts only)

| Method | Parameters | What it does |
|---|---|---|
| `setup all` | | run the whole headless setup set (**⚠ installs packages, changes services**) |
| `setup headless` | | switch the host to headless operation (**⚠ changes desktop/remote services**) |
| `setup docker` | | install Docker prerequisites (**⚠ installs**) |
| `setup nodejs` / `setup npm` | | install Node.js / npm (**⚠ installs**) |
| `setup nvm` | | install nvm (**⚠ installs**) |
| `setup chromium` | | install Chromium (**⚠ installs**) |
| `setup snapAppStore` | | install the Snap app store (**⚠ installs**) |
| `setup pacstall` | | install Pacstall (**⚠ installs**) |
| `setup vnc.password` | `<user>` | set the VNC password for a user (**⚠ writes credentials**) |
| `setup samba.password` | `<user>` | set the Samba password for a user (**⚠ writes credentials**) |
| `setup samba.support` | | enable Samba file sharing support (**⚠ changes the host**) |

## How it fits

- Install state 50 (`headless.setup.started`) calls `sudo -i ~root/oosh/su/setup all`.
- On Linux the actions install packages and enable services; on macOS they use built-in services
  (Screen Sharing, File Sharing) via `setup headless` / `setup samba.support`.
- Passwords are supplied interactively by `setup vnc.password <user>` and
  `setup samba.password <user>`, not stored in arguments.

Full reference: [setup.md](../../setup.md).

## Common mistakes

- Running `setup all` on a shared host or a machine with an existing desktop setup.
- Forgetting sudo: package installs and system services require root (the installer runs it via
  `sudo -i`).
- Setting a VNC/Samba password with a plaintext argument: use the interactive `setup
  vnc.password <user>` / `setup samba.password <user>` commands.
