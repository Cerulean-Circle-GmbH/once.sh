# once.sh (oosh) – Project Status

Status of work done with Claude. How oosh works: see `README.md`, `docs/`.
Related status files: MIMS `claude.project.status.md` (CI, `donges/once` image), WODA.2023 `claude.project.status.md`.

## Status check 2026-12-01

### Branches

| Branch | Commit | Note |
|---|---|---|
| `main` | see `git log` | installed by the `donges/once` image builds in MIMS CI (`OOSH_BRANCH` defaults to `main`) |
| `dev` | see `git log` | fixes below are on both `main` and `dev` |

### Done

- [x] `oo` state 31: deploy the (public) `ids/ssh.developking` identity before the SSH clone of `once.sh` — fresh installs (e.g. Docker builds) no longer fail the clone with "no such identity" (`main` `d2d8b87`, `dev` `69f2c08`).
- [x] `init/once`: EAMD.ucp and 3rdPartyComponents are cloned from **GitHub** — `2cuGitHub` alias (`github.com:Cerulean-Circle-GmbH/…`), `github.com` scanned into `known_hosts` (`dev` `4879ef02`). Replaces the `ssh.bitbucket.org` / `2cuBitbucket` setup (`main` `4e4592c`, `dev` `881a558`), which had moved off `bitbucket.org` because that host refuses SSH. `oo`'s branch report links to GitHub as well.
- [x] `init/once`: EAMD.ucp branch no longer hardcoded — `ONCE_BRANCH` from the environment, default **`dev/WODA245`** (was hardcoded `dev/WODA245-v2` in `once.init` and in the dev/neom migration for old images). WODA.2023 `./up` passes `ONCE_BRANCH` into the container.

- [x] `init/once` → `once.su.npm.install`: Node.js 26 (NodeSource `setup_26.x`) instead of 16; an installed Node older than 26 is upgraded. (`donges/once` 0.20 also installs Node 26 in its Dockerfile, MIMS PR #87.)
- [x] EAMD.ucp: machine-local `/.once` removed from git in `dev/WODA245-v2`, `dev/WODA`, `test/WODA` and ignored (also in `dev/WODA245`) — commits prepared in TRON's clone, pushed by TRON.

### Open

- [ ] **Branch divergence in EAMD.ucp** (state of 2026-12-01): `test/WODA245` (WODA.test) is a merge of `dev/WODA245-v2`; `dev/WODA245` is from 2026-01-12 and has diverged (231 commits only there, 430 only on `-v2`). With the new default `dev/WODA245`, WODA.2023 runs older code than WODA.test until `-v2` is merged back into `dev/WODA245`.
- [ ] (until pushed) **EAMD.ucp `dev/WODA245-v2` contains a Mac-local `.once`** (commit `6219cf54e`, 2026-08-31) pointing to `/Users/Shared/Workspaces/2cuGitHub/Web4Branches/dev.WODA245-v2/…`; inside containers `once start/restart` fail ("sourcing .once failed"). Remove it from git and add `.once` to `.gitignore` in EAMD.ucp (GitHub). `dev/WODA245` does not contain it.
