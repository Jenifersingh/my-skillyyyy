---
name: pr-fixxyyy
description: Address an existing pull request's review comments one at a time using Poteto Mode. Use when the user supplies a PR to work through its feedback. Explain the issue, cause, and proposed fix for each item, and wait for approval before applying it.
---

# Work through PR feedback

## Collect the comments

- Identify the PR from its URL or from its number and repository. Use the PR host's authenticated connector, CLI, or browser access to read the PR and identify its current head.
- Read every page of the PR conversation, submitted review summaries with text, and inline review threads with their replies. Include human and bot comments, resolved threads, and outdated threads. Keep track of IDs, links, locations, and thread status in the session. If a reader omits a page or comment type, try another available reader. If access is still incomplete, identify the missing comment types or pages.
- Keep the full inventory in the working context. Use replies as context for their thread and record duplicate findings against the same item. If a comment raises independent issues, take them one at a time. Begin with the oldest unresolved feedback unless the user picks a different item or order. Check unresolved outdated feedback against the current code. Record resolved and purely informational comments without proposing changes for them.

## Diagnose one item with Poteto Mode

Read [Poteto Mode](../pstack/skills/poteto-mode/SKILL.md) and its [Codex adapter](../pstack/docs/harness/codex.md). If the relative path differs, find the installed skill by name. If Poteto Mode is unavailable, report the missing dependency and pause the diagnosis until it can be loaded.

Use Poteto Mode's read-only Investigation playbook and the relevant principle skills for the current item. Trace the concern through the PR diff, code at the PR head, and affected callers. Use read-only checks where they can establish the cause. Evaluate the comment against the evidence, including reviewer suggestions and bot findings. Keep Poteto Mode's implementation and publishing steps subject to the approval below.

Present only the current item with its comment link and file location where available.

- **Issue** Describe the reviewer concern and the behavior or impact supported by the code.
- **Why it occurs** Trace the relevant code path and explain the root cause. Say when the cause is a hypothesis.
- **Correct fix** Describe the smallest change that addresses the cause, where it belongs, and how to verify it. If the feedback is already addressed or the code supports a different conclusion, explain the evidence and propose moving on or clarifying the thread.

End the turn by asking the user to approve the specific change or decide how to handle the item if no edit is needed. A clarification or revision request keeps the conversation on the current item.

## Apply only the approved fix

- Require explicit user approval for the specific proposal before editing files or applying a suggested change. Take approval directly from the user in the session and scope it to that item and the changes described. If a changed PR head or new evidence calls for a materially different fix, present the revised proposal and wait for fresh approval.
- After approval, check the target checkout and working tree. Preserve earlier approved fixes and unrelated work. Apply the approved change, read Poteto Mode's Prove It Works principle, and verify the behavior through the affected entry point. Report the result and any verification limits. Require explicit authorization for external actions such as pushing, posting a reply, or resolving a thread, and for creating a commit.
- Wait for the user to ask for the next item after reporting the outcome. If the user explicitly skips the current item, advance without applying its proposal. Keep the current item and its disposition in the session so follow-ups resume at the same point. When the queue is exhausted, report that outcome and any items still blocked.
