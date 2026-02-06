# Beads + Megarepo: `bd sync` cannot push JSONL

## Issue

When beads (`bd`) is configured to use a database in a megarepo member directory, `bd sync` cannot commit/push JSONL changes to GitHub because the megarepo member directory is an extracted snapshot -- not a git clone (no `.git` directory).

## Setup (what effect-utils does)

```
megarepo-root/
  effect-utils/              # Code repo (git worktree)
  |   devenv.yaml            # References overeng-beads-public as input
  |   devenv.nix             # Imports beads devenv module
  |   .envrc                 # use devenv
  overeng-beads-public/      # Megarepo member (NOT a git clone)
  |   .beads/
  |       beads.db           # SQLite database
  |       issues.jsonl       # Exported issues
  megarepo.json              # {"overeng-beads-public": "org/overeng-beads-public"}
```

The devenv module sets:

```bash
BEADS_DB=$DEVENV_ROOT/../overeng-beads-public/.beads/beads.db
BEADS_PREFIX=oep
```

## Reproduce

### Scenario 1: BEADS_DB outside any git repo (standalone megarepo member)

```bash
# 1. Create a directory simulating megarepo member (no .git)
rm -rf /tmp/fake-megarepo
mkdir -p /tmp/fake-megarepo/beads-repo/.beads
cd /tmp/fake-megarepo/beads-repo

# 2. Initialize beads
BEADS_DB=/tmp/fake-megarepo/beads-repo/.beads/beads.db bd init --prefix test

# 3. Create an issue
BEADS_DB=/tmp/fake-megarepo/beads-repo/.beads/beads.db bd create "Test issue"

# 4. Try to sync
BEADS_DB=/tmp/fake-megarepo/beads-repo/.beads/beads.db bd sync --verbose
```

**Output:**

```
daemon lock not held and socket missing (no daemon running)
auto-start disabled by BEADS_AUTO_START_DAEMON
using direct mode (reason: connect_failed)
auto-import skipped, JSONL unchanged (hash match)
Exporting beads to JSONL...
✓ Exported 0 issues
✓ /tmp/fake-megarepo/beads-repo/.beads/issues.jsonl updated
```

No git operations happen. JSONL is written locally but never committed or pushed.

With `--full` flag:

```
BEADS_DB=/tmp/fake-megarepo/beads-repo/.beads/beads.db bd sync --full --verbose
```

```
Error: not in a git repository
Hint: run 'git init' to initialize a repository
```

### Scenario 2: CWD is a git worktree, BEADS_DB points outside (real-world effect-utils setup)

When running `bd sync` from within the effect-utils git worktree, but BEADS_DB points to `../overeng-beads-public/.beads/beads.db` (outside the repo):

```
bd sync --verbose
```

**Output:**

```
git worktree detected without sync-branch, using direct mode for safety
auto-import skipped, JSONL unchanged (hash match)
Exporting beads to JSONL...
✓ Exported 0 issues
✓ /home/user/code/worktrees/effect-utils/overeng-beads-public/.beads/issues.jsonl updated
```

With `--full` flag:

```
bd sync --full --verbose
```

```
git worktree detected without sync-branch, using direct mode for safety
auto-import skipped, JSONL unchanged (hash match)
Error: checking git state: getting repo context: no .beads directory found
```

### `bd doctor` diagnostic

```
RUNTIME
  ⚠  Git Sync Setup: No git repository (background sync unavailable)
     └─ The daemon requires a git repository for background sync.
        Without it, beads runs in direct mode.
```

### `bd init` warnings

```
Warning: could not compute repository ID: not a git repository
Warning: could not compute clone ID: not a git repository: exit status 128
```

## Expected Behavior

`bd sync` should be able to commit and push JSONL changes even when the `.beads/` directory lives outside a git repository (e.g., in a megarepo member directory that is not a git clone).

## Actual Behavior

`bd sync` falls back to "direct mode" and only writes the JSONL file locally. No git commit or push happens. The beads data is effectively local-only.

Depending on the scenario:
- **No git repo at all**: silently exports JSONL without any git operations; `--full` fails with "not in a git repository"
- **CWD is a git worktree but BEADS_DB is outside**: "git worktree detected without sync-branch, using direct mode for safety"; `--full` fails with "no .beads directory found"

## Possible Solutions

1. **Make megarepo members writable git clones** (with `.git`) so beads can do git operations natively
2. **Add a devenv task** that clones `overeng-beads-public` as a proper git repo alongside the megarepo member
3. **Configure `bd sync`** with a remote push target separate from the local DB path (if beads supports this)

## Environment

- bd version: 0.49.1 (dev)
- megarepo member directory (no `.git`)
- `BEADS_DB` pointed at the member directory via env var

## Related

- [effect-utils #139](https://github.com/overengineeringstudio/effect-utils/issues/139)
