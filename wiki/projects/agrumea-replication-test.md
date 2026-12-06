---
type: project
title: Agrumea Farm — Uji Rekonstruksi Website dengan Visual Engine
created: 2026-11-11
updated: 2026-11-12
status: mockup-under-review
tags: [visual-engine, web-reconstruction, scrollytelling, qa]
---

# Agrumea Farm — Uji Rekonstruksi Website

## Mandat Mas Dicky (11 Nov 2026)
- URL referensi: `https://www.agrumeafarm.it/en`.
- Tujuan: satu proyek replika situs seakurat mungkin memakai evidence Visual Engine. Mas Dicky menyatakan memiliki izin replikasi dari pemilik/klien; pernyataan ini belum diverifikasi secara independen.
- Cakupan yang disepakati: seluruh halaman dan alur publik cabang `/en` yang dapat ditemukan dari navigasi situs, bukan hanya homepage; tidak mencakup akun privat, transaksi eksternal, atau backend produksi tanpa izin dan spesifikasi terpisah.
- Workflow: Bagus menginspeksi memakai branch fitur Visual Engine `bagus/visual-engine-wheel-content-inspection` pada commit `b0661b0` (belum berada di `main`), Diva memeriksa evidence. Untuk pekerjaan visual besar, mockup HTML terisolasi harus ditinjau Mas Dicky sebelum implementasi multi-halaman.
- Tidak ada klaim pixel-perfect/identik sampai dibandingkan pada desktop/mobile dan interaksi nyata. Screenshot/document coverage tidak otomatis mencakup semua state UI.

## Inventaris awal (bukan bukti coverage lengkap)
- Homepage `/en`: wheel-driven slider produk, dokumen satu viewport (scrollY tetap 0 pada uji awal).
- Top-level links: `/en/dispensa` (katalog), `/en/produzione`, `/en/experience`, `/en/chi-siamo`, `/en/contatti`, `/en/privacy`.
- Dari katalog, 10 rute detail produk: `marmellata_arancia`, `fregole_bacche`, `gelsi_neri`, `pera_cannella`, `smeralda`, `mennulata`, `smeraldo`, `caponata`, `pestorosso`, `cipolla` di bawah `/en/dispensa/`.
- Inventaris rute diambil dari tautan internal yang teramati; Bagus wajib memvalidasi rute, state, CTA, footer, dan navigasi untuk cakupan final. Menu mungkin menyembunyikan state tambahan; catat secara terpisah bila belum diuji.

## Gerbang pengerjaan
1. **Inspeksi dan mockup**: capture read-only route utama, wheel timeline homepage, struktur katalog/detail, bukti visual desktop/mobile, susun daftar fidelity gaps, dan buat mockup HTML mandiri untuk homepage/header/produk. Jangan klaim ini sebagai situs selesai.
2. **Persetujuan visual Mas Dicky**: review mockup dan koreksi arah. Tanpa ini, jangan implementasi multi-halaman.
3. **Implementasi dan verifikasi**: lanjut setelah sign-off, buat website lokal di repo/proyek tersendiri; uji route dan interaksi, bandingkan visual/motion dengan bukti, review Diva, commit branch fitur. Push/merge/deploy memerlukan izin terpisah.

## Progress 11 Nov 2026 — Handoff Review
- Bagus mengirim task `t_f9b58745` untuk review Diva: 17 rute publik unik `/en` diinspeksi melalui 22 capture Visual Engine (17 desktop, 5 mobile) dan 78 screenshot evidence; route matrix dan design system tersimpan di workspace task `/home/ubuntu/.hermes/kanban/workspaces/t_f9b58745/`.
- Proyek mockup terpisah `agrumea-replica/` berisi preview interaktif **tiga screen saja**: Home dengan wheel jar, Pantry, Orange detail; menu desktop/mobile. Arsip preview offline tersedia di attachment task. Ini bukan replika multi-halaman final; ada 7 jar per preview (sumber 10), font Typekit belum dibundel, dan interaksi touch/gallery/IT/Shop belum diuji.
- Review putaran 1 meminta perbaikan: arsip evidence awal tidak memuat semua screenshot yang dirujuk route matrix/wheel trace. Bagus mengirim `inspection-evidence-review-fixed.zip`; Diva mengecek mandiri 48/48 tautan matriks, 12/12 rujukan wheel screenshot, checksum/CRC, dan tidak ada path arsip berbahaya. **Status tetap review**, belum ada commit/push/deploy; ini belum sign-off visual Dicky.

