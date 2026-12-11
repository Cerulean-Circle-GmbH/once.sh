# oosh / once.sh Wiki

Welcome to the documentation wiki for the oosh / once.sh project. This wiki provides a structured overview, foundational principles, and detailed documentation for users and developers.

## Entry Points

- [README.md](../README.md): Quickstart, installation, and high-level overview.
- [Outline](outline.md): Project structure, supported environments, installation methods, and directory map.
- [First Principles](first-principles.md): Philosophy, design choices, and foundational concepts.

## Getting Started
- See the [README.md](../README.md) for fast install instructions and supported environments.
- Explore the [Outline](outline.md) for a map of the project and its components.
- Read [First Principles](first-principles.md) to understand the core ideas and design philosophy.
- Read the [OOSH User Guide](guide/README.md) for a task-oriented walkthrough of the tools.

## Next Steps
- Detailed module and script documentation (coming soon)
- Advanced usage and troubleshooting guides
- Contribution and extension guidelines

## Core Tools

- [OOSH Quick Reference](oosh.md) - Framework basics and quick start guide
- [OOSH Architecture](oosh-architecture.md) - Complete technical reference
- [Log System Documentation](log.md) - Logging levels, live logging, debug breakpoints, and capture modes
- [Log Levels and Testing](log-levels-and-testing.md) - Diagnostic reference: log level 0-7 details, config.save pollution bug, set +x bug, debugging guide, and proposed fixes
- [Config System Documentation](config.md) - Environment configuration persistence and management
- [Debug System Documentation](debug.md) - Interactive step debugger, stack traces, and trap handlers
- [OO Framework Documentation](oo.md) - Script creation, version control, package management
- [State Machine Documentation](state.md) - Creating and managing state machines for multi-step workflows
- [Repair Toolkit](repair-toolkit.md) - The explicit repair primitives (`oo user.fix`,  `config init.*`, `ossh rights.fix` / `folder.fix`) and which symptom needs which
- [Test Suite](test-suite.md) - Writing and running tests with `test.suite`: core and platform categories, the post-install gate, the runner's guards
- [FAQ](faq.md) - Frequently asked questions
- [Troubleshooting](troubleshooting.md) - Symptoms and their fixes
- [Install bootstrap (init/oosh)](install-bootstrap.md) - The installer's clean-environment re-exec: what is carried, what is seeded, why

## Infrastructure Tools

- [SSH Management (ossh)](ossh.md) - SSH keys, configs, remote installation, ProxyJump multi-hop
- [Method placement (`user` vs `ossh`)](method-placement.md) - Which method belongs in which script: the one-way dependency, ownership charters, and the moves worth making
- [Docker Wrapper (odocker)](odocker.md) - Docker image/container management, workspace builds, container reset
- [Headless Setup (su/setup)](setup.md) - What install state 50 runs: Docker, Node.js via nvm, VNC / Screen Sharing, Samba / File Sharing
- [Git Wrapper (ogit)](ogit.md) - every git call in oosh; branch/remote/commit/tag/stash/trust nouns; worktree↔clone layout
- [Promotion Pipeline (promote)](promote.md) - Code promotion with gated tests (dev → testing → prod)
- [OS Detection (os)](os.md) - OS detection, os-release, services
- [Platform Testing (platform)](platform.md) - platform install tests (moved out of os 2026-10-22)
- [Supported Platforms](supported-platforms.md) - Platform matrix, tiers, and install requirements
- [Branching Strategy](branching.md) - Branch naming, promotion flow, feature/hotfix conventions

## Design docs & tickets

