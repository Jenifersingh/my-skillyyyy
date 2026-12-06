---
name: pr-mergyyy
description: "Explain pull request and local Git merge or rebase conflicts through before-and-after system behavior, and recommend a resolution. Use when asked what changed, what each side does, or which behavior to keep in a conflict."
---

# Explain PR Merge Conflicts

Start with who or what uses the affected workflow and what result they get. Explain each distinct behavior once, grouping related files when they affect the same outcome.

## Establish what each side does

- Identify the PR source and target branches or the revisions involved in the local Git operation. For a merge or rebase in progress, inspect the available conflict stages and verify which revisions they represent before naming the sides.
- Compare both sides with their common ancestor when available to see what each side changed. Read the relevant callers, tests, or PR context when the conflicting lines alone leave the outcome unclear. If a side is missing from the evidence, say what remains unknown.
- Distinguish behavior established by the code or tests from an inferred reason for the change. Describe the target branch as the existing behavior for the PR comparison. Call it deployed behavior only when there is evidence that it is deployed.

## Explain the behavior and recommend a resolution

Lead with one sentence about the decision. For each group, explain in plain language:

- **On the target branch** — Given a concrete input or action, explain what the system does today on that branch and what the user or caller gets back. Include how it worked before either branch changed it if that makes the difference clearer.
- **With the PR change** — Walk through the same input on the PR side and say what changes for the user, caller, or downstream system.
- **Recommended behavior after the merge** — Say which behavior to keep or how to combine the changes, why, and what result the same input should produce. Name any important behavior that would be lost by taking one side wholesale. If the two sides require different product behavior and the evidence does not support choosing one, state the decision and the consequence of each option.
- **How to verify** — Give a concrete case and its expected result when it helps confirm the recommendation.

Borrow the concrete flow from `my-wayyy` when useful. Follow the same input through who handles it, what changes, and what comes back. Keep the main explanation focused on behavior. Include file or code details where they support the recommendation or help apply it. If a conflict is mechanical and the behavior is equivalent, say so briefly and identify which version fits the surrounding changes. Apply a resolution only when the user asks you to make the change.

## Example

The conflict affects which tickets a user sees when searching.

- **On the target branch** — Search only shows active tickets. Searching for `OPEN` misses an active ticket titled `Open request` because capitalization must match.
- **With the PR change** — The same search finds `Open request` regardless of capitalization. It can also return archived tickets because this version predates the target branch's filter.
- **Recommended behavior after the merge** — Keep the active-ticket filter and the case-insensitive match. The search should find active tickets regardless of capitalization and keep archived tickets hidden.
- **How to verify** — Search for `OPEN` with an active and an archived ticket both titled `Open request`. Only the active ticket should appear.
