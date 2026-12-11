# Finding any method

Every oosh tool exposes methods as `script.object.verb`. The name tells you the script, the object
and the action: `otmux.send.enter` is the `send` object and `enter` verb of `otmux`. You type it with
spaces (`otmux send enter`).

## The three reliable sources

1. **Completion** — the list from your branch, always current:

   ```bash
   c2 function.completion otmux
   ```

   **What this does:** print every public method of `otmux`. Read-only.
   **What you should see:** one method name per line, alphabetically.

2. **The script banner** — run a script with no arguments:

   ```bash
   oo
   ```

   **What this does:** print the tool's banner and method table. Read-only.
   **What you should see:** the management interface, install path and method table.

3. **The generated matrices** — browsable and grouped by object:
   [methods-index.md](../../methods-index.md), [object-verb-index.md](../../object-verb-index.md), and the
   per-tool pages such as [otmux.md](../../otmux.md). These are generated for a branch and can lag;
   completion wins when they disagree.

## How to read a signature

```
oo.mode() # <?branch> # switch oosh to a branch folder under the base, or show current mode
```

| Part | Meaning |
|---|---|
| `oo.mode` | script `oo`, method `mode` |
| `<?branch>` | optional parameter named `branch` |
| `<?count:3>` | optional with default `3` |
| `<name>` | required parameter |
| the last `#` part | description shown in help |

## Search a list without reading it

```bash
c2 function.completion odocker | grep container
```

**What this does:** filter the method list to names containing `container`. Read-only.
**What you should see:** the `container.*` methods, one per line.

## When completion and docs disagree

Trust completion for the branch you are on, then update the docs or the guide. Run
`git branch --show-current` / `ogit branch.get` to confirm which branch produced the list.
