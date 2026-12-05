---
name: react-foldyyy
description: Build or extend React pages and feature sections using Jenifer's modular folder convention with index.jsx and styles.css, feature assembly entries, and thin page entries. Apply when implementing React UI in this workflow.
---

# React foldyyy

Use this convention for new React UI. Preserve an explicit project or user override. Do not reorganize unrelated existing code merely to match it.

## Folder ownership

```text
<ui-root>/
├── pages/
│   └── <page>/index.jsx
├── features/
│   └── <feature>/
│       ├── index.jsx
│       ├── styles.css
│       └── <section>/
│           ├── index.jsx
│           └── styles.css
└── shared/
    ├── services/
    └── base/
```

Use lowercase snake_case for feature and section folders. Use PascalCase for React components. In the Rapp Builder rewrite, `<ui-root>` is `builder/frontend/builder/src/rewrite`.

- Each section owns its JSX in `index.jsx` and imports its sibling `styles.css`. Put static styles in CSS, not JSX style objects.
- The feature's `index.jsx` assembles its sections and coordinates feature-level behavior. Its `styles.css` owns only the feature layout when that layout needs styles.
- Page entries import feature entries. Keep page files thin and leave section markup in the owning feature.
- Add a section folder when it has a distinct UI or behavior responsibility. Do not create a directory for every DOM wrapper or split a readable component into trivial forwarding components.
- Create CSS, hooks, helpers, and other support files only when used. Do not create empty placeholders or speculative abstractions.

## Boundaries

Keep section-specific behavior near its section. Lift state to the nearest common owner when multiple sections consume it. Share code only after a real second consumer needs it.

Use the project's design-system components and color tokens. Scope CSS to the feature or section. Avoid global selectors and overrides that alter unrelated screens.

Use shared service files for API initialization. Keep reusable HTTP mechanics under `shared/base`, not inside `shared/services`. Keep React Query options with the relevant API initialization when that is the project's established convention.

Keep long-lived UI, such as Builder's shared chat/composer, under a persistent layout owner when it must survive navigation. Home composition must not introduce a separate chat instance for every visual mode.

## Completion

Verify the page imports the feature and the feature imports each implemented section. Check the actual route, responsive layout, and relevant behavior tests. Use existing JSX support or make the smallest necessary build configuration adjustment. Do not migrate JSX files to TSX without the user's agreement.
