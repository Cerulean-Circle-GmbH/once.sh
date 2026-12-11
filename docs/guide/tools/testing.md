# testing — test.suite, platform and promote

Three different questions:

- **`test.suite`** — do the scripts behave? Runs local tests.
- **`platform`** — does oosh install on each supported platform? Builds containers and runs the
  install.
- **`promote`** — where is the release pipeline, and what does the next gate require?

## Guided steps

#### Step 1 — discover the tests

**What this does:** list the test names the runner can execute. Read-only.

```bash
test.suite discover
```

**What you should see:** one test name per line, including `c2`, `config`, `log`, `ogit`, and the
other test files under `test/`.

#### Step 2 — run one test

**What this does:** run the `c2` test at log level 1 (errors and results only). It executes local
assertions; no network.

```bash
test.suite run c2 1
```

**What you should see:** `PASS`/`FAIL` lines and a summary with test-case, assertion and failure
counts. Exit code 0 means every assertion passed.

### Reading the summary

| Field | Meaning |
|---|---|
| **Test Cases** | how many `test.case` blocks ran; `0` is normal for a test that asserts directly |
| **Assertions** | how many `expect.pass` / `expect.fail` checks ran |
| **Passed / Failed** | assertion counts; the suite exits non-zero when **Failed** is not 0 |

`Test Cases: 0` with a non-zero `Assertions` count does **not** mean nothing ran. Some tests (the
guide's own drift check, for example) call `expect` directly without wrapping each check in
`test.case`. The verdict is the **Failed** count and the exit code.

When a test fails: read the first `✗ FAIL` line, re-run that one test at level 5
(`test.suite run <test> 5`) for detail, and fix the first failure before looking at later ones.

#### Step 3 — run the whole core suite

**What this does:** run every test in the core category. This is the pre-promotion gate and can take
several minutes.

```bash
test.suite core 1
```

**What you should see:** the same summary shape, aggregated over the core tests. Stop and read the
first failure before running anything else.

#### Step 4 — list the platforms

**What this does:** list the platforms oosh can test, with tier and image information. Read-only.

```bash
platform list
```

**What you should see:** one line per platform, including tier (`must-pass` or optional) and the
Docker workspace/image used.

#### Step 5 — test one platform

**What this does:** build a container for the platform, install oosh on it, and run the install
tests as four users.

**What changes:** **⚠ destructive** — creates and removes a Docker container; it does not touch your
host install. It can take 10–30 minutes.

```bash
platform test <platform>
```

**What you should see:** container build output, install progress, then a pass/fail summary for the
platform. Add `terminal` as the second argument to drop into the container before cleanup.

#### Step 6 — read the promotion state

**What this does:** show the pipeline state machine position, the branch diffs, and the promotion
history. Read-only.

```bash
promote status
promote report
```

**What you should see:** `Promoting to:`, a numbered `Current state:`, branch status lines, then the
testing and prod tags with dates.

#### Step 7 — understand the gates (do not run)

**In short:** two write commands perform promotion. Do not execute them unless you are releasing.

- `promote dev.to.testing` promotes dev to testing, gated by **core** tests.
- `promote testing.to.prod` promotes testing to prod, gated by **platform** tests.
- `oo stage <stage>` is the short form.
- Both are resumable: a failure at state N resumes at N on the next run.

**What changes:** **⚠ destructive** — these commands change shared branches. Use `promote status`
for a read-only answer.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `test.suite discover` | | list tests |
| `test.suite run` | `<test> <?logLevel:1>` | run one test |
| `test.suite core` | `<?logLevel:1>` | run the core suite |
| `test.suite all` | `<?logLevel:1>` | run every test |
| `platform list` | | list platforms and tiers |
| `platform test` | `<platform> <?terminal> <?notests>` | install and test one platform |
| `platform test.all` | | test every must-pass platform |
| `platform parse.check` | `<?platform> <?dir>` | `bash -n` every tracked shell file |
| `promote status` | | pipeline state and branch diffs |
| `promote report` | | promotion history from tags |
| `promote dev.to.testing` | `<?reset>` | promote dev to testing (**⚠ writes**) |
| `promote testing.to.prod` | `<?reset>` | promote testing to prod (**⚠ writes**) |
| `oo stage` | `<stage> <?reset>` | short form of the promotion commands (**⚠ writes**) |

## Reading a failure

1. Note the failing test or state number.
2. Re-run that one test at level 5 (`test.suite run <test> 5`) for detail.
3. For a promotion, fix the state the run names and re-run; it resumes there.
4. Do not skip a gate with `notests` to "get past" a failure; that is for a change already tested
   elsewhere.

Full references: [test-suite.md](../../test-suite.md), [platform.md](../../platform.md),
[promote.md](../../promote.md).
