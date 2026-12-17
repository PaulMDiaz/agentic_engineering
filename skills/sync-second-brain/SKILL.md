---
name: sync-second-brain
description: Manage a dedicated second-brain git worktree for syncing `.second_brain/` changes across repos on a separate `second-brain` branch. Use when you want second-brain commits isolated from product-code branches.
---

# Sync Second Brain

Use a dedicated `second-brain` branch plus a temporary extra worktree to copy `.second_brain/`
changes into a separate checkout, commit them there, push them, and then return to the
original repo/branch workflow cleanly.

## When to Use

Use this skill when:
- the current repo root has a `.second_brain/` directory and `.gitignore` ignores `.second_brain/`, which indicates the second-brain files should stay off the main development branches and live on a dedicated `second-brain` branch instead
- you are syncing second-brain updates across repos and want a predictable branch name and path
- you want to stage, review, and push `.second_brain/` changes without switching your main working tree away from its current branch

Do not use this skill when:
- the repo intentionally tracks `.second_brain/` on its normal development branches, for example `.second_brain/` is not ignored in `.gitignore` and those files already belong in `main`, `develop`, or feature branches
- the `.second_brain/` update belongs in the same branch as the code change and there is no reason to isolate it

## Prepare the sync

Follow the applicable Git permissions for branch creation, worktrees, deletion, commits,
and publishing. A request to update knowledge alone does not authorize a push.
Use the repository's dedicated branch (normally `second-brain`) and approved worktree
location. Keep the original checkout on its current branch throughout.

1. From the repository root, record the original path, branch or detached HEAD, and status.
   Inspect `git worktree list --porcelain`. Leave every pre-existing checkout intact,
   including clean ones. If the branch is already checked out, report the conflict.
   If only the destination path is occupied, choose a new unused path.
2. Use the existing local branch if available. Otherwise check
   `git ls-remote --exit-code --heads origin second-brain`. For a match, run
   `git fetch origin second-brain:second-brain`. Only exit status 2 means no match.
   In that case, verify the remote default branch, fetch it and create the local
   branch from that remote ref. Stop on access errors or an unknown base.
3. Set `sync_dir` to the chosen absolute path. Run `git worktree add "$sync_dir" second-brain`.
   Proceed only on success. Record the new worktree and verify its branch and clean
   status. Never force a checkout or remove an existing worktree to unblock a sync.

## Review and transfer changes

Before comparing or copying, inspect both knowledge trees for symbolic links, including
the roots, parent directories of selected paths and ignored entries. Do not follow links.
Stop and report external or ambiguous targets. Compare internal links by their stored
target text and preserve the links only when they stay inside both trees.

Compare regular files in the source and destination. Include ignored files
in the comparison. For example, when both directories exist and contain no links, run
`diff -ru .second_brain "$sync_dir/.second_brain"` (1 means differences, higher means error).
Check for divergent edits. Create missing destination directories as needed.
Use `cp -i` only for selected regular files with no symlink in either path.
Review destination-only files individually.
Delete only confirmed, authorized removals. Never mirror with `rsync --delete`.

Review the extra checkout's status, diff, and contents of new files. Ignored files may
be absent from status. Force-add only the exact reviewed paths, including intended
deletions. For example, for a change limited to conventions:

```bash
git -C "$sync_dir" add -f -- .second_brain/CONVENTIONS.md
git -C "$sync_dir" --no-pager diff --cached
```

Verify the staged diff contains only intended knowledge changes. Skip empty commits.
Commit only when authorized:

```bash
git -C "$sync_dir" commit -m "docs(second-brain): 📝 Update repository conventions"
```

Before pushing or declaring a no-op, refresh the remote branch and review every outgoing
commit and its diff, including earlier local commits. For a new remote branch, compare
against the verified remote base. An existing remote branch requires identical tips for
a no-op. If the local branch is behind or diverged, the base is uncertain, or the range
includes unauthorized work, preserve the checkout and report the blocker.
Push only an authorized, nonempty outgoing range:

```bash
git -C "$sync_dir" push -u origin second-brain
```

## Finish safely

After a successful push or verified no-op, remove only the temporary checkout created
by this sync, unless the user requested retention. Recheck its identity, branch and
`git -C "$sync_dir" status --short --ignored`. If ownership is uncertain, files remain,
or the sync is incomplete, preserve the checkout and report its path and reason.
Otherwise run `git worktree remove "$sync_dir"` from the original checkout without force.
Verify the original branch or detached HEAD and working changes remain intact.
