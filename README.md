# Portfolio (2025)

Personal portfolio site: project case studies, lightweight 3D and shader demos, bilingual copy (Spanish and English).

Built with **Vue 3**, **TypeScript**, and **Vite**. Motion via **GSAP** and **Lenis**, 3D via **three.js**, audio via **Howler**. GLSL is compiled through **vite-plugin-glsl**.

## Scripts

| Command             | Description                                 |
| ------------------- | ------------------------------------------- |
| `npm run dev`       | Dev server on port **3000** (`strictPort`)  |
| `npm run build`     | `vue-tsc` then production bundle to `dist/` |
| `npm run preview`   | Serve the production build locally          |
| `npm run typecheck` | Typecheck only (`vue-tsc -b`)               |

## Content

- **Projects**: `src/content/projects/{es,en}/<slug>.ts` — copy, tags, media, links. Slugs must align with `projectIds` in `src/content/projects/index.ts`.
- **Previews / listing**: `src/content/projects/previews/`.
- **Tags**: variants and labels live in `src/components/tagVariants.ts` (used by `Tag.vue` and content types).
- **Brand assets**: editable LinkedIn banner source and PowerShell export instructions live in [brand/README.md](brand/README.md).

## Stack (high level)

- Vue 3 (`<script setup>`), SCSS with shared mixins (`src/assets/styles/`)
- i18n helpers under `src/i18n/`
- WebGL / GLSL under `src/three/` where applicable

## Credits & Attribution

This portfolio is developed by **Jessie Canchola** (`jeszDev`).

It was originally inspired by and based on the work of **David Heckhoff**. I used the original project as a learning resource to understand Three.js, GLSL shaders, GSAP animations, and project architecture.

The current version includes my own modifications, new models, textures, interactions, design decisions, and additional features.

- **Original Project & Portfolio:** [David Heckhoff](https://david-hckh.com)
