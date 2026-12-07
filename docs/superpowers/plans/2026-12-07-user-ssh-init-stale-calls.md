# Fix the stale `user init` calls — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the two remaining `user init` calls with `user ssh.init`, so `ossh install.continue.local` and `user.oosh.install` write the WODA blocks again, and add a sweep that stops the removed name from coming back.

**Architecture:** `user.init` was renamed to `user ssh.init` in `d760f433` (2026-11-18). An unknown `user init` is not a load-time error: `this.call` reads `init` as a script name, `command -v init` finds `/usr/sbin/init`, and the call returns 0 after failing to source a binary. The `|| warn.log` therefore never fires. Fix the two call sites and their surrounding prose, add a static sweep over the five scripts that may call `user`, and verify the WODA blocks in a throwaway `HOME`.

**Tech Stack:** bash / OOSH 4 (`this` dispatcher), `test.suite`, `git`.

**Out of scope:** the placement changes in `docs/method-placement.md` §4 (read-only `ossh.isInstalled`, basehome into `os`, WODA blocks into `ossh.config`, retiring `key.folders.*`). One plan, one purpose.

**Current state:**
- `7ce6b6f4` fixed the third site (`ossh folder.fix`) and added `T-FOLDER-FIX-PERMS-RUNS`.
- `ffb0bb2b` added `docs/method-placement.md`, whose §5 still says these two sites are unfixed.
- `test.ossh` is green at **158 / 158**; the new guard adds one assertion.
- `init/once` already calls `user ssh.init` and is being edited outside this plan. **Do not edit it**; the sweep only reads it.

---

## File structure

| File | Change |
|---|---|
| `test/test.ossh` | add `T-USER-SSH-INIT-NO-STALE-CALL` after `T-OSSH-RENAMES-OBJECT-VERB` (~line 3640) |
| `ossh` | `ossh.install.continue.local`: call at `1470`, message at `1468`, comments at `1448`, `1493`, `1822`, `3791` |
| `user` | `user.oosh.install`: call at `1161`, message at `1162`, comments at `357`, `1076`, `1111`, `1117`, `1133`, `1138` |
| `docs/method-placement.md` | §5: mark the two sites fixed, record the guard |

Do **not** rename `private.user.init` (`user:1820`) or its comments (`user:135`, `1387`, `1829`, `1909`). That is the OS-account creation helper and it still exists.

---

## Task 1: Add the failing guard sweep

**Files:**
- Modify: `test/test.ossh` (insert after the `T-OSSH-RENAMES-OBJECT-VERB` `expect` line)

- [ ] **Step 1: Insert the test**

Find this anchor (the end of `T-OSSH-RENAMES-OBJECT-VERB`):

```bash
test.case $level "T-OSSH-RENAMES-OBJECT-VERB: key.push, key.pull, authorized.keys.update, user's rebuild and the push/pull helpers carry object.verb names, and no old name is left in the tracked tree" test.ossh.renamesObjectVerb
expect 0 "the object.verb names everywhere" \
  "an old name is still in the tree — the boss found them by searching"
```

Insert immediately after it:

```bash
# T-USER-SSH-INIT-NO-STALE-CALL: `user.init` became `user ssh.init` in
# d760f433 (2026-11-18). A stale `user init` is not a load-time error: `this`
# reads `init` as a script name, `command -v init` finds /usr/sbin/init, and
# the call returns 0 after "source: /usr/sbin/init: cannot execute binary
# file" — no keypair, no WODA blocks, and the `|| warn.log` never fires. The
# sweep is the guard the rename was missing (2026-12-07).
test.ossh.userSshInitNoStaleCall() {
  local bad="" f hit
  for f in user ossh init/once config oo; do
    [ -f "$OOSH_DIR/$f" ] || continue
    hit=$(grep -nE '(^|[;&|[:space:]])user[[:space:]]+init([[:space:]]|$)' "$OOSH_DIR/$f" 2>/dev/null \
          | grep -vE '^[0-9]+:[[:space:]]*#' \
          | grep -vE 'user[[:space:]]+ssh\.init' | head -3)
    [ -n "$hit" ] && bad="$bad $f:[$(printf '%s' "$hit" | tr '\n' '|')]"
  done
  [ -z "$bad" ] && create.result 0 "no stale 'user init' call" || create.result 1 "stale user init:$bad"
  return $(result)
}
test.case $level "T-USER-SSH-INIT-NO-STALE-CALL: nothing calls the removed 'user init' by its old name" test.ossh.userSshInitNoStaleCall
expect 0 "no stale 'user init' call" \
  "a script still calls 'user init': it falls through to /usr/sbin/init and returns 0 — use 'user ssh.init'"
```

