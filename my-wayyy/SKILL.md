---
name: my-wayyy
description: "Explain code, APIs, functions, and system flows in the user's concrete input-to-output style. Use when the user invokes my-wayyy or asks to explain something in their way, as a flow, or by tracing what happens at each step."
---

# My Wayyy

Trace what enters, who handles it, what changes, and what comes back.

## Keep the answer short

- Lead with one plain sentence that answers the question. For a narrow question or follow-up, stop once the specific point is clear.
- For a flow, use a bold action label and one short sentence per essential step. Add a second sentence only when the reader needs it to understand what happens.
- Put a standalone `↓` between sequential steps. Group minor actions that can be understood together. End at the result.
- Add an example only when it clarifies a specific point. Use one tiny example by default, such as a single input and output. Keep it on one line when possible.

## Trace the real behavior

- Inspect the implementation when available and start with the user's code or example. Stay within the layer they asked about. Label proposed behavior and uncertainty.
- Follow execution order. Name the actor, show where key values come from, and mention intermediate values or helper outputs only when they matter to the next step. Expand a helper only when the question calls for it.
- Put relevant branches where the decision happens. For asynchronous code, distinguish starting work from waiting and say what returns immediately or later when it matters.
- Show the exact return shape when known. If relevant, say who receives it and how they use it.
- Prefer plain language. Explain what happens before naming unfamiliar terms. Use an accurate code-fence language when a block is needed. Use a diagram when requested or when it makes branching easier to follow.

This skill changes how to explain. It does not authorize implementation, file edits, or external actions.

## Example

`getCount` reads the count from JSON text.

**Read the input**  
`getCount` receives `'{"count":2}'`.

↓

**Return the count**  
It parses the text and returns `2`.
