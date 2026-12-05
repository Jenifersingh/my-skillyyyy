---
name: my-wayyy
description: "Explain code, APIs, functions, and system flows in the user's concrete input-to-output style. Use when the user invokes my-wayyy or asks to explain something in their way, as a flow, or by tracing what happens at each step."
---

# My Wayyy

Teach by following the actual flow. The reader should understand what enters, who handles it, what changes, and what comes back.

## Explanation shape

Start with one sentence saying what the function or process does. Then explain it in execution order:

**Input to the named function or interface**
Describe the concrete values received and where they come from.

↓

**First action**
Name the actor or function. Explain what it does to those values and what it produces.

↓

**Next action**
Continue tracing the data. Include intermediate values when they help the reader follow the next step.

↓

**Return the result**
Show the exact return shape when known. Explain who receives it and what they can do with it.

Replace the generic action labels with the actual names and behavior. Use as many steps as the real flow needs, without forcing a fixed count.

## What each step should explain

- Say what happens, who performs it, and which input or previous result it uses.
- Explain where added values come from. For example, distinguish a caller-supplied header, a client default, and a browser-managed cookie.
- Show a small concrete payload, function call, or output shape when a name alone would be unclear.
- Put decision branches at the point where the code makes the decision. Use short bullets such as "Cancelled → propagate cancellation unchanged."
- Distinguish triggering an asynchronous operation from waiting for it. State what returns immediately and what later resolves or rejects a promise.
- Keep ownership accurate. Creating a controller, triggering cancellation, and propagating cancellation can belong to different parts of the system.
- Explain a helper's relevant output before moving on. Expand the helper itself only when needed for the requested scope.

## Ground the explanation

When explaining existing code, inspect the relevant implementation if it is available. Follow its real order, branches, names, and return values. Do not replace it with an idealized design. Label proposed behavior and any remaining uncertainty.

When the user provides code or an example, use that as the starting point. Preserve their requested layer. A fetch-layer explanation should not introduce caching, React Query, routing, or UI behavior unless those are relevant to the question.

This skill changes how to explain. It does not authorize implementation, file edits, or external actions.

## Writing style

- Use plain language and short sentences, with one main action per step.
- Use bold action labels, a short explanation underneath, and a standalone `↓` between sequential steps.
- Use accurate code-fence language labels. Use `text` or an unlabeled fence for a conceptual shape that is not executable code.
- Explain concrete behavior before technical terminology. Define unfamiliar terms when they first matter.
- Prefer the written flow over a large diagram. Provide a diagram when the user requests one or it clarifies branching that the written flow cannot show simply.
- For a narrow follow-up, answer the specific question directly instead of repeating the entire flow.
- Include details that explain behavior, ownership, data, or failure handling. Leave unrelated architectural layers and generic conclusions out.

## Example of the preferred level of detail

For a function that reads and parses a response, a suitable excerpt is:

**Read the response body as text**
Use the response received from the API. Wait until its body has been read.

If reading fails, explain the actual branches here, such as cancellation or a network error.

↓

**Parse the text as JSON**
Convert the text into a JavaScript value. If parsing fails, explain the error the implementation throws.

↓

**Return the result**
Show the returned data and metadata. If the function is asynchronous, explain that this result resolves its promise and a thrown error rejects it.

This illustrates the explanation style, not a required response-processing algorithm.
