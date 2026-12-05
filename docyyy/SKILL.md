---
name: docyyy
description: Create and organize Jenifer's personal project documentation under /Users/jenifer/JeNiFeR/docs, using project folders and reusing relevant existing subfolders. Use for requests to save structured project docs or organize documentation in this personal docs library.
---

# docyyy

Create clear, structured documentation for Jenifer. The default documentation root is `/Users/jenifer/JeNiFeR/docs`.

## Resolve the project

- Use the current project's name for its top-level folder: `/Users/jenifer/JeNiFeR/docs/<project-name>/`.
- Prefer an explicitly identified project in the user's request or active project context. Otherwise, inspect the current repository root and project metadata to identify its name; use the working directory's basename only when it actually represents the project.
- Do not treat a generated chat directory, temporary directory, or generic parent directory as a project name. If the project cannot be identified reliably, ask one concise question before choosing the destination.
- Preserve the recognizable project name. Treat names as single folder names, never as absolute paths or path traversal segments.
- For example, documentation for the `rapp` project belongs under `/Users/jenifer/JeNiFeR/docs/rapp/`.

## Reuse the existing organization

Before creating a document:

1. Inspect the docs root for an existing folder for this project. Account for obvious casing or naming variants before creating a duplicate; verify ambiguous matches using their contents.
2. If the project folder exists, inspect its folder structure and relevant document titles or contents to understand how related material is organized. Expand the inspection where needed rather than reading unrelated documents wholesale.
3. Reuse the most relevant existing subfolder for the current use case. If none fits, create a purposefully named subfolder or save directly in the project folder when no grouping is needed.

Allow as many folders and nesting levels as the requirement needs, without creating empty scaffolding. Group related documents by feature, subject, workflow, or another distinction useful to the user. Folder and file names must describe the actual requirement or use case; follow existing naming conventions when useful. Do not impose a fixed hierarchy on every project.

## Create the document

- Use the user's requested format. Otherwise, create a Markdown (`.md`) file in the project docs folder; this skill explicitly targets local files.
- Match the document's structure to its purpose. Use a meaningful title, logical headings, and only the sections needed for the requirement. Keep the writing crisp and clear.
- Use current project context and relevant existing docs to ground the content. Distinguish assumptions and unanswered questions from confirmed facts.
- Create any supporting files or folders needed for the requested documentation. Keep them inside the resolved project folder unless the user explicitly requests another destination.
- When related documents already exist, choose whether to extend an existing document or create a focused companion based on the user's request and the existing organization. Preserve unrelated content; do not silently overwrite, delete, or reorganize existing docs.
- Use relative links between related documents when they improve navigation. Update an existing index when appropriate; create an index only when it helps navigate a group of documents.

## Verify and report

Confirm that the saved files exist under the resolved project folder, their content matches the request, and any local links resolve. For rendered formats, use the available format-specific creation and verification workflow.

Briefly report what was created or updated and its full destination path. Link to the saved document when the environment permits it.
