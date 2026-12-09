# Somba Opu — Dokumenter Budaya Makassar, Projection Mapping & Media Pendidikan

Paket portal dokumenter budaya Makassar, dek presentasi **Tugas Akhir — Media Pendidikan**, simulasi **Projection Mapping 16:9 (Full HD 60fps)**, serta koleksi aset vektor SVG & ilustrasi asli untuk melestarikan narasi sejarah Benteng Somba Opu dan Kerajaan Gowa-Tallo.

## Komponen Utama Proyek

| File | Format / Peran | Deskripsi |
| :--- | :--- | :--- |
| `index.html` & `styles.css` | Portal Dokumenter Web | **Website Dokumenter Budaya Makassar** bergaya editorial arsip (film grain halus, timecode, ornamen tenun *Lipa Sabbe*, siluet *Balla Lompoa*, garis sutra & pita ombak marun-emas). Memuat prolog falsafah Makassar, 6 babak dokumenter sejarah interaktif, Teater Projection Mapping 16:9 tertanam, tautan & kartu khusus menuju Presentasi Tugas Akhir, serta Sistem Identitas Visual (salin hex palet + spesimen tipografi `Gissera`, tanpa galeri unduhan). |
| `presentasi.html` | Dek Presentasi Web (10 Slide) | **Presentasi Tugas Akhir — Media Pendidikan** (*"SOMBA OPU: Media Pendidikan Budaya Makassar Berbasis Dokumenter & Projection Mapping"*). Lengkap dengan navigasi keyboard (`←`/`→`/`Spasi`), Catatan Presenter (`N`), Grid Ikhtisar Slide (`G`), Layar Penuh (`F`), demonstrasi langsung `projection-demo.html` di Slide 08, serta bekerja 100% offline. |
| `projection-demo.html` | HTML5 Canvas 16:9 (`1920×1080`) | **Simulasi Projection Mapping Sinematik (8 babak, 53 detik loop, 60fps)** dengan *motion graphics* bergaya dokumenter budaya Makassar: transisi *gold-leaf diamond shutter*, sinar volumetrik (*god-rays*), kaustik cahaya air laut, *wireframe scanlines* arsitektur *Balla Lompoa*, jalur cahaya niaga rempah, gelombang akustik *Ganrang* & jejak kipas *Pakarena*, tebasan cahaya korona surya Prajurit Gowa, *kinetic typography* `Gissera`, serta fitur kontrol HUD (`1–8`, `Spasi`, `F`, & ekspor 1080p). |
| `user-assets-bundle.js` | Offline Asset Bundle | Bundel data URI untuk font `Gissera` dan 6 ilustrasi PNG asli agar `projection-demo.html` berjalan mulus tanpa kendala CORS saat dibuka secara lokal (`file://`). |
| `preview.html` | Pratinjau Vektor | Halaman pratinjau ringkas koleksi aset vektor SVG. |

## Daftar Aset Ilustrasi & Vektor

| File | Rasio / Ukuran | Kegunaan |
| :--- | :--- | :--- |
| `user-assets/Rumah adat.png` | Ilustrasi PNG | Rumah adat *Balla Lompoa* Makassar (Hero, Babak I, Scene 02 & 05) |
| `user-assets/Perahu.png` | Ilustrasi PNG | Kapal layar tradisional Makassar (Babak II, Scene 03 & 04) |
| `user-assets/Burung.png` | Ilustrasi PNG | Formasi siluet burung terbang untuk kedalaman langit & transisi |
| `user-assets/Siluet Orang 1–3.png` | Ilustrasi PNG | Formasi tiga prajurit Gowa pada Babak VI & Scene 07 |
| `user-assets/Pakarena-Original.png` & `Pakarena-Pose-1..3.png` | Ilustrasi PNG Transparan | 4 pose karakter Tari Pakarena (Pose Asli, Salam, Ayunan, Putaran) pada Babak V, Slide 6–7, & koreografi Scene 06 proyektor |
| `svg/01-benteng-somba-opu.svg` | 16:9 (`1920×1080`) | Scene utama Benteng Somba Opu (palet marun-hitam-emas Somba Opu) |
| `svg/02-kapal-pinisi-makassar.svg` | 16:9 (`1920×1080`) | Scene maritim Kapal Pinisi 7 layar, bulan & kompas emas, 3 layer ombak parallax |
| `svg/03-sultan-hasanuddin-prajurit.svg` | 16:9 (`1920×1080`) | Scene heroik Sultan Hasanuddin (*Passapu*, *Badik*, panji) & formasi prajurit Gowa |
| `svg/04-ornamen-motif-makassar.svg` | 16:9 (`1920×1080`) | Kit bingkai sudut ornamen Makassar, pembatas, & medali transisi scene |
| `svg/05-poster-instagram-somba-opu.svg` | 9:16 (`1080×1920`) | Poster / sampul vertikal Instagram Reels & Story |
| `svg/06-pertunjukan-tari-pakarena.svg` | 16:9 (`1920×1080`) | Scene pertunjukan Tari Pakarena (*Baju Bodo* & kipas) + penabuh *Ganrang* |
| `svg/07-pasar-rempah-somba-opu.svg` | 16:9 (`1920×1080`) | Scene pasar tradisional Somba Opu (lentera, kios, karung rempah, timbangan emas) |
| `svg/08-transaksi-rempah-di-laut.svg` | 16:9 (`1920×1080`) | Scene niaga maritim & transaksi rempah-rempah di laut Makassar |

