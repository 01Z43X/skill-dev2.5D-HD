# Texture v90 / Graphics v84 Reference Notes

Treat these as historical target references; inspect active code before changing values.

## Texture
- 64x64 chunky building textures: carved stone, wood, roof tiles, Tudor plaster, church details.
- 16px ground/water grid.
- Bayer 2x2 dithering where appropriate; grass has controlled value layers.
- Nearest filters for crisp pixel-art; anisotropy only where it improves oblique surfaces without changing intended pixel character.
- Check seamless tiling, UV scale, texture color space, alpha handling, and mipmap generation.

## Lighting
Historical values:
- Day sun `0xfff5e2`, sky `0x9ccbe6`, hemi `0xc6ddff / 0x4b5d4c`.
- Sunset 16:00–19:15 sun `0xffb26b`, sky `0xd99a86`, cool shadows.
- Night moon `0x90b2f2`, hemi `0x5270b8 / 0x2e455c`, background `0x1c284e`; warm local lights only from fires/lanterns/windows.
- FOV 33; fog 68–155; rain 56–135; snow 28–68; low fog z48–95 at .05.
- Exposure 1.18; bloom smoothstep .80–1.05; AO .38; tiltshift .22; DoF .28; FXAA clamp -4..4; PCFSoftShadowMap.

Do not paste these constants blindly. Verify current renderer, tone mapping, color space, postprocessing chain, camera, and performance budget. Avoid stacking duplicate postprocessing passes.
