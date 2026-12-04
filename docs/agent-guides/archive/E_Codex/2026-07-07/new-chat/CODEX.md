# CODEX.md

## Workspace Purpose
- This directory is for Codex-assisted research and small deliverables.
- Keep exploratory notes, scripts, and temporary files in `work/`.
- Keep user-facing deliverables in `outputs/`.

## Naming And Structure
- Use clear English file names for generated artifacts.
- Use Markdown for research summaries unless another format is requested.
- Do not place secrets, tokens, or credentials in any file.

## Verification
- For research deliverables, verify that cited sources are reachable and record source URLs.
- For local file changes, confirm created files exist before final response.

## Local Summary
- Create or update `Abstract.md` after each task with bullet-point notes about completed work.
- `Abstract.md` is a local task summary and should not be uploaded to git.

## Skill Inventory
- Keep `outputs/installed_skills_guide.md` updated whenever a skill is installed, updated, removed, or its intended use changes.
- The guide should record the skill name, source repository, main purpose, when to use it, and any operational notes.
- Prefer explicit skill names in examples so future conversations can route tasks reliably.

## Skill Updates
- When updating installed skills from GitHub, always back up the currently installed version before replacing it.
- Store old skill versions under a timestamped backup directory before any update writes to `C:\Users\33877\.codex\skills`.
- After updating, verify that each updated skill still contains `SKILL.md` and any required support directories.
- Update `outputs/installed_skills_guide.md` with the update date, source repository, and notable operational changes.
- Do not modify `.env`, secrets, tokens, global dependencies, or system configuration while updating skills unless the user explicitly approves that specific action.
