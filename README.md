# Lembah Sekar — Ultimate HD-2D Studio

Paket skill terpadu untuk pengembangan game Three.js/WebGL **Lembah Sekar**.

## Isi paket

- `SKILL.md` — director utama, routing spesialis, kontrak proyek, aturan perubahan, dan QA.
- `DESIGN.md` — art direction khusus Lembah Sekar; menjadi sumber kebenaran visual.
- `references/` — kontrak avatar, combat, VFX, tekstur, lighting, world building, optimasi, dan anti-slop.
- `skills/` — spesialis modular untuk gameplay, graphics, VFX, UI, debugging, QA, asset, audio, dan anti-slop.
- `workflows/` — prosedur kerja untuk audit, world building, combat, visual, bug fixing, dan release.

## Cara pakai

1. Ekstrak folder ini ke root repository game.
2. Pastikan agent coding kamu dapat membaca `SKILL.md` dan file referensi.
3. Mulai sesi baru agar instruksi skill dibaca ulang.
4. Berikan instruksi:

   `Gunakan skill Lembah Sekar Ultimate HD-2D Studio. Audit repository dahulu, lalu kerjakan target yang saya minta. Ikuti DESIGN.md dan kontrak teknis. Jangan melakukan refactor luas tanpa bukti kebutuhan.`

## Prinsip integrasi

Paket ini adalah integrasi instruksi baru yang disusun berdasarkan dokumentasi publik dua repository:
- https://github.com/majidmanzarpour/threejs-game-skills
- https://github.com/miqdadbadjuber/anti-slop

Paket ini **bukan salinan resmi atau mirror lengkap** dari kedua repository upstream. Tidak menyertakan seluruh source, helper scripts, scaffold, test harness, atau keseluruhan rule text milik upstream. Untuk memperoleh file upstream persis, instal repository aslinya secara terpisah dan tinjau lisensinya.

## Instalasi upstream opsional

Three.js Game Skills (Codex):
```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a codex -g -y
```

Anti-Slop:
```bash
npx skills add miqdadbadjuber/anti-slop
```

Jangan menginstal dua paket ke lokasi yang sama secara membabi buta. Periksa konflik nama skill dan tentukan satu director utama. Gunakan paket ini sebagai integrasi khusus proyek Lembah Sekar.
