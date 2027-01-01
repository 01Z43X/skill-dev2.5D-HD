# Three.js/WebGL Performance

## Measure first
Capture representative scenes and record FPS/frame time, CPU/GPU bottleneck evidence, draw calls, triangle count, texture memory, shader compilation stalls, and asset load time where tools permit.

## Common high-value checks
- Reuse materials/geometries/textures; instance repeated static props when beneficial.
- Avoid creating vectors, arrays, materials, or geometries every frame without need.
- Dispose resources and remove listeners when objects leave the scene.
- Limit shadow casting to important objects; tune shadow map size and camera bounds.
- Reduce overdraw and excessive transparent layers.
- Use LOD/culling for distant detail where appropriate.
- Batch repeated environment assets carefully; preserve unique interactions/collision.
- Compress and size textures for target devices; avoid loading full-resolution assets unnecessarily.
- Check shader variants and postprocessing passes.
- Avoid synchronous asset work on the main thread when it causes visible stalls.
- Handle resize, device pixel ratio, context loss, and mobile GPU limits.

Never optimize by deleting important gameplay cues or degrading all materials globally without a measured reason.