- `docs/plans/` - Ticket trackers and cards: **[board backlog 2026-09-15](plans/2026-09-15-board-backlog.md)** (start here — every open card, what it actually is, and what to do), [OOSH boot tickets](plans/2026-09-10-oosh-boot-tickets.md) (the board, working agreement, change log), [fixed system boot path (T9)](plans/2026-09-14-fixed-system-boot-path.md), [method-tooling repair](plans/2026-09-14-method-tooling-repair.md), [tests that cannot fail](plans/2026-09-14-tests-that-cannot-fail.md)
- `docs/puml/` - Diagrams. **[bootstrap.sequence.drawio](puml/bootstrap.sequence/bootstrap.sequence.drawio)** is the single source of truth for how oosh comes up — six lanes, from the GitHub one-liner to de-install — and the one to open in [diagrams.net](https://app.diagrams.net). The `.puml` and the `.svg`/`.eps` beside it are the superseded pre-`boot` version, kept for history and marked so in their header.
- `docs/superpowers/specs/` and `docs/superpowers/plans/` - Design specs and implementation plans from the superpowers workflow, e.g. the [clean-environment guarantee](superpowers/specs/2026-09-14-clean-environment-guarantee-design.md) and [recovery from a bare shell](superpowers/specs/2026-09-14-oosh-recovery-from-bare-shell-design.md)
- `docs/research/` - Reviews and forensics, e.g. the [T7 config/branch-variable research](research/2026-09-16-t7-config-branch-variables.md), [T8 PATH-ownership research](research/2026-09-16-t8-path-ownership.md) (delivered — the rule it argues for is now [config.md § The PATH line](config.md#the-path-line), enforced by `path validate`), [the `ssh.<user>.<host>.for.<host>` directory](research/2026-09-16-item6-ssh-backup-naming.md) (backlog item 6 — six defects behind one stray directory name), [`oo.mode.setup`](research/2026-09-16-item7-oo-mode-setup.md) (backlog item 7 — delivered; the layout — since the ogit plan a clone per branch folder — is documented at [oo.md § The clone layout](oo.md#the-clone-layout)) and the [boot-loader review](research/review-2026-09-09-boot-loader-pure-env-files.md) (superseded — the loader it reviews has been removed), plus the [log colour-formatting fix](research/2026-11-18-log-colour-formatting.md) (colours loaded by `log` itself, `BOLD_*` really bold)

## Migration

- [Env-file evolution](migration/env-files.md) - How `user.env` / `oosh.env` / `log.env` evolved from the `main` baseline to current `dev`, why the changes happened, and how to verify / regenerate a stale install.

## Agent Orchestration

- [HiveMind](hivemind.md) - Multi-agent orchestrator for distributed task execution
- `claudeFlow` - Claude Flow wrapper with hive-mind commands
- `claudeCode` - Claude Code session management and agent support
- `otmux` - Tmux wrapper for pane management

### Agent Roles (`.claude/agents/`)

All agent role definitions live in `.claude/agents/<role>/SKILL.md`:

| Role | Purpose |
|------|---------|
| `agent-teacher` | Train agents, delegate tasks, improve tools |
| `oosh-expert` | Framework architecture & development |
| `oosh-tester` | Testing & quality assurance |
| `scrum-master` | Continuous monitoring, permission approval |
| `product-owner` | OOSH principles quality guardian |
| `script-product-owner` | Per-script lifecycle guardian (template) |
| `developer` | Implementation capacity (template) |

Cursor reads these via symlinks at `.cursor/skills/` (DRY — single source of truth).

## Core Concepts

### Bash Completion System (c2)
The heart of the oosh/once.sh system is an advanced Bash completion engine, implemented in the `ng/c2` script. This system:
- Dynamically reads available scripts and their functions to provide context-aware completion.
- Parses method names, parameters, and default values directly from the code, ensuring completions are always up-to-date (DRY principle).
- Integrates standard file, directory, user, group, alias, and environment variable completions for a seamless shell experience.
- Supports custom completions for specific parameters and methods, and can fall back to standard Bash completions.
- Is designed to be modular and extensible, allowing new scripts and methods to be added without duplicating completion logic.

### How a shell starts
There is no loader script: a shell starts from **`~/config/user.env`**, which
`config save` writes as pure data (the `CONFIG_*` anchors, the PATH line,
`BASH_FILE`, then `. oosh.env` and `. log.env`; `log.env` chains the per-user
`log.session.env`). `.bashrc` sources it; a shell without `.bashrc` gets there
through `source ~/oosh/this`, and commands over ssh/`runuser`/`docker exec`
through `ossh.remote.prelude.get` — see **[config.md](config.md)** § The anchor
rule and § The PATH line.

### The "this" Boot Script
The `this` script is the bootstrapper and foundation of the environment:
- Sets up environment variables, logging, and debugging.
- Provides core utility functions for function existence checks, dynamic loading, and calling of script methods.
- Ensures that scripts and functions are loaded only once and are available for completion and execution.
- Manages the PATH and configuration sourcing, acting as the entry point for the modular script system.
- Embodies the DRY principle by centralizing logic for loading, calling, and managing scripts and their state.

For more details, see:
- [Outline](outline.md)
- [First Principles](first-principles.md)

## Command Creation System

Commands in oosh/once.sh are created using the `oo` script, which provides utilities for generating new scripts and methods:
- `oo.new <name>`: Creates a new script (command) from a template, with completion support.
- `oo.method.new <script.method>`: Adds a new method to an existing script, interactively updating the script with a method template.
- Templates for new scripts and methods are found in `templates/code/` (e.g., `newScript`, `newMethod`).
- Each new command is structured to support modular loading, completion, and usage documentation.

## Test System

Testing is managed by the `test.suite` system:
- Test scripts are generated using templates (e.g., `newScriptTest`) and placed in the `test/` directory.
- Each test script sources the command under test, the test suite, and sets up logging and environment.
- Tests are defined using `test.case` (to run a function and capture results) and `expect` (to assert return values and outputs).
- The test suite can run individual tests (`test.suite run <command>`) or all tests (`test.suite all`).
- Results are summarized, and success/failure is reported for each test case and the overall suite.

### Example: Creating and Testing a Command
1. `oo new mycmd` — creates `mycmd` script from template.
2. `oo method.new mycmd.hello` — adds a `hello` method to `mycmd`.
3. `oo.test.new mycmd` — creates `test/test.mycmd` from template.
4. Edit `test/test.mycmd` to add test cases for `mycmd` methods.
5. Run `test.suite run mycmd` or `test.suite all` to execute tests and see results.

For more details, see:
- [First Principles](first-principles.md)
- [Outline](outline.md)

## Test Suite Usage

The test suite is a core part of the oosh/once.sh development process. It ensures reliability, correctness, and safe refactoring. Here’s how it works:

### Structure
- All test scripts are located in the `test/` directory and named `test.<command>` (e.g., `test.mycmd`, `test.oosh`, `test.c2`).
- Each test script:
  - Sources `test.suite` for test utilities and result tracking.
  - Sets up the environment and logging level.
  - Defines test cases using `test.case` (to run a function/command) and `expect` (to assert results).
  - May use `expect.error` to check for expected failures.
  - Can source the command under test and other dependencies as needed.

### Running Tests
- To run a single test: `test.suite run <command>` (e.g., `test.suite run mycmd`)
- To run all tests: `test.suite all`
- Test results are summarized, showing the number of successful and expected cases, and reporting any failures.

### Example Test Script
```bash
source test.suite $*
log.init.colors
log.level $level

test.case - "direct call with parameter" \
  mycmd 3 f g 1 a b c
expect 0 "result not loaded" "$RESULT after a direct call"

# More test cases ...
```

### Best Practices
- Use `test.case` for each logical test scenario.
- Use `expect` to assert both return values and output.
- Use `expect.error` for negative tests (expected failures).
- Source the command under test and any required dependencies.
- Keep tests isolated and repeatable.

### Test Coverage
- The test suite covers a wide range of commands and scenarios, including core utilities, completion, file operations, and error handling.
- Example test scripts: `test.mycmd`, `test.check`, `test.c2`, `test.oosh`, `test.loop`, and many more.

For more details, see:
- [First Principles](first-principles.md)
- [Outline](outline.md)
