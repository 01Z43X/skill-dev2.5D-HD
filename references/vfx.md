# VFX — Pixel 2.5D Samurai

- Every effect has gameplay purpose, silhouette, duration, and clear start/end.
- Use a five-beat choreography: anticipation, activation, travel/action, impact, aftermath/recovery.
- Avoid using the same circular ring, flat slash, or generic particle burst for every move.
- Katana trail: sumi/dark edge, energy layer, thin bright core, hamon detail where readable.
- Wave and dash effects must follow the local coordinate convention and character yaw; verify orientation with a debug axis before art polish.
- Avoid 45-degree snapping; use continuous rotation.
- Keep particles discrete and bounded. Avoid giant additive fog/halo that hides character, enemy telegraphs, or terrain.
- Pixel-art texture filtering must stay crisp. Mipmaps must exist before mipmap filters are selected.
- Historical VFX references: `S_SAMURAI`, `GARIS_IAI`, `KILAU_IAI`, `SUMI_RING`, `SAKURA`; verify actual definitions.
- Star/portal effects should use intentional layered geometry, not a plain cube substituted for a pixel-art motif.
- Dispose transient geometries/materials/textures and stop animation loops after effect completion.
