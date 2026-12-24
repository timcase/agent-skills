---
name: squash
description: Squash the current branch's commits into a single commit.
argument-hint: "[base-branch]"
disable-model-invocation: true
---

Squash every commit on the current branch into one. Do not merge or push.

Base branch: "$ARGUMENTS". If empty, use the branch `origin/HEAD` points
to, else `main`, else `master`.

1. Stop and tell me if HEAD is detached, the current branch is the base
   branch, a rebase or merge is in progress, or tracked files have
   uncommitted changes (`git status --porcelain --untracked-files=no`).
2. Record the old tip with `git rev-parse HEAD`. Find where the branch
   forked with `git merge-base HEAD <base> origin/<base>`, leaving out
   whichever of the two refs does not exist. This keeps a stale local
   base from pulling upstream commits into the squash.
3. Read `git log <fork>..HEAD` and `git diff <fork> HEAD`. Stop if there
   are fewer than two commits.
4. Write one commit message covering the net change, following my commit
   message rules. Draw the reasons from the old commit bodies, and drop
   fixup and work-in-progress noise. Keep any trailers that credit people
   or close issues.
5. Run `git reset --soft <fork>`, then commit with that message. If the
   commit fails, run `git reset --soft <old-tip>` and report why.
6. Confirm `git diff <old-tip> HEAD` is empty.

Report the new commit's subject, how many commits it replaced, and
`git reset --soft <old-tip>` as the undo command. If the branch has an
upstream, say that pushing now needs `git push --force-with-lease`.
