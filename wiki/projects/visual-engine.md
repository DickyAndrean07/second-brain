---
type: project
title: Visual Engine — Browser Automation & Animation Intelligence Architecture
status: in-progress
updated: 2026-11-10
tags: [visual-engine, playwright, animation, scrollytelling, motion-capture, classification]
---

# 👁️ Visual Engine — Browser Automation & Animation Intelligence

Sistem inspeksi, eksperimen scroll, dan kecerdasan analisis animasi berbasis Playwright dan TypeScript di lingkungan Windows native (`D:\projects\visual-engine`).

Dirancang sebagai fondasi modular untuk jangka panjang:
1. **Website Replication Engine** — kemampuan menganalisis dan mereplikasi tata letak serta interaksi web.
2. **Animation Learning Engine** — pemetaan matematis perilaku animasi (CSS, GSAP, requestAnimationFrame).
3. **Video Intelligence Engine** — integrasi analitik visual dinamis.

---

## 🏗️ Status Milestones

### Milestone 1 — Browser Inspection Foundation (Selesai)
- Peluncuran browser Playwright Headed/Headless.
- Inspeksi DOM, Computed CSS, dan geometri layout (`getBoundingClientRect`).
- Navigasi scroll dasar maju dan mundur.
- Deteksi sinyal animasi awal dan ekspor artifact terstruktur.
- CLI runner dan unit test suite.

### Milestone 2A — Page Readiness & Complete Coverage (Selesai & Terverifikasi)
- Deteksi loader dan kesiapan halaman (*readiness checks*).
- Penanganan dynamic document height saat scrolling.
- Verifikasi batas bawah halaman (*verified bottom check*).
- Page mapping dan pelaporan coverage navigasi.
- Skema JSON evidence versioned (8/8 valid).
- **Catatan Benchmark**: Benchmark terhadap target eksternal `grail-app.com` mengembalikan HTTP 402 pada koneksi otomatis; dicatat jujur sebagai batas isolasi/jaringan, sementara local test suite lulus 12/12.

### Milestone 2B — Scroll Experimentation & Motion Capture (Selesai)
- Runner eksperimen scroll terstruktur dengan pergerakan terencana:
  - *Forward exploration* (scroll linear terarah).
  - *Reverse exploration* (analisis reversibilitas dan histeresis).
  - *Dwell / Pause checkpoints* (pengamatan perubahan saat scroll berhenti untuk memisahkan time-based vs scroll-driven).
  - *Speed variation* (scroll lambat vs cepat).
  - *Repeatability analyzer* (pengulangan 3x untuk mendeteksi variabilitas dan jitter).
- Instrumentasi sampling per-frame sinkron dengan `requestAnimationFrame`.
- Ekstraksi computed styles (`transform`, `opacity`, `position`, `visibility`, dll.) dan geometri.
- Format manifest dan trace output modular per-seksi (`forward-trace.json`, `reverse-trace.json`, `dwell-trace.json`, `repeatability.json`).

### Milestone 2C — Animation Behavior Classification (Selesai)
- Mesin klasifikasi berbasis aturan (rule-based) transparan tanpa ketergantungan API cloud/LLM.
- Kategori animasi terverifikasi:
  - `Static`: Konten normal tanpa gerak animasi.
  - `Sticky / Pinned`: Elemen tetap diam di viewport sepanjang rentang scroll (CSS sticky & GSAP pin).
  - `Parallax`: Elemen bergerak dengan rasio kecepatan diferensial terhadap scroll natural.
  - `Scroll Reveal`: Elemen bertransisi masuk (opacity/translate/clip-path) berdasarkan progres scroll.
  - `Scroll-Scrubbed Motion`: Animasi terikat langsung dan reversibel dengan pergerakan scroll.
  - `Discrete Scroll Trigger`: Titik scroll memicu transisi waktu independen.
  - `Time-Based Animation`: Animasi tetap berjalan saat scroll berhenti (terdeteksi via dwell test).
  - `Mixed Animation`: Kombinasi pemicu scroll dan pelambatan waktu (easing).
  - `Unknown / Insufficient Evidence`: Klasifikasi aman jika bukti tidak konklusif.
