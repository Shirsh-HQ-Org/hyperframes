---
name: sync-hyperframes-upstream
description: Safely synchronize the Shirsh-HQ-Org HyperFrames fork with the original heygen-com/hyperframes repository, or update a feature branch from upstream.
metadata:
  internal: true
---

# Sync HyperFrames upstream

Use this workflow when asked to update this fork from the original HyperFrames repository. The repository root is `/Users/shirshmall/Personal_Drive/QyraSpark` when present; otherwise identify the checkout from its remotes. `origin` should be `https://github.com/Shirsh-HQ-Org/hyperframes.git` and `upstream` should be `https://github.com/heygen-com/hyperframes.git` (equivalent GitHub SSH URLs are fine). Verify both fetch and push URLs; stop if either points somewhere unexpected. Never push to upstream or force-push.

1. Inspect `git status --short --branch`, the current branch, remotes, and any merge, rebase, or other operation in progress. Preserve all tracked and untracked changes. If switching branches or merging could affect local work, stop and explain; do not stash, discard, reset, clean, or overwrite it without explicit authorization.
2. Fetch `origin` and `upstream`. Confirm their intended `main` branches exist. Compare `main`, `origin/main`, and `upstream/main` with `git rev-list --left-right --count` and inspect incoming commits. Explain whether the fork is behind, ahead, or diverged before making a merge or push. Do not replace an existing branch.
3. For a request to update the fork's `main`, check out the existing local `main` only when safe. First reconcile it with `origin/main` without discarding commits: fast-forward if possible; if histories diverge, stop and report the situation rather than guessing. Merge `upstream/main` into `main`; use a fast-forward when possible. If conflicts occur, preserve the conflict state, explain the affected files, and resolve only within the user's authorization. Never automatically abort a merge or discard either side.
4. Push `main` only to the verified fork when the user requested updating the remote fork or otherwise authorized the push. Check the working tree and branch, explain the incoming changes and the push's effect before executing it. If the fork advanced or a push is rejected, fetch and reassess; do not force-push. An explicitly requested local-only update does not authorize a push.
5. For a feature-branch update, stay on that branch and merge `upstream/main` only when requested. Do not switch to or update `main`, push, or rebase unless requested or otherwise authorized.
6. Report the original and resulting branch and commit, merge or conflict status, whether the fork was pushed, remaining local changes, and any checks run. Follow repository instructions for validation appropriate to the incoming changes; do not install or update system tools without permission.

A skill file or other uncommitted work in this checkout can itself make synchronization unsafe. Preserve it and report what needs attention instead of silently committing or moving it.
