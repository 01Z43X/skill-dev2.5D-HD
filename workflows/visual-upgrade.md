# Workflow: Visual Upgrade

1. Read `DESIGN.md` and current material/texture/lighting implementation.
2. Capture baseline screenshots from gameplay camera.
3. Identify the visual issue and the smallest relevant subsystem.
4. Preserve pixel density, nearest sampling, palette, and silhouette.
5. Change one visual dimension at a time.
6. Compare before/after at native display scale and gameplay distance.
7. Check overdraw, bloom, fog, shadows, texture memory, and mobile GPU cost.
8. Run Anti-Slop Design Read and Delivery Gate for UI/composition changes.
