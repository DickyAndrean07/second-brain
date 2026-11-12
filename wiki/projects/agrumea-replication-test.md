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

## Progress 12 Nov 2026 — Rotasi Rounded Decagon Mengikuti Slide Produk
- Mas Dicky meminta bentuk latar marun di belakang toples (`assets/back-slider-home.svg`, `.jar-slider__shape-image`, bentuk 10 sisi bersudut tumpul / *rounded decagon* yang tampak seperti setengah segi enam saat terpotong tepi bawah) ikut berputar searah dan secepat gerakan slide produk.
- Inspeksi bundle `fKmsXwpK.js` di situs referensi mencatat pada situs asli hanya `.jar-slider__badge` (`circle-text-en.svg`) yang berputar (`~4°`/produk karena `H` dalam piksel), sedangkan `.jar-slider__shape-image` statis (`scale(0.96)`). Di mockup sebelumnya, `.jar-slider__badge` hanya berputar `-0.012°` per indeks produk (nyaris diam) dan `back-slider-home.svg` di-clip `viewBox="0 0 1407 601"`.
- Perubahan pada `agrumea-replica`: menghapus `clipPath` di `assets/back-slider-home.svg` (`viewBox="-5 -5 1420 1485"` agar seluruh 10 sisi utuh tidak menampakkan garis potong datar saat berotasi), mengunci rasio `.jar-slider__shape-layer` (`aspect-ratio: 1407/601`), serta menyinkronkan `--jar-shape-rotation` dan `--jar-circle-rotation` menjadi `-(H - 2) * 36deg` (`360° / 10` produk ≈ `36°`/produk, kecepatan garis tepi atas sebanding jarak geser per toples `~350px` di desktop dan berputar searah kanan/clockwise saat produk digeser ke kanan).
- Verifikasi mandiri: `check-mockup.mjs`, `check-links.mjs`, dan `check-motion.mjs` (ditambah assertion rotasi kiri/kanan + `shapeBox.bottom >= 900`) lulus, preview `127.0.0.1:8000/docs/design-mockup.html` HTTP 200, serta inspeksi visual desktop (saat slide kanan `+17.9°` dan slide kiri `-50°`) dan pengecekan geometri mobile `390x844` (`+17.9°`) memastikan tidak ada celah potong atau overflow. Belum di-commit pada repo `agrumea-replica` dan belum sign-off final Mas Dicky.

## Rujukan internal
- [[wiki/projects/visual-engine]] — bukti inspeksi Agrumea awal dan keterbatasan pengukuran.
