# Project Rules

## Goal

Create one Codex-compatible v2 animated pet that reflects Jiang Zhiyuan's engineering-oriented working style.

## Structure

- `work/<pet-id>/`: generation prompts, decoded rows, deterministic intermediates, and QA evidence.
- `outputs/<pet-id>/`: user-facing pet package and selected QA previews.
- `Abstract.md`: concise handoff summary; keep it out of Git.

## Naming

- Use lowercase kebab-case for pet IDs and generated directories.
- Use the state names emitted by the `hatch-pet` workflow for animation assets.
- Do not place temporary assets directly in the workspace root.

## Validation

- The final spritesheet must be `1536x2288`, use `192x208` cells, and pass the bundled v2 atlas validator.
- `pet.json` must declare `spriteVersionNumber: 2`.
- Keep deterministic QA evidence for frame structure, chroma cleanup, all 16 look directions, continuity, and final visual review.

## Safety and cleanup

- Do not delete intermediates or generated source images without explicit user approval.
- Do not modify secrets, CI/CD, system configuration, or Git history.
- Do not commit or push. `Abstract.md` and generated pet artifacts are local-only.