- [ ] **Step 2: Run the suite and confirm the new test fails**

```bash
./test.suite run ossh 1
```

Expected: **158 passed, 1 failed**, with

```
✗ FAIL: a script still calls 'user init': it falls through to /usr/sbin/init and returns 0 — use 'user ssh.init'
Got result: stale user init: ossh:[1470:  user init] user:[1161:    user init]
```

If the failure lists any other file, stop and inspect that line before going on — it is the same bug.

---

## Task 2: Fix `ossh.install.continue.local`

**Files:**
- Modify: `ossh:1470` (call), `ossh:1468` (message), `ossh:1448`, `1493`, `1822`, `3791` (prose that names the old method)

- [ ] **Step 1: Change the call**

```diff
-  user init
+  user ssh.init
```

- [ ] **Step 2: Update the message above it**

```diff
-    || warn.log "ossh.install.continue.local: could not archive $HOME/.ssh before user init"
+    || warn.log "ossh.install.continue.local: could not archive $HOME/.ssh before user ssh.init"
```

- [ ] **Step 3: Update the four prose references**

```diff
-  # ONE snapshot here, immediately before `user init` — which is what writes
+  # ONE snapshot here, immediately before `user ssh.init` — which is what writes
```

```diff
-  #   - WODA.{test,dev.root,dev}: user.init
+  #   - WODA.{test,dev.root,dev}: user ssh.init
```

```diff
-  # user's own key. user.init appends-if-missing so it doesn't touch
+  # user's own key. user ssh.init appends-if-missing so it doesn't touch
```

```diff
-    # tree  — used by user.init, ossh.status and the state-31 dumps.
+    # tree  — used by user ssh.init, ossh.status and the state-31 dumps.
```

Leave `ossh:1771` alone: it is the dated history note ("`user init` until `d760f433` renamed the method") and is intentionally about the old name.

---

## Task 3: Fix `user.oosh.install`

**Files:**
- Modify: `user:1161` (call), `user:1162` (message), comments at `357`, `1076`, `1111`, `1117`, `1133`, `1138`

- [ ] **Step 1: Change the call inside the `bash -c` string**

```diff
-    user init
+    user ssh.init
```

There is no quoting problem: the string is double-quoted and `user ssh.init` contains no `$` or backtick.

- [ ] **Step 2: Update the message**

```diff
-  " || warn.log "user.oosh.install: 'user init' for $username did not complete cleanly — WODA aliases may be missing from $targetHome/.ssh/config"
+  " || warn.log "user.oosh.install: 'user ssh.init' for $username did not complete cleanly — WODA aliases may be missing from $targetHome/.ssh/config"
```

- [ ] **Step 3: Update the prose references to the SSH method**

```diff
-  # or not ~/.ssh pre-existed. user.init was previously a one-shot keypair-
+  # or not ~/.ssh pre-existed. user.ssh.init was previously a one-shot keypair-
```

```diff
-  # Host aliases from user.init below.
+  # Host aliases from user.ssh.init below.
```

```diff
-  # user.init is the canonical writer of WODA Host aliases for non-developking
+  # user.ssh.init is the canonical writer of WODA Host aliases for non-developking
```

```diff
-  # Why a $sharedOosh-rooted source instead of `bash -lc 'user init'`:
+  # Why a $sharedOosh-rooted source instead of `bash -lc 'user ssh.init'`:
```

```diff
-  # `user init` only writes to \$sshDir/config (~/.ssh/config), not to
+  # `user ssh.init` only writes to \$sshDir/config (~/.ssh/config), not to
```

```diff
-  # theirs): `user init` and `osshLayout build` below both write there. On
+  # theirs): `user ssh.init` and `osshLayout build` below both write there. On
```

- [ ] **Step 4: Confirm both old calls are gone**

