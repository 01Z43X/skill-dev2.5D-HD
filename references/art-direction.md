# Art Direction and Pixel-Art Rules

- HD-2D di sini berarti lingkungan 3D dengan karakter/VFX pixel-art 2.5D, bukan sekadar pixelated post-processing.
- Gunakan 16-bit anime RPG visual language: siluet jelas, palet terkontrol, clusters 2–3 px pada aset karakter sesuai skala sumber.
- Avatar logical grid 32x40; environment textures umumnya 64x64 chunky; ground/water grid 16px. Verifikasi aset aktif sebelum resampling.
- Canvas sprite: `imageSmoothingEnabled=false`; WebGL texture: nearest sampling.
- `NearestMipmapNearestFilter` memerlukan mipmap valid. Jangan mengaktifkannya tanpa generate/verify mipmaps.
- Hindari linear filtering pada sprite pixel-art, blur, grain/noise acak, chromatic aberration, dan bloom menyeluruh.
- Bayangan cool purple/blue slate; highlights warm cream. Outline selective, bukan stroke seragam.
- Wajah harus tetap terbaca di gameplay FOV dan jarak kamera yang benar-benar digunakan.
- Perubahan gaya wajib konsisten pada Hero, NPC, monster, equipment, portrait, VFX, dan texture yang terkait.