- Pemisahan ketat tri-level: **Observed** (fakta terukur) vs **Inferred** (dugaan teknis) vs **Verified** (cocok dengan ground-truth fixture).
- Evaluator confidence (`high`, `medium`, `low`, `insufficient`) berbasis kelengkapan bukti dan konsistensi multi-run.
- Generator spesifikasi animasi terstruktur dan laporan naratif Markdown (`animation-intelligence-report.md`).

### Milestone 2D — Measurement Accuracy, Interaction Intelligence & Engine Hardening (Selesai)
- **Nested Scroll Support**: Opsi `--scroll-target` untuk container terisolasi, mengukur `scrollTop` aktual dan geometri relatif.
- **Trajectory Measurement**: Pelacakan kurva scroll instan, smooth, reverse, dan interrupted.
- **Interaction Intelligence**: Recorder transisi `hover`, `leave`, dan `click` pada loopback fixtures.
- **Ground Truth Validation (278 sampel)**:
  - Max Opacity Error: $3.33 \times 10^{-7}$ (toleransi 0.05).
  - Max Geometry/Transform Error: $0\text{ px}$ (toleransi 2–3 px).
  - Missing Samples: 0.
- **Multilabel Evaluation (11 elemen)**: 16 True Positives, 0 False Positives, 0 False Negatives (100% precision & recall pada controlled fixture set).
- **Status Akhir**: **CONDITIONAL GO** untuk eksperimen rekonstruksi frontend lokal (Milestone 3).

---

## 🧪 Hasil Pengujian & Verifikasi Terkini
- **Typecheck**: `npm run typecheck` (Lulus, 0 error).
- **Build**: `npm run build` (Lulus, 0 error).
- **Automated Tests**: 14/14 lulus (0 gagal, 0 dilewati).
- **Integritas Skema**: Validasi terhadap `experiment.schema.json` (JSON Schema 2.1.0) 100% konsisten.
- **Laporan & Evidence**: `measurement-quality.json`, `classification-evaluation.json`, dan `docs/verification-2d.md`.

---

## 🧪 Verifikasi VPS (10 Nov 2026)
- Repo `https://github.com/DickyAndrean07/visual-engine.git` tersedia di `/home/ubuntu/visual-engine`; working tree bersih setelah pengujian.
- Node.js `v22.23.1`; Playwright Chromium `158.0.8127.18` terpasang di cache VPS.
- `npm run typecheck` dan `npm run build`: lulus.
- Core suite `HERMES_TEST_CHANNEL='' npm test`: 28 lulus, 2 dilewati (controlled-run fixture tidak disediakan), 0 gagal.
- Browser inspection terhadap domain milik Mas Dicky `https://dickyandrean.my.id/` berjalan dan menghasilkan evidence di `outputs/run-2026-11-10T14-18-52-771Z-VuVVyE/`; readiness ready, 12 section terpetakan, namun coverage tetap partial dengan sisa 2 px di luar viewport tersampel.
- Studio suite diuji dengan Node 26.7 karena opsi `--test-isolation=none` pada script tidak dikenali Node 22: 19/20 lulus. Tes gagal `symlink project escape is denied`; pemeriksaan di `studio/src/core/paths.ts` memakai `existsSync` sebelum `lstatSync`, sehingga symlink dangling yang targetnya belum ada tidak terdeteksi. Jangan klaim Studio suite lulus sebelum guard ini diperbaiki.

## Klarifikasi Visi Produk (11 Nov 2026)
- **Tujuan utama Visual Engine** bukan hanya memetakan web biasa, membuat daftar section statis, atau menguji akurasi piksel. Mas Dicky ingin memakainya dalam workflow orderan web yang mengambil inspirasi dari **website dengan scroll motion dan scrollytelling**: kirim URL referensi → inspeksi perjalanan visual/interaksi dan isi section → diskusi bagian yang dipakai atau diadaptasi untuk kebutuhan klien → buat mockup dan implementasi → bandingkan perilakunya dengan referensi.
- Bukti yang dibutuhkan untuk diskusi harus mempertahankan **urutan waktu dan hubungan gerak antarkomponen**: preloader hingga reveal, scroll vertikal atau wheel virtual/horizontal, pinned/transition state, reverse/dwell, serta screenshot atau klip tersinkron dengan teks/CTA dan state DOM per section. Halaman dapat punya `scrollY=0` tetapi tetap berubah karena wheel. Bedakan cakupan dokumen dari cakupan state interaksi; jangan mengaku inspeksi scrollytelling lengkap dari daftar section dan screenshot akhir saja.
- Browser langsung oleh Diva adalah **cara inspeksi manual dan diagnosis celah**, bukan pengganti otomatis tujuan Visual Engine. Belum ada keputusan menghapus, memarkir, atau merombak engine; fitur yang belum ada tetap dicatat sebagai gap, bukan dianggap sudah berjalan.

