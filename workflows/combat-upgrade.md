# Workflow: Combat Upgrade

1. Trace input → combat state → animation pose → hitbox → damage → VFX/audio → recovery.
2. Verify the active `me.jurus` mapping and function contracts.
3. Define timing windows and cancel/interrupt rules.
4. Implement one move or one bounded fix.
5. Verify all relevant directions and movement states.
6. Test hit, miss, blocked, interrupted, and repeated activation paths.
7. Check hitstop, camera shake, VFX alignment, and cleanup.
