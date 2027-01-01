# Workflow: Release QA

- Build/typecheck/lint where configured.
- Launch the app in a supported browser.
- Confirm scene startup and asset loading.
- Test relevant input, camera, character movement, combat, UI, and interactions.
- Resize viewport and inspect responsive behavior.
- Inspect console/network errors.
- Compare visual baseline where available.
- Check memory/resource cleanup after scene transitions.
- Report PASS/FAIL/NOT TESTED and attach only evidence actually captured.
