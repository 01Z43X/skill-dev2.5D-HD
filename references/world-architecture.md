# World Architecture and Environment

## Spatial logic
- Tentukan area, fungsi, landmark, navigational loop, entry/exit, sightlines, dan gameplay beats sebelum menaruh props.
- Jalan memiliki konektivitas nyata, lebar yang konsisten, junction yang terbaca, dan clearance untuk karakter.
- Pintu, tangga, jembatan, gerbang, dan platform harus terhubung ke permukaan yang dapat dicapai.
- Bangunan yang saling berhadapan harus punya orientasi pintu/fasad yang masuk akal terhadap jalan dan ruang publik.
- Hindari jalan yang berakhir pada dinding, props yang menghalangi pintu, vegetasi di tengah jalur, atau collider yang tidak sesuai visual.

## Architecture
Variasikan massing, roofline, footprint, material, fungsi, dan detail. Kandidat: rumah, toko, blacksmith, inn, gudang, kuil, gerbang, menara, jembatan, kios, sumur, shrine, workshop. Jangan membuat semua bangunan dari satu template dengan recolor.

## Ground and terrain
- Material tanah mengikuti konteks: cobbled road, rocky dirt path, natural soil courtyard, damp soil, riverbank, waterfall approach, grass, mud, stone steps.
- Transisi material harus punya batas/gradient alami dan tidak menutup collision/navigation.
- Terrain, foundation, road, stairs, and building floor harus memiliki elevasi konsisten.

## Defect checklist
Periksa Z-fighting, floating objects, intersecting meshes, normals, UV seams, stretched textures, clipping, collision mismatch, missing shadows, excessive shadow acne, light leaks, inaccessible entrances, duplicate props, and draw-call hotspots.
