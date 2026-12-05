---
name: pushyyy
description: On explicit invocation, review the current task's changes, create a project-conventional commit with precommit skipped for that commit, and push the current branch. Use as Jenifer's one-message commit-and-push shortcut.
---

# Pushyyy

Invoking `$pushyyy` authorizes committing the current task's changes, skipping precommit for that commit, and pushing the current branch. Creating or discussing this skill does not invoke it. Do not require the user to repeat this authorization.

## Scope and review

Identify the current repository, branch, upstream, and pending changes. Use the active conversation to identify the task's files and hunks. Preserve unrelated staged and unstaged work. If ownership is ambiguous, ask which changes to include before staging them.

Read the repository's commit and review instructions. Apply required reviews and commit-message conventions. The user's explicit precommit override applies to this operation; do not install, refresh, or enable a hook as part of this shortcut. Reuse completed reviews and relevant passing checks when the reviewed changes have not changed. Otherwise run the checks appropriate to the change. Skipping precommit does not mean skipping review or independently required verification. Stop and report blocking findings or failed checks.

## Commit

Stage only the intended paths or hunks. Inspect the staged diff before committing. If unrelated changes are already staged, keep them out of the commit and preserve them in the index. Do not sweep the whole working tree into the commit.

Generate a concise commit message following the repository's conventions. Use a temporary message file or a literal heredoc to preserve its text.

Skip hooks only for this commit invocation, for example with `git -c core.hooksPath=/dev/null commit`. Do not change repository or global hook configuration. Do not rewrite an existing commit or alter the branch history unless separately requested.

## Push

Use the current branch's configured upstream. If none exists, use a destination explicitly established in the active conversation; otherwise resolve an unambiguous remote and push the current branch with upstream tracking. Ask only if the destination remains ambiguous.

Fetch the destination branch when it exists and check whether it contains commits missing locally. If so, stop and report the divergence. Do not merge, rebase, reset, or force-push as part of this shortcut. Push normally when the remote branch is an ancestor of the current branch.

If there is nothing to commit, push existing unpushed commits only when they belong to the active task. If everything is already pushed, report that there are no pending task changes.

If pushing fails after the commit succeeds, preserve the commit and report the failure. Do not create another commit merely to retry a push.

## Result

Verify the commit contains the intended changes and the push succeeded. Report the commit hash, destination branch, and that precommit was skipped. Mention any remaining unrelated local changes without exposing their contents unnecessarily. Do not open a PR, deploy, or publish anything else.
