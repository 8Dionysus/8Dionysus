# Exclude Tree-of-Sophia from Checkpoint Hooks

## Index Metadata

- Decision ID: 8DION-D-0037
- Original date: 2026-12-04
- Surface classes: git hooks, repo-local automation
- Route anchors: config/git_hooks, scripts/manage_workspace_git_hooks.py, .git/hooks
- Owner lanes: 8Dionysus, Tree-of-Sophia
- Guard families: source-owned templates, owner boundary, fail-closed scope
- Posture: accepted; narrows the installer scope of 8DION-D-0003

## Status

Accepted.

## Context

`8DION-D-0003` installs the aoa-sdk checkpoint hooks (`pre-merge-commit`,
`pre-push`, `post-commit`) into every Git checkout under the workspace root.
Each hook calls `aoa checkpoint`, so a checkout that carries them depends on a
working `aoa-sdk` install. On 2026-12-04 the `aoa` CLI ran under a Python whose
environment had no `aoa_sdk` module, the `pre-push` boundary check failed, and
every push from Tree-of-Sophia was blocked.

The owner then decided that Tree-of-Sophia must carry no `aoa-sdk` bindings,
and its three checkpoint hooks were removed by hand. Nothing in the installer
knew about that decision, so the next workspace-wide `--execute` would have put
them back, and every `--check` would have reported their absence as drift.

## Options Considered

1. Rely on operators passing `--repo` lists that omit Tree-of-Sophia.
2. Hard-code the exclusion as a name inside the installer script.
3. Keep a source-owned install scope next to the hook templates and have the
   installer read it.

## Decision

Choose option 3. `config/git_hooks/install_scope.json` lists the checkouts that
are outside the managed hook scope, each with a reason and the decision that
owns it. Its first entry is `Tree-of-Sophia`.

`scripts/manage_workspace_git_hooks.py` reads that file on every run:

- an excluded checkout gets no hook writes, removals, or drift checks, whether
  it was discovered or named with `--repo`;
- a linked worktree whose hooks directory is that of an excluded workspace
  checkout is excluded too, because it would write into the same hooks;
- the report lists excluded checkouts separately from managed ones;
- a missing or malformed scope file fails the run instead of silently widening
  the scope back to every checkout.

Repairing the `aoa` install for a newer Python is a separate matter, and other
checkouts keep their checkpoint hooks.

## Consequences

A workspace-wide `--execute` leaves Tree-of-Sophia without checkpoint hooks,
and `--check` no longer reports their absence as drift. Hooks already present in
an excluded checkout are left as they are; removing them stays a manual,
reviewed step. Re-admitting Tree-of-Sophia, or excluding another checkout, is a
reviewed edit to the scope file with its own decision reference. The live
workspace launcher only sees the exclusion once the `8Dionysus` checkout it runs
from includes this change.
