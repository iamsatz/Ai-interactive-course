# AI Field Guide

A self-paced web course that teaches the vocabulary of working with AI and Claude Code, in five sections: LLM Basics, Agents, Claude Code, Git and Power User. Each concept has a one-liner, explanation, diagram, analogy, "why it matters", related terms, and (for most concepts) practice tasks. Each section adds FAQs, a quiz and common misconceptions. Progress is tracked in the browser. Deployed as a static SPA (`vercel.json` rewrites everything to `index.html`).

`README.md` is still the Vite template README. `docs/VIDEO_LESSON_PLAN.md` is a design doc for optional per-concept videos, not implemented.

## Stack

- React 19 + TypeScript + Vite 8, React Router 7
- MDX for concept content (`@mdx-js/rollup` with frontmatter via `remark-frontmatter` + `remark-mdx-frontmatter`)
- Tailwind CSS v4 (`@tailwindcss/vite`) plus CSS variables in `src/styles/tokens.css`
- framer-motion for animation
- ESLint 10 flat config (`eslint.config.js`)
- npm (`package-lock.json`)

## Commands

```bash
npm install
npm run dev       # vite (dev server, :5173 by default)
npm run build     # tsc -b && vite build -> dist/
npm run lint      # eslint .
npm run preview   # serve dist/
```

There is no test script. `npm run build` (which typechecks) plus `npm run lint` is the verification step.

## Folder map

- `src/App.tsx`: routes `/`, `/section/:sectionId`, `/resources`
- `src/pages/`: `Landing`, `SectionPage` (loads all `src/content/**/*.mdx` with `import.meta.glob`), `ResourcesPage`
- `src/content/<section>/NN-<slug>.mdx`: one file per concept. Folder name is the section id (`llm`, `agents`, `claude`, `git`, `power`)
- `src/data/sections.ts`: section list, order, accent, `conceptCount`, `nextId`
- `src/data/tasks.ts`: keyed by concept id
- `src/data/faqs.ts`, `quizzes.ts`, `confusions.ts`: keyed by section id
- `src/components/mdx/`: components used inside MDX (`ConceptSection`, `Diagram`, `Analogy`, `WhyItMatters`, `RelatedTerms`, ...)
- `src/components/diagrams/`: one diagram per concept, registered in `diagramMap` in `index.ts`
- `src/components/layout/`, `src/components/section/`: nav, aside, guided next, tasks, confusions
- `src/context/`, `src/hooks/`: concept context and progress
- `src/styles/tokens.css`: colors (one accent per section), type scale

## Adding a concept

1. Add `src/content/<section>/NN-<slug>.mdx`. Frontmatter: `id`, `term`, `category` (section id), `order`, `oneLiner`, `analogy`, `whyItMatters`, `related`. Wrap the body in `<ConceptSection id=... term=... category=... oneLiner=...>`.
2. Bump `conceptCount` for the section in `src/data/sections.ts` (shown on the landing page).
3. Add a diagram component and register it in `src/components/diagrams/index.ts`; without one, `<Diagram />` shows a dashed placeholder.
4. Add tasks under the concept id in `src/data/tasks.ts` if the concept has real practice (purely conceptual ones, like Embedding, have none).

## Conventions

- Path alias `@/` maps to `src/`.
- Concept ids are kebab-case and must match across the MDX frontmatter, `<ConceptSection id>`, `related` lists and the data/diagram maps.
- Use the section accent variables (`--accent-llm`, `--accent-agent`, ...) rather than new colors.
