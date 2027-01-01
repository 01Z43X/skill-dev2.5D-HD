# DESIGN.md — Lembah Sekar

Dokumen ini adalah sumber kebenaran art direction. Jangan menggantinya dengan tren visual generik.

## Identitas

Medieval Fantasy × Anime RPG × HD-2D Diorama. Dunia sepenuhnya 3D; karakter, efek, dan elemen tertentu memakai pixel-art 2.5D yang tajam. Suasana emosional, magis, hangat pada sumber cahaya, dan tetap memiliki bayangan Neutral-Cool.

## Visual grammar

- Pixel clusters disengaja, bukan noise.
- Siluet mudah dibaca dari gameplay camera.
- Material berbeda punya karakter berbeda: kayu, batu, plaster, atap, tanah, air, logam, kain.
- Detail lingkungan memperkuat fungsi tempat dan cerita.
- Variasi bangunan mengikuti fungsi, budaya, dan topografi.
- Gunakan depth dan lighting untuk rasa diorama tanpa mengaburkan pixel edges.

## Palette and lighting

- Neutral-Cool sebagai baseline.
- Bayangan cenderung slate biru/ungu; highlight hangat krem.
- Api, lampion, jendela, dan sumber magis boleh memberi warm accents lokal.
- Jangan membuat seluruh scene oranye saat malam.
- Hindari pure-white bloom dan saturasi berlebihan.
- Parameter numerik wajib dibaca dari file graphics aktif; nilai historis bukan izin untuk overwrite.

## Character

Hana adalah focal character. Wajah, mata, rambut, ahoge, armor, senjata, dan pose harus terbaca pada gameplay camera. Gaya chibi hanya diterapkan bila diminta dan harus konsisten lintas karakter.

## World

Jalan mengarahkan pemain, pintu bangunan terhubung ke ruang yang dapat diakses, dan props tidak menghalangi navigasi. Material tanah mengikuti konteks geografis. Tidak boleh ada bangunan yang tampak sekadar ditempel tanpa fondasi atau hubungan dengan lingkungan.

## UI

UI harus terasa berasal dari dunia Lembah Sekar, tetapi tetap jelas dan mudah digunakan. Jangan menambahkan ornamen Medieval yang mengurangi keterbacaan atau menutupi gameplay. Gunakan hierarchy yang sesuai dengan fungsi, bukan template dashboard.

## Motion and VFX

Animasi memiliki anticipation, action, impact, aftermath, recovery. VFX mengikuti arah karakter dan ruang dunia. Pixel edges tetap tajam. Efek besar harus memiliki alasan gameplay dan tidak boleh menutupi telegraph musuh atau posisi pemain.

## Intentional exceptions

Elemen yang secara sadar melanggar aturan minimalis (misalnya ornate frame, glow magis, dekorasi UI, efek dramatis) boleh dipertahankan bila mendukung identitas, keterbacaan, atau cerita. Catat alasan dan lokasi implementasinya di sini.
