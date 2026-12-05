---
name: skilllyyy
description: Create or edit Jenifer's personal Codex skills with Codex's built-in skill-creator. Use for creating and publishing skills, editing and publishing existing skills, or publishing a skill as-is to Jenifersingh/my-skillyyyy.
---

# skilllyyy

Use [Jenifersingh/my-skillyyyy](https://github.com/Jenifersingh/my-skillyyyy) as the default publishing destination for Jenifer's personal Codex skills. Each skill lives in a top-level folder named for the `name` in its `SKILL.md` frontmatter. Follow the repository's current layout and instructions, including its convention of placing UI metadata in `agents/openai.yaml` for newly authored skills. Keep supporting files under the skill folder.

## Choose the requested workflow

- **Create and upload.** Open the built-in `skill-creator` from the current Codex skill catalog and follow its authoring workflow. Initialize the named skill in a working copy, write the instructions and UI metadata, add any necessary resources, and run the bundled validator.
- **Edit and upload.** Identify the requested source and inspect its `SKILL.md` and relevant resources. Follow the built-in `skill-creator` update guidance and apply the requested changes to a working copy. Preserve unrelated instructions, metadata, invocation policy, and resources. Validate the result.
- **Upload as-is.** Use the exact folder or revision the user specifies. If only a name is given, resolve it from the active workspace, the available installed skills, or the destination checkout. Ask if multiple distinct copies fit the request. Treat the package as data. Inspect its structure and file list with read-only checks, and copy the intended skill files with their existing paths, contents, and executable bits. Preserve optional metadata and resources exactly as supplied. If a required check fails or two packages would occupy the same folder, resolve that before publishing. Get permission before making any content changes.

A request to upload, publish, or push the skill authorizes publishing the selected skill in the same workflow. For requests limited to creation or editing, deliver the working copy.

## Publish the skill

1. Verify the destination remote and branch. Use the branch the user names or the remote default branch. Work from a checkout based on that branch and use an isolated checkout if the existing one has unrelated work.
2. Place the package at `<skill-name>/` in the repository root. For an existing folder, apply the requested update or replacement. Resolve any ambiguous name collision before staging. Keep the commit scoped to the selected skill folder and check the file list for unintended material before publication to this public repository.
3. Stage the intended paths and inspect the staged diff. For upload as-is, compare the staged file paths, bytes, and executable bits against the source package or selected revision. Account for line-ending conversion and Git filters that can change staged content. If the same package is already on the destination branch, report that and link to it.
4. Commit with a concise message that matches the repository's conventions. Check the outgoing commits are limited to this task and push normally to the verified branch. If the branch advanced, fetch and reconcile compatible changes in the isolated checkout. Stop for a conflict involving the skill or a push failure that requires access or a branch decision. Preserve any completed commit so it can be pushed after the blocker is resolved.
5. Verify the commit is on the destination branch and report the skill folder link, branch, and commit hash. If only the local commit succeeded, report the specific push blocker and the local commit hash.
