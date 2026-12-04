# CAD Workspace Rules

## Structure

- `text-to-cad/`: third-party `earthtojake/text-to-cad` source and its local environment.
- `input/`: immutable copies of user-provided drawings and reference images.
- `work/`: editable DWG/DXF intermediates and drafting scripts.
- `output/`: final deliverables; never overwrite the user's source file.
- `review/`: rendered previews, entity reports, and validation evidence.
- `Abstract.md`: Codex task handoff summary; keep it out of Git commits.

## Conventions

- Keep third-party source changes separate from workspace-level notes.
- Use the repository's documented setup and verification commands.
- Use millimeters and preserve model-space geometry at 1:1 unless the source drawing proves otherwise.
- Put new dimensions and annotation geometry on dedicated layers; preserve existing geometry and title block.
- Use the `GDT` text style with character `X` for the counterbore symbol requested in this drawing.
- Draw the specifically requested leader arrowheads as explicit closed polylines.
- Keep source copies in `input/` read-only by convention; edit only files under `work/`.
- Do not store secrets, tokens, or credentials in files or logs.
- Do not delete files or change system-wide configuration without explicit approval.

## Verification

- Verify the repository setup using its documented smoke test or help command.
- Validate drawing units, extents, layers, dimension/text content, and required polyline arrowheads.
- Render the finished drawing and visually compare annotation placement with the supplied target image.
- Record the exact installation result and any remaining manual steps in `Abstract.md`.
