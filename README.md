# test-merge

This repository is a Budabit stress-test fixture for browser-based Git collaboration.
Budabit works like a web forge, but does most Git work client-side in the browser using
`isomorphic-git`, a web worker, LightningFS, IndexedDB cache, Nostr Git repo events,
and GRASP/Git provider remotes.

The repository is intentionally small so it can be cloned, cached, branched, merged,
and pushed repeatedly from mobile and desktop browsers.

## Budabit Repo Address

Nostr repo address:

```text
naddr1qvzqqqrhnypzp5zweue6xqa9npf0md5pak95zgsph2za35sentk88jmzdqwk925sqyv8wumn8ghj7emjv9ehqtnzw4jxzcnfwshxxmr4vgqq5ar9wd6z6mt9wfnk2hlwaps
```

Current GRASP remote:

```text
https://grasp.budabit.club/npub16p8v7varqwjes5hak6q7mz6pygqm4pwc6gve4mrned3xs8tz42gq7kfhdw/test-merge.git
```

Initial baseline:

```text
master -> 9efc1703c911b235749068cd3d6b9fe8eab200e5
```

## What This Tests

Use this repository to exercise the parts of Budabit that are hardest to get right in
a browser:

- Client-side clone, fetch, checkout, branch, merge, commit, and push through the Git worker.
- LightningFS and IndexedDB behavior as branches, tags, history, and file trees grow.
- NIP-34 repo announcement events (`kind:30617`) and repo state events (`kind:30618`).
- GRASP push ordering: publish repo state first, then push Git refs.
- Multiple clone URL fallback and mirror handling across GRASP, GitHub, GitLab, Gitea, and other providers.
- PR creation and review from tip commit IDs, not just source branch names.
- Merge analysis for fast-forward, clean non-fast-forward, already-applied, unrelated-history, and conflict cases.
- Partial remote push failures, retry behavior, and mirror backfill flows.

## Test Matrix

Create the following branches and PRs from this repo. The branch names are deliberately
specific so Budabit UI, ref parsing, event tags, and worker APIs can be checked against
predictable inputs.

| Branch | Shape | Budabit Path Under Test |
| --- | --- | --- |
| `test/pr-ff-clean` | One commit on top of current `master` | Fast-forward PR detection, diff rendering, merge without merge commit |
| `test/pr-clean-nonff` | Branch from an older base, edits unrelated files | Clean non-fast-forward merge analysis and merge commit creation |
| `test/pr-conflict-same-line` | Branch from an older base, edits the same line changed on `master` | Conflict detection, conflict file list, blocked merge UI |
| `test/pr-rename-delete` | Source renames/edits a file while `master` deletes it | Rename/delete conflict handling and status matrix parsing |
| `test/pr-up-to-date` | Commit already present on `master` | Already-applied/up-to-date PR detection |
| `test/pr-multi-commit` | Several commits touching docs, JSON, and nested files | PR commit list, merge-base handling, diff aggregation |
| `test/pr-many-files` | Adds many small files | Browser FS performance, tree walking, file list and diff pagination |
| `test/pr-large-and-binary` | Adds a large text fixture plus a small binary fixture | Large diff handling, binary detection, blob reads |
| `test/pr-deep-branch/path.with.dots` | Normal change on a branch with slashes and dots | Branch/ref normalization and route-safe branch handling |
| `test/pr-orphan-history` | Orphan branch with unrelated history | No common ancestor, fetch-by-tip, merge analysis error handling |

Also create tags after the matrix branches exist:

| Tag | Purpose |
| --- | --- |
| `v0.1.0` | Basic tag listing and `refs/tags/*` state publication |
| `stress/multi-ref` | Multi-ref sync and non-standard tag name handling |

## Mirror Stress Tests

After the branch matrix exists, publish or import variants of this repo with multiple
`clone` URLs to test Budabit's mirror handling.

Recommended clone URL layouts:

| Layout | Expected Behavior |
| --- | --- |
| Dead URL first, GRASP URL second | Reads should fall back to GRASP while preserving declared clone order |
| GRASP plus GitHub/GitLab/Gitea mirrors | Push fan-out should report per-remote success, auth failures, and partial failures |
| Empty mirror plus populated primary | Remote backfill should propose creating missing branches/tags |
| Diverged mirror branch | Remote backfill should mark conflict instead of force-pushing |
| GRASP mirror missing state | Push should require fresh `kind:30618` state before Git receive-pack succeeds |

## Expected Validation Flow

1. Open the repo in Budabit from the `naddr` above.
2. Refresh health/details and confirm `master` and all test branches appear.
3. Open each branch and verify file tree, commit history, file contents, and tags.
4. Create PRs for each `test/pr-*` branch into `master`.
5. Confirm merge analysis matches the matrix: fast-forward, clean, conflict, up-to-date, or error.
6. Merge the clean PRs locally in Budabit and push to selected remotes.
7. For GRASP remotes, confirm Budabit publishes `kind:30618` state before pushing.
8. Add secondary mirrors, then run mirror/backfill checks and confirm only safe create/fast-forward actions are offered.

## Notes For Test Data

- Keep fixture files small unless the scenario explicitly tests large-file behavior.
- Prefer deterministic plain-text changes so conflict output is easy to inspect.
- Do not force-push shared test branches unless the goal is specifically to test divergent remote handling.
- Leave failed or unusual branches in place; they are useful for regression testing Budabit's recovery paths.
