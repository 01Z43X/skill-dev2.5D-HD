# Workflow: Audit First

1. Read project instructions, `DESIGN.md`, package manifest, and source tree.
2. Identify actual entry point, scene/render loop, assets, input, avatar, combat, UI, and build.
3. Verify historical function signatures, globals, patch markers, and version notes against source.
4. Run baseline build and record existing errors.
5. Reproduce requested issue or document missing reproduction evidence.
6. Produce a prioritized findings list: severity, root cause, affected files, risk, recommended minimal fix.
7. Do not edit until the scope is clear; for ambiguous destructive changes, ask.