## Progress 11 Nov 2026 (Malam) — Preloader `SiteFruitLoaderIntro` via Codex CLI
- Setelah profil Bagus dihapus dan Mas Dicky meninjau preview lokal `127.0.0.1:8000/docs/design-mockup.html`, Mas Dicky meminta preloader agar sama persis dengan situs asli (`https://www.agrumeafarm.it/en`).
- Diva menginspeksi live preloader via browser (`SiteFruitLoaderIntro`: 22 buah SVG jatuh dengan fisika Matter.js, `gravity.y = 3.35`, counter kubik `0%` → `100%`, lalu sweep panel oranye `#e94e1b` + garis sapuan krem naik), menutup browser sebelum coding (aturan 1 pekerjaan VPS), lalu mengeksekusi implementasi via **Codex CLI (`codex exec --sandbox danger-full-access`)** menggunakan `assets/matter.min.js` (Matter.js `0.20.0`) dan `assets/preloader-fruits.js` (11 SVG buah unik digandakan 2×) secara offline.
- Verifikasi mandiri: `check-mockup.mjs`, `check-links.mjs`, dan `check-motion.mjs` lulus tanpa error, serta uji live pada `http://127.0.0.1:8000/docs/design-mockup.html` mencatat `0%` → `100%` (`t=2.0s`), `.is-closing` (`t=2.25s–3.75s`), dan `loaderState: 'done'` (`t=4.0s`) tanpa console error. Belum di-commit, menunggu cek reload dari Mas Dicky via Termius.
- **Revisi pasca-cek Termius (11 Nov 2026 malam)**: Mas Dicky menilai tampilan setelah preload + swipe masih datar/polos dibanding situs asli. Diva menginspeksi ulang bundle `SiteHeader`, `HomeHero` (`fKmsXwpK.js`), dan katalog `/en/dispensa`: mengambil dan meng-crop 3 toples yang belum ada (`smeralda-jar.png`, `mennulata-jar.png`, `pera-jar.png`, total kini **10 produk lengkap**), lalu mengeksekusi revisi via Codex CLI + koreksi tilt marquee `10deg` (`design-mockup.html` & `sources.json`). Sekarang setelah 46% swipe (`~828ms`) header muncul, dan pada 62% (`~1116ms`) logo slide-up dari mask, kurva marun + teks melingkar berotasi `-18deg → 0deg`, seluruh 10 toples masuk bertahap pada jalur miring `10deg` lengkap dengan *depth-of-field* blur/brightness, *continuous inertia wheel/drag*, *hover pill*, serta tombol menu split `MENU` + lingkaran oranye. Seluruh 3 check script dan uji live `127.0.0.1:8000` lulus.

## Progress 12 Nov 2026 — Penyelarasan Rotasi Badge & Poligon Statis Sesuai Video Situs Asli
- Mas Dicky mengirim rekaman video situs asli (`video_f8ec7973d0d2.mp4`, ~9,8 detik) sebagai pembanding langsung. Dari inspeksi frame video dan bundle `fKmsXwpK.js`:
  - **Poligon marun (`.jar-slider__shape-image` / `back-slider-home.svg`) pada situs asli diam** (`scale(0.96)`, hanya bergeser halus mengikuti parallax kursor), tidak berputar 36°/produk.
  - **Yang berputar mengikuti slide hanyalah teks melingkar oranye (`.jar-slider__badge` / `circle-text-en.svg`)** sebesar `H_px * -0.012 deg` desktop (`~4°`/produk, `~40°` per 10 produk) dan `-0.03 deg` mobile.
- Mockup `agrumea-replica` dikoreksi ulang (`back-slider-home.svg`, `sources.json`, `docs/design-mockup.html`, `docs/check-motion.mjs`): membatalkan rotasi 36° pada poligon marun agar tetap statis persis referensi, memperbaiki rumus `--jar-circle-rotation` menggunakan satuan piksel `(H - 2) * stepPx * (0.012 / 0.03)` (`~+4°`/produk saat slide maju), serta menyamakan fase ayunan sudut toples (`Math.sin((i - H) / 3 * Math.PI * 2) * 18`).
- Verifikasi mandiri: `check-mockup.mjs`, `check-links.mjs`, dan `check-motion.mjs` lulus (`errors: []`, `shapeTx: matrix(0.96, 0, 0, 0.96, 0, 0)` tetap statis, `circleRot` bergerak `0° -> +5.518° -> -2.385°`); preview `http://127.0.0.1:8000/docs/design-mockup.html` aktif HTTP 200. Belum di-commit pada repo `agrumea-replica` dan menunggu cek ulang Mas Dicky.

## Progress 12 Nov 2026 (2) — Penggantian Produk ke 6 Produk Pupuk
- Mas Dicky mengirim `katalog-produk-pupuk.html` berisi 6 gambar produk pupuk (SVG membungkus PNG RGB `205×259` berlatar studio terang, bukan PNG transparan): **Pupuk Urea Petro**, **Pupuk ZA Petro**, **Petro ZA Plus**, **Pupuk SP-36**, **Pupuk NPK Phonska**, dan **Pupuk NPK Phonska Plus**.
- Uji alpha-floodfill pada gambar gagal/ditolak karena bagian putih karung ikut terpotong bolong akibat warna tepi karung menyatu dengan latar terang. Oleh karena itu aset dipertahankan utuh dari file user dalam bentuk SVG (`assets/urea-petro.svg` s.d. `npk-phonska-plus.svg`) dan ditata dalam kartu putih sudut membulat (`border-radius: 14px`) di carousel hero, grid 3×2 katalog (`#pantry`), dan detail produk dinamis (`#product-<slug>`).
- Verifikasi nyata: `check-mockup.mjs`, `check-links.mjs`, dan `check-motion.mjs` (`jarCount: 6`) lulus dengan 0 error, 0 broken images, dan 0 overflow; seluruh 7 file via `http://127.0.0.1:8000` memberi HTTP 200; screenshot `desktop-reveal-settled.png` terinspeksi visual (kartu tampil utuh dalam kotak putih membulat di atas poligon marun; catatan jujur: karena foto berlatar solid dan banner `#pantry` masih `pantry-lifestyle.jpg`, integrasi visual masih memakai kartu berbingkai putih). Belum di-commit pada `agrumea-replica`.

## Rujukan internal
- [[wiki/projects/visual-engine]] — bukti inspeksi Agrumea awal dan keterbatasan pengukuran.
