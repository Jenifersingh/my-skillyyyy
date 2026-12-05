---
name: pr-fixxyyy
description: Review feedback on an existing pull request using Poteto Mode. Group duplicate or related findings, explain each group with a concrete example, and wait for approval before applying specific fixes.
---

# Work through PR feedback

## Collect the comments

- Identify the PR from its URL or from its number and repository. Use the PR host's authenticated connector, CLI, or browser access to read the PR and identify its current head.
- Read every page of the PR conversation, submitted review summaries with text, and inline review threads with their replies. Include human and bot comments, resolved threads, and outdated threads. Keep track of IDs, links, locations, and thread status in the session. If a reader omits a page or comment type, try another available reader. If access is still incomplete, identify the missing comment types or pages.
- Keep the full inventory in the working context. Use replies as context for their thread. Check unresolved outdated feedback against the current code. Record resolved and purely informational comments without proposing changes for them.

## Group the feedback

- Group findings that share a root cause or address directly related parts of the same behavior or proposed change. Present duplicates as one finding with every source link. Keep distinct findings within the group visible with their own links and impacts. Treat independent issues separately, even when they were raised in the same comment or file.
- Revisit grouping as you trace the code and learn how the findings relate. Start with the group containing the oldest unresolved finding unless the user picks a different group or order.

## Diagnose one group with Poteto Mode

Read [Poteto Mode](../pstack/skills/poteto-mode/SKILL.md) and its [Codex adapter](../pstack/docs/harness/codex.md). If the relative path differs, find the installed skill by name. If Poteto Mode is unavailable, report the missing dependency and pause the diagnosis until it can be loaded.

Use Poteto Mode's read-only Investigation playbook and the relevant principle skills for the current group. Trace its findings through the PR diff, code at the PR head, and affected callers. Use read-only checks where they can establish the cause. Evaluate the feedback against the evidence, including reviewer suggestions and bot findings. Keep Poteto Mode's implementation and publishing steps subject to the approval below.

Present only the current group. Name the shared issue or behavior and include the comment links and file locations where available.

- **Issue** Describe the shared concern and the behavior or impact supported by the code. Call out meaningful differences between related findings.
- **Example** For a bug, give a minimal input or setup, the steps to reproduce it, and the expected and observed results. If you did not run it, label the reproduction as unrun and describe the behavior you infer from the code. For feedback without a reproducible symptom, use a concrete caller scenario or a short before-and-after example to illustrate the concern.
- **Why it occurs** Trace the relevant code path and explain the root cause. Say when the cause is a hypothesis.
- **Correct fix** Describe the smallest change that addresses the cause, where it belongs, and how to verify it. Propose a shared fix once for all findings it addresses. List independently actionable fixes separately. If the feedback is already addressed or the code supports a different conclusion, explain the evidence and propose moving on or clarifying the thread.

End the turn by asking the user which specific changes to approve or how to handle findings that need no edit. Keep clarifications, revisions, and partial approvals in the current group.

## Apply the approved fixes

- Require explicit user approval for each specific proposal before editing files or applying a suggested change. Take approval directly from the user in the session and scope it to the fixes they approve. If a changed PR head or new evidence calls for a materially different fix, present the revised proposal and wait for fresh approval.
- After approval, check the target checkout and working tree. Preserve earlier approved fixes and unrelated work. Apply the approved change, read Poteto Mode's Prove It Works principle, and verify the behavior through the affected entry point. Report the result and any verification limits. Require explicit authorization for external actions such as pushing, posting a reply, or resolving a thread, and for creating a commit.
- Wait for the user to ask for the next group after reporting the outcome. If the user skips a finding or group, record the skip and proceed as directed. Track the disposition of each finding and its proposed fix so follow-ups resume at the same point. When the queue is exhausted, report that outcome and any findings still blocked.