```bash
grep -rnE '(^|[;&|[:space:]])user[[:space:]]+init([[:space:]]|$)' ossh user init/once config oo \
  | grep -vE '^[^:]+:[0-9]+:[[:space:]]*#'
```

Expected: no output (comments are filtered; the dated history note at `ossh:1771` is a comment).

---

## Task 4: Verify the behaviour and the suites

**Files:** none (verification only)

- [ ] **Step 1: Prove `user ssh.init` writes the three WODA blocks**

```bash
fx=$(mktemp -d /tmp/opencode/woda.XXXXXX)
mkdir -p "$fx/.ssh" "$fx/config"
env OOSH_NO_INSTALL=1 HOME="$fx" CONFIG_PATH="$fx/config" "$OOSH_DIR/user" ssh.init "$fx/.ssh"
rc=$?
echo "rc=$rc"
grep -nE '^Host WODA\.(test|dev|dev\.root)$' "$fx/.ssh/config"
rm -rf "$fx"
```

Expected: `rc=0` and three matching lines. If `$OOSH_DIR/user` is not executable, use
`bash "$OOSH_DIR/user" ssh.init "$fx/.ssh"`.

- [ ] **Step 2: Run the ossh suite (green, one more assertion)**

```bash
./test.suite run ossh 1
```

Expected: **159 / 159 passed**, including `T-USER-SSH-INIT-NO-STALE-CALL`.

- [ ] **Step 3: Run the user suite**

```bash
./test.suite run user 1
```

Expected: all pass. This suite touches real `~/.ssh` fixtures and the OS account tools; if a test fails, read its result line before assuming this change caused it. The two fixes only change two command strings and comments, so a failure that names an unrelated method is pre-existing — record it in the commit message rather than "fixing" it here.

- [ ] **Step 4: Commit**

```bash
git add ossh user test/test.ossh
git commit -m "fix(user,ossh): call user ssh.init, not the removed user init

user.init was renamed to user ssh.init in d760f433 (2026-11-18) and two
call sites kept the old name: ossh.install.continue.local and
user.oosh.install. 'user init' is not a load-time error: this.call reads
init as a script name, command -v finds /usr/sbin/init, and the call
returns 0 after failing to source a binary — so no keypair/WODA blocks
were written and the || warn.log never fired.

Add T-USER-SSH-INIT-NO-STALE-CALL, a sweep over user/ossh/init/once/
config/oo that ignores comments and the dated history note. test.ossh
159/159, test.user green."
```

---

## Task 5: Update the placement doc

**Files:**
- Modify: `docs/method-placement.md` §5

- [ ] **Step 1: Mark the two sites fixed**

```diff
 The same class of bug is still present at `ossh:1470` and `user:1161` (both
 `user init`). The `user:1161` one is the worst: it is inside a double-quoted
 `bash -c` string, so it is invisible to a plain "command not found" search in
 the caller's shell and fails only on the target user's provisioning path.
+Both now call `user ssh.init`; the sweep `T-USER-SSH-INIT-NO-STALE-CALL`
+(`test/test.ossh`) is the guard, and `user:1161` is why it must scan inside
+quoted `bash -c` strings, not just command lines.
```

Also change the earlier sentence in item 1 that lists the sites:

```diff
-   `ossh:1774` (fixed), `ossh:1470` (`ossh.install.continue.local`), and
-   `user:1161` (`user.oosh.install`, inside the `bash -c` string it runs as the
-   target user).
+   `ossh:1774`, `ossh:1470` (`ossh.install.continue.local`), and `user:1161`
+   (`user.oosh.install`, inside the `bash -c` string it runs as the target
+   user) — all three now call `user ssh.init`.
```

- [ ] **Step 2: Commit the doc**

```bash
git add docs/method-placement.md
git commit -m "docs: record the user init fix and its guard in method-placement"
```

---

## Self-review

- **Coverage:** both live call sites (Tasks 2 and 3), the messages and prose that name the old method, the guard (Task 1), behaviour + suites (Task 4), and the now-stale doc statement (Task 5).
- **No placeholders:** every step shows the exact line or command and the expected output.
- **Consistency:** `user ssh.init` is the name used in code, messages, comments and the guard; `private.user.init` is explicitly excluded as a different method.
- **Rollback:** the change is two command strings; `git revert <commit>` restores the old (broken) calls, and the guard test will go red again, which is the point.
