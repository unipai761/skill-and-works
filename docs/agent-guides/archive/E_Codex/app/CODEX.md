# Photo Manager App Rules

## Project Goal

Build a local-first photo management app for a personal photo library.

Core capabilities:
- Find photos by natural-language descriptions.
- Find visually similar photos.
- Classify photos into useful groups.
- Keep user photos private by default.

## Product Constraints

- Default mode is local-first: do not upload original photos or metadata to any external service unless the user explicitly enables that provider.
- Do not store API keys, tokens, or passwords in source code, commits, logs, or `Abstract.md`.
- Any external AI provider integration must be isolated behind a provider adapter and disabled by default.
- Original photo files should not be copied into the repository. The app may index selected files through browser file handles, metadata, thumbnails, and derived embeddings.
- If persistent local storage is used, prefer IndexedDB for browser metadata and thumbnails.

## Directory Convention

Use this structure when implementation starts:

- `src/app/`: app shell, routing, global state composition.
- `src/components/`: reusable UI primitives and shared visual components.
- `src/features/library/`: import, grid, selection, photo detail, and batch actions.
- `src/features/search/`: text search UI and search-ranking logic.
- `src/features/similarity/`: visual feature extraction and similar-photo workflow.
- `src/features/classification/`: category suggestions, albums, and clustering UI.
- `src/features/settings/`: local privacy settings and optional AI provider settings.
- `src/lib/image/`: image decoding, thumbnails, perceptual hash, color histograms, and feature extraction.
- `src/lib/storage/`: IndexedDB schema and persistence helpers.
- `src/lib/text/`: tokenization, query matching, and caption/tag normalization.
- `src/styles/`: design tokens and global CSS.
- `public/`: static assets that are intentionally part of the app.
- `tests/`: unit or browser tests when added.

## Naming Rules

- React components use `PascalCase.tsx`.
- Hooks use `useThing.ts`.
- Utility modules use `kebab-case.ts` or domain-specific names such as `image-features.ts`.
- Feature-local files stay inside their feature folder unless shared by at least two features.
- Generated screenshots, traces, and temporary QA files stay outside the repo unless explicitly requested.

## Implementation Rules

- Prefer React + Vite + TypeScript for the app shell.
- Keep `App` as composition glue; feature logic belongs in feature modules.
- Use browser-native APIs first for local file access, image decoding, canvas analysis, IndexedDB, and drag/drop.
- Similar-image search should start with deterministic local features: perceptual hash, color histogram, aspect ratio, and brightness/contrast descriptors.
- Text search should rank over filename, user tags, generated local descriptors, categories, dates, and optional AI captions.
- Optional AI captioning must be provider-based and user-enabled. Do not add real credentials or `.env` changes without explicit approval.
- Avoid placeholder-only controls. If a control is visible, it should update real local UI state or clearly be disabled.

## Verification

After implementation changes, run the relevant checks:

- `npm run lint`
- `npm run test`
- `npm run build`
- Browser smoke test: app loads, import flow renders, search filters results, similarity selection changes results, and classification filters update the grid.

If a command is unavailable because the scaffold has not been created yet, note that in `Abstract.md`.

## Git And Local Notes

- `Abstract.md` is local handoff documentation and must not be committed.
- Do not delete files, rewrite git history, modify `.env`, change CI/CD, push, deploy, or install global dependencies without explicit user approval.
