# Somba Opu — Vector Asset Kit (SVG)

Paket aset vektor modern minimalis dengan kontras tinggi, dirancang khusus untuk **Projection Mapping (16:9)** dan **Video/Cover Instagram Reels (9:16)**.

## Daftar File Aset

| File | Rasio / Ukuran | Kegunaan |
| :--- | :--- | :--- |
| `svg/01-benteng-somba-opu.svg` | 16:9 (`1920×1080`) | Scene utama Benteng Somba Opu (gerbang, dinding bata, atap tradisional, meriam) |
| `svg/02-kapal-pinisi-makassar.svg` | 16:9 (`1920×1080`) | Scene maritim Kapal Pinisi 7 layar, bulan & kompas emas, 3 layer ombak parallax |
| `svg/03-sultan-hasanuddin-prajurit.svg` | 16:9 (`1920×1080`) | Scene heroik Sultan Hasanuddin (Passapu, Badik, tombak panji) & formasi prajurit Gowa |
| `svg/04-ornamen-motif-makassar.svg` | 16:9 (`1920×1080`) | Kit frame, sudut ornamen Makassar, divider, & medali transisi scene |
| `svg/05-poster-instagram-somba-opu.svg` | 9:16 (`1080×1920`) | Poster / cover video Instagram Reels & Story (tipografi dapat langsung diedit) |
| `svg/06-pertunjukan-tari-pakarena.svg` | 16:9 (`1920×1080`) | Scene pertunjukan Tari Pakarena (kipas & Baju Bodo) + penabuh Ganrang & gelombang ritme |
| `svg/07-pasar-rempah-somba-opu.svg` | 16:9 (`1920×1080`) | Scene pasar tradisional Somba Opu (lentera, kios, karung rempah, timbangan emas, pedagang) |
| `svg/08-transaksi-rempah-di-laut.svg` | 16:9 (`1920×1080`) | Scene niaga maritim & transaksi rempah-rempah di laut (2 kapal niaga, sampan, jalur rempah-emas) |
| `index.html` & `styles.css` | Responsive Web | **Website utama project Somba Opu** (Hero bergaya gambar 2, Linimasa interaktif, Teater Proyektor tertanam, Galeri & Unduh Aset, Palet Warna) |
| `projection-demo.html` | 16:9 (`1920×1080`) | **Contoh video animasi proyektor (8 scene, 53 detik, loop 60fps)** + tombol **Export Video (1080p)** |
| `preview.html` | — | Halaman galeri ringkas untuk melihat semua aset SVG |

## Palet Warna Utama & Tipografi (Sesuai Referensi User)

- **Font Utama:** `Gissera` (`fonts/Gissera.otf` & `fonts/Gissera.ttf`)
- **Deep Burgundy:** `#310812`
- **Pure Black:** `#000000`
- **Royal Maroon / Crimson:** `#7D1329`
- **Antique Gold:** `#C59553`
- **Aset User Terintegrasi (`user-assets/`):** `Burung.png`, `Perahu.png`, `Rumah adat.png`, `Siluet Orang 1.png`, `Siluet Orang 2.png`, `Siluet Orang 3.png`

## Tips Animasi (After Effects / Illustrator / Resolume)

1. **Pisah Layer Otomatis di Illustrator → After Effects:**
   - Buka file `.svg` di Adobe Illustrator → klik menu panel Layers → **Release to Layers (Sequence)** → simpan sebagai `.ai`, lalu import ke After Effects sebagai *Composition - Retain Layer Sizes*.
2. **Ide Animasi Cepat per Scene:**
   - **Benteng Somba Opu:** Putar perlahan cincin di `#layer-celestial-rays`, lalu beri efek *Glow* pada lengkungan cahaya di `#layer-main-gate`.
   - **Kapal Pinisi:** Gerakkan `#layer-waves-back`, `#layer-waves-mid`, dan `#layer-waves-front` secara horizontal dengan kecepatan berbeda, dan beri sedikit animasi naik-turun + rotasi ±2° pada `#layer-pinisi-ship`.
   - **Sultan Hasanuddin:** Putar `#layer-hero-halo` perlahan di belakang siluet, dan munculkan `#layer-warriors-left` / `#layer-warriors-right` secara berurutan.
   - **Ornamen Makassar:** Matikan `#layer-bg-dark` atau gunakan blending mode **Screen / Add** di Resolume/AE. Gunakan *Scale* pada `#layer-transition-medallion` sebagai transisi antar adegan.
   - **Poster Instagram:** Teks judul (`SOMBA OPU`), subtitle, dan handle `@SOMBAOPU.PROJECT` masih berupa elemen `<text>` SVG sehingga bisa langsung diganti di Illustrator, Figma, atau Inkscape.
