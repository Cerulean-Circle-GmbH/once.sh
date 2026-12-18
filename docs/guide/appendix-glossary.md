# Glossary

| Term | Meaning |
|---|---|
| **oosh** | the object-oriented shell environment that installs the tools in this guide |
| **script / class** | one executable file such as `otmux` or `ogit`; its public functions are methods |
| **method** | `script.object.verb`, called as `script object verb` |
| **private method** | a helper named `private.*`; not part of the public surface |
| **`$OOSH_DIR`** | where oosh is installed; the active branch folder |
| **base** | the folder that holds one branch folder per branch |
| **mode** | the branch folder new shells use (`dev`, `testing`, `prod`, …) |
| **checkout** | a branch cloned into its own folder under the base |
| **branch folder** | a clone or worktree for one branch |
| **worktree / clone** | two shapes of branch folder; `ogit layout.status` names each |
| **`$CONFIG_PATH`** | the config directory, usually `~/config` |
| **user tier** | `user.env`, your overrides |
| **shared tier** | config and permissions shared by users of the host |
| **Host block** | one `Host <name>` section in `~/.ssh/config` |
| **ProxyJump** | a bastion host SSH hops through to reach the target |
| **workspace** | a folder with a Dockerfile, managed by `odocker` |
| **image / container** | a built image, and a running instance of it |
| **session / window / pane** | tmux objects; `otmux` creates and drives them |
| **role** | a releasable agent definition under `.claude/agents/` |
| **agent** | a real Claude Code process managed by `hiveMind` |
| **test.suite** | the local test runner |
| **platform test** | an install test inside a Docker container for one platform |
| **promotion gate** | the checks a branch must pass before the next stage |
| **state machine** | a numbered set of states and transitions in `$CONFIG_PATH/stateMachines/` |
| **`~/paths`** | the user's saved PATH list, one directory per line, managed by `path` |
| **core tests** | fixture-based tests that run on any machine |
| **platform tests** | install tests on each supported platform |
| **`RESULT` / `RETURN_VALUE`** | the last message and exit code a method leaves behind |
| **log level** | how much a tool prints: 1 errors, 3 normal, 5 debug |
| **drift** | docs or generated matrices that no longer match the branch |