## Keputusan Alur Inspeksi & Rekomendasi Section
- Inspeksi browser tetap dikumpulkan oleh kode Visual Engine (Playwright, tanpa LLM/API key). Namun Diva **ikut mengelola proses inspeksi**: membantu menentukan URL/viewport/section dan batas sampling, menjalankan atau mengarahkan perintah inspeksi di VPS, memeriksa readiness/coverage/report/screenshot, lalu meminta inspeksi tambahan bila bukti belum cukup.
- Setelah bukti inspeksi cukup, Diva berdiskusi langsung dengan Mas Dicky di chat untuk menafsirkan struktur dan perilaku situs serta merekomendasikan section yang cocok. Keputusan akhir tetap bersama Mas Dicky.
- Untuk saat ini tidak menggunakan API key 9Router atau adapter LLM terpisah di Studio; integrasi otomatis dengan model profil Hermes ditunda.

## Referensi Inspeksi — Agrumea Farm
- **URL**: `https://www.agrumeafarm.it/en` (inspeksi publik read-only, 10 Nov 2026).
- **Visual observed**: latar krem, logo/header fixed, switch bahasa IT/EN, menu minimal; hero editorial layar penuh dengan judul besar serif, bentuk burgundy, aksen oranye, foto/animasi stoples dan ajakan “Scroll to discover”. Pada inspeksi awal Visual Engine hanya dua sampel karena halaman tidak punya scroll dokumen (`scrollY=0`, tinggi dokumen sama dengan viewport). Tes mouse-wheel pasif membuktikan perilaku tersembunyi: ada 10 `.jar-slider__label` canvas dan 10 link `.jar-slider__item`; setelah event wheel `deltaY=600`, progress UI berubah 0%→62%→96%→100% pada beberapa langkah, sementara `scrollY` tetap 0 dan transform/posisi product card berubah.
- **Gap alat**: CLI dan Studio deep-capture saat ini memakai `window.scrollTo`, bukan event wheel; keduanya tidak memicu carousel wheel-driven ini. Status coverage `complete` pada halaman tanpa scroll tidak berarti seluruh state interaktif telah teramati. Probe Playwright ad hoc `mouse.wheel` berhasil membuktikan perilaku, tetapi belum menjadi fitur bawaan pipeline Visual Engine/Studio. Tambahkan mode wheel-input bertahap dan simpan frame/metrics sebelum mengklaim motion terukur.
- **Kesenjangan inspeksi isi/komponen**: DOM snapshot sengaja tidak merekam teks yang terlihat; `page-map` hanya menyimpan kandidat section, heading ringkas/label, selector, geometri, dan pin heuristic. Studio site-discovery mengaktifkan `--no-screenshots` serta menyimpan evidence geometri; deep capture hanya menambah motion trace. Akibatnya sistem belum cukup bukti untuk menjelaskan isi produk, label tombol, komponen carousel/kategori, atau detail visual kepada AI.
- **Prioritas pengembangan yang disarankan**: (1) screenshot awal/section terpilih di viewport desktop+mobile; (2) ekstrak teks publik yang terlihat secara terbatas dengan redaksi data form/private; (3) capture input pasif wheel/horizontal-scroll dan posisi scroll X/Y beserta frame; (4) deep-capture konten/visual komponen terpilih; (5) tautkan evidence pada setiap simpulan agar Diva dapat memeriksanya. **Preferensi Mas Dicky**: pada iterasi awal utamakan bukti visual yang cukup daripada membatasi jumlah screenshot demi hemat storage; volume dan penyimpanan dapat dioptimalkan setelah kualitas inspeksi sesuai.
- **Ide lanjutan — rekaman scrollytelling**: untuk section yang dipilih, rekam klip pendek saat scroll/wheel (termasuk titik input dan timestamp), lalu sinkronkan keyframe dengan screenshot, DOM/text, posisi/geometri, dan transform. Video membantu memahami alur/nuansa gerak; data DOM menjelaskan komponen dan kontennya. Gunakan sebagai mode deep-capture terbatas, bukan rekam semua halaman tanpa batas. Ide ini dicatat 10 Nov 2026 untuk dipertimbangkan nanti; belum dijadwalkan dan belum termasuk implementasi wheel/text/screenshot yang telah direview serta di-commit secara lokal pada branch fitur (`c37d83b`, lalu pembaruan screenshot checkpoint `b0661b0`).
- **Arah evidence video (diskusi 11 Nov 2026)**: Mas Dicky menilai screenshot statis saja tidak cukup untuk mengerti scrollytelling. Rekomendasi workflow: Mas Dicky cukup mengirim URL; Diva/Visual Engine merekam sendiri browser referensi secara read-only pada viewport desktop dan mobile, termasuk preloader→reveal→scroll/wheel/drag→reverse serta jeda di state penting, lalu menyimpan video dan log input + timestamp yang tersinkron dengan screenshot keyframe, teks/CTA publik, serta geometri/transform DOM. Video dari Mas Dicky opsional sebagai *pembanding pengalaman nyata* (misalnya ritme scroll/efek yang gagal terekam otomatis), bukan prasyarat. Di VPS tersedia Playwright + FFmpeg; Playwright mendukung `browser.newContext({recordVideo:{dir,size}})` dan perlu `context.close()` agar video tersimpan. **Fitur rekam video belum diimplementasikan pada Visual Engine**; ini prioritas produk yang disepakati secara konseptual, bukan klaim fitur sudah berjalan. Jaga beban VPS: satu proses browser/rekaman per giliran, lalu matikan sebelum build/Codex. Jangan akses form/login atau melakukan aksi mengubah data tanpa izin.
- Jangan aktifkan klik/submit/form/login tanpa izin dan scope terpisah.
- **Catalog `/en/dispensa`**: Playwright menangkap 70 sampel, cakupan lengkap 0–11,079 px, 12 section. Ada intro editorial, foto lifestyle besar, kategori Jams/Creams/Savoury/Mono Pack, carousel/tautan produk, pilihan ukuran, tabel informasi Mono Pack, lalu CTA kontak/footer. Tidak terlihat pencarian, filter produk, harga, atau keranjang pada teks/elemen yang diamati.
- **Detail produk jeruk** (`/en/dispensa/marmellata_arancia`): judul besar, foto stoples, deskripsi singkat, bahan, penanda organik, ukuran 240 g dan 1.2 kg, serta petunjuk galeri foto dengan tombol panah keyboard.
- **Rekomendasi untuk web katalog obat**: ambil inspirasi dari identitas visual, fotografi produk dan halaman detail yang editorial; jangan tiru navigasi yang minim fungsi. Prioritaskan pencarian/filter katalog yang jelas, kartu dengan nama/bentuk/kekuatan produk, detail informasi yang bersumber dari client/apoteker, keterbacaan dan akses cepat untuk bertanya ke apoteker. Hindari rekomendasi obat berbasis gejala tanpa validasi tenaga kesehatan.
- **Batas inspeksi**: Run awal memblokir 5 request analytics/telemetry; smoke read-only Agrumea terbaru `run-2026-11-11T07-45-36-341Z-lhsBKu` memblokir 3 request non-read-only: `www.google-analytics.com/g/collect`, `www.google.com/g/collect`, dan `www.agrumeafarm.it/cdn-cgi/rum`. Guard mengizinkan hanya GET/HEAD, sehingga request lain sengaja diblokir; halaman tetap HTTP 200. Tercatat 0 runtime JS errors dan 3 console errors tanpa isi pesan. Tidak ada tombol/CTA/form yang diklik atau dikirim.

---

## 📌 Batasan Saat Ini & Rekomendasi Selanjutnya
1. **Validasi Fixture vs Web Arbitrer**: Akurasi sempurna (0 px error, 0 FP/FN) berlaku pada fixture deterministik terkontrol; untuk web publik arbitrer tetap akan ada noise rendering.
2. **Target Eksternal**: Grail tidak dicoba ulang setelah respons HTTP 402; tidak menghambat engine inti.
3. **Langkah Berikut (Milestone 3)**: Memulai *Website Replication Engine* (tahap rekonstruksi kode CSS/GSAP) dengan target eksperimen fixture lokal mandiri terlebih dahulu sesuai rekomendasi CONDITIONAL GO.