## Sistem Identitas Visual (Palet Warna & Tipografi)

- **Font Utama:** `Gissera` (`fonts/Gissera.otf` & `fonts/Gissera.ttf`) dipadukan dengan tipografi *editorial serif* untuk kutipan/narasi budaya serta monospasi untuk penanda waktu arsip (*timecode*).
- **Deep Burgundy:** `#310812` — nuansa bata Benteng Somba Opu & latar dokumenter malam.
- **Pure Black:** `#000000` — ruang gelap kontras tinggi untuk proyeksi.
- **Royal Maroon:** `#7D1329` — marun bangsawan Gowa & kilau tenun sutra *Lipa Sabbe*.
- **Antique Gold:** `#C59553` — simbol kejayaan rempah, timbangan emas, & filigri adat.
- **Warm Cream Highlights:** `#F3DEC0` & `#FFF6E8` — sorotan cahaya sutra & keterbacaan teks.

## Cara Menggunakan & Menjalankan Secara Lokal

1. Buka `index.html` langsung di peramban (Chrome/Edge/Firefox) untuk menjelajahi **Portal Dokumenter Budaya Makassar**, 6 babak sejarah interaktif, dan Teater Proyektor tertanam.
2. Klik **Presentasi Tugas Akhir** di bilah navigasi atau kartu bagian Tugas Akhir (atau buka `presentasi.html` secara langsung) untuk menjalankan dek sidang 10 slide:
   - `→` / `Spasi`: slide berikutnya, `←`: slide sebelumnya
   - `N`: tampilkan/sembunyikan Catatan Presenter
   - `G`: buka Grid Ikhtisar Slide untuk melompat ke slide mana saja
   - `F`: masuk/keluar mode layar penuh
3. Buka `projection-demo.html` untuk pemutaran layar penuh 16:9 dengan tombol `1–8` (pindah babak), `Spasi` (jeda/putar), dan `F` (layar penuh).

## Tips Produksi Lanjutan (After Effects / Illustrator / Resolume)

1. **Pisah Layer Otomatis di Illustrator → After Effects:**
   - Buka file `.svg` di Adobe Illustrator → klik menu panel Layers → **Release to Layers (Sequence)** → simpan sebagai `.ai`, lalu impor ke After Effects sebagai *Composition - Retain Layer Sizes*.
2. **Ide Animasi Cepat per Scene:**
   - **Benteng Somba Opu:** Putar perlahan cincin `#layer-celestial-rays`, lalu beri efek *Glow* pada lengkungan cahaya di `#layer-main-gate`.
   - **Kapal Pinisi:** Gerakkan `#layer-waves-back`, `#layer-waves-mid`, dan `#layer-waves-front` secara horizontal dengan kecepatan berbeda, disertai gerak naik-turun ±2° pada `#layer-pinisi-ship`.
   - **Sultan Hasanuddin:** Putar `#layer-hero-halo` perlahan di belakang siluet, lalu munculkan `#layer-warriors-left` / `#layer-warriors-right` secara berurutan.
   - **Ornamen Makassar:** Nonaktifkan `#layer-bg-dark` atau gunakan *blending mode* **Screen / Add** di Resolume/AE, serta animasikan *Scale* pada `#layer-transition-medallion` sebagai transisi antar babak.
