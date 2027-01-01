# Avatar and Samurai Combat Contracts

Semua dimensi dan signature di bawah adalah referensi kontrak historis. Cocokkan dengan source aktif sebelum mengedit.

## Sprite contracts
- `hero(dir,pose,eks,item)`: 32x40; `tex(W,H,c,gl.NEAREST)`; periksa `heroCanvas`, `window.__c`, `badanHana`.
- `wargaSprite(k,dir,pose,eks,item)`: 64x80; `g.scale(2,2)`; logical 32x40; return `tex(W2,H2,c,gl.NEAREST)`.
- `rakit(...)`, `berpedang(...)`: 56x52; body offset +12,+12.
- `HALUS_WARGA`/`halus`: upscale 2x ke 112x104 bila masih diperlukan untuk face alignment.
- Direction order `['down','side','side','up','sdepan','sdepan','sblk','sblk']`.
- `balik = arah==2||arah==5||arah==7`; `cermin = balik||arah==3`.

## Character proportions
Historical reference: head 16x15 (r=6), torso front/back width 12, side width 10, legs width 4, NPC trouser hip y=29. Verify actual canvas coordinates before changing.
- Far-side arms/legs render behind torso where required.
- `sdepan`/`sblk` should be pixel-native; avoid pixel-warp via `getImageData`.
- Keep equipment aligned in all 8 directions.
- Helmet/visor must not obscure eyes unless explicitly intended.
- Direction-specific footwear and cloak behavior must remain coherent.

## Seven move identities
0. Kesa-giri — diagonal downward cut.
1. Gyaku-kesa — reverse upward diagonal.
2. Iai Battōjutsu — low Iai stance, handle flash, horizontal draw, Chiburi/Zanshin.
3. Kaze-giri — waki-gamae and wide two-hand wave.
4. Senpū-zan — low horizontal spinning katana.
5. Shunpo Iai — low crouch, flash, dash, Zanshin.
6. Tenchi-zan — overhead raise followed by downward thrust.

## Timing and pose
- Maintain anticipation → attack → follow-through → Chiburi/Zanshin → recovery.
- Historical attack easing: `1-(1-t)^3.8`; shortest-angle interpolation for rotations.
- Preserve two-hand grip and Iaido off-hand koiguchi position where applicable.
- Keep head/torso rigidity and limb deformation within existing sprite contract.
- Hitstop only on confirmed hit; preserve base position before applying shake.
- Synchronize hitbox, damage, audio, animation, and VFX.
