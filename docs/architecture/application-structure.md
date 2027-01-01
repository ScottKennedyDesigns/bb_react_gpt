# Application structure

**Status:** Proposed target structure for implementation; no directories or application files are created by this document.

## 1. Organization goals

The source tree should make the responsibilities of the site shell, documentation features, playground, content, and tests clear. Avoid creating abstractions before a feature needs them.

## 2. Proposed structure

```text
bb_react_gpt/
├── README.md
├── package.json
├── tsconfig.json
├── vite.config.ts
├── public/
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   ├── router.tsx
│   │   └── providers/
│   ├── components/
│   │   ├── layout/
│   │   ├── navigation/
│   │   └── shared/
│   ├── features/
│   │   ├── documentation/
│   │   ├── foundations/
│   │   ├── component-library/
│   │   ├── playground/
│   │   └── search/
│   ├── content/
│   │   ├── foundations/
│   │   ├── components/
│   │   ├── patterns/
│   │   └── guidelines/
│   ├── styles/
│   └── main.tsx
├── tests/
│   ├── unit/
│   └── e2e/
└── docs/
    ├── architecture/
    └── decisions/
```

The structure is a target, not a requirement to create every directory in the first implementation commit. Add directories as their responsibilities become real.

## 3. Responsibilities

| Area | Responsibility | Must not own |
|---|---|---|
| `src/app` | Application composition, providers, route configuration | Backbase specifications |
| `src/components` | Reusable site-level UI | Component catalogue content |
| `src/features/documentation` | MDX loading/rendering and document layout | Source-of-truth token definitions |
| `src/features/playground` | Interactive examples and controls | Unverified claims of official behaviour |
| `src/features/search` | Search UI and index integration | Duplicate page content |
| `src/content` | MDX and related content metadata | Application routing implementation |
| `src/styles` | Global styles and site-level design variables | Unverified Backbase design tokens |
| `tests` | Automated validation | Production feature code |
| `docs` | Project architecture and decisions | User-facing Backbase specifications |

## 4. Content and metadata

MDX is the documentation authoring format. Typed metadata should describe the document's identity and discovery information, such as:

- Stable document identifier
- Title and description
- Section/category
- Navigation order
- Keywords
- Related document identifiers
- Source references and verification notes, where applicable

The precise schema should be designed when the first content-loading implementation is built. Do not create a speculative schema in advance of the first real content examples.

## 5. Component documentation boundaries

A component page may include:

1. Overview and intended purpose
2. Verified usage guidance
3. Verified properties and behaviour, where documented
4. Accessibility considerations supported by source material
5. Examples and playground links
6. Related documentation and source references

Missing information should be labelled as unavailable or left out. It must not be filled with guessed values.

## 6. Import and dependency boundaries

Keep MDX content imports and rendering concerns behind the documentation feature. Keep playground controls behind the playground feature. Shared UI components should receive typed data and callbacks rather than importing content files directly wherever practical.

Exact package choices and build-time MDX integration are implementation decisions to validate against current package documentation.
