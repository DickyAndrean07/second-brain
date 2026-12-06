---
type: project
title: "Proyek Lain & Infrastruktur VPS (Web Profile, Nabungin, SaaS Skripsi, 9Router)"
created: 2026-11-10
updated: 2026-11-10
tags:
  - project/web-profile
  - project/nabungin
  - project/saas-skripsi
  - infra/9router
---

# Katalog Proyek & Infrastruktur VPS

Catatan ringkas proyek paralel dan layanan infrastruktur VPS yang dipindahkan dari memori internal agen agar konteks tetap ramping.

## 1. Web Profile (`dickyandrean.my.id` / `webPortofolio`)
- **Tujuan:** Pintu utama personal brand Mas Dicky sekaligus promosi jasa web development dan AI automation.
- **Konsep & Visual:** Gaya scrollytelling / scroll animation dengan tema gelap editorial (`#111827`, aksen hangat/emas).
- **Fitur Baru (13 Nov 2026):** Lampu sorot portrait interaktif & latar teras rooftop gedung mewah malam hari (rooftop terrace & wet reflection) di branch `feature/interactive-portrait-lamp` (commit `528857e`). Foto wajah default gelap (`brightness(0.2)`), ada badge penanda interaksi (`💡 Klik untuk Menyalakan`), saat dipencet menyala terang (`brightness(1)`) disertai radial spotlight hangat, 11 bintang kilau (*twinkling stars*), dan crossfade latar belakang danau bulan purnama di balik teks hero.
- **Arahan branding (15 Nov 2026):** Hapus eyebrow/label dekoratif pada About, Skills, dan Projects serta tagline pendamping Projects. Jangan tampilkan teks “OPEN TO INTERNSHIP & COLLABORATION”; narasi portofolio tetap berfokus pada builder dan kolaborasi tanpa CTA pencarian magang.
- **My Toolkit (15 Nov 2026):** Mengganti daftar vertikal sebelumnya dengan scroll story terang yang terinspirasi pacing video AVATR: lima skill tampil bergantian satu per satu di tengah viewport yang sticky, memakai judul dan tech stack ringkas. Revisi berikutnya menambah counter `01 / 05`, lima segmen progress, dan cue skill berikutnya agar pengunjung tahu urutan; judul section dan nama skill sedikit diperbesar. Chapter memudar/bergeser singkat dan bisa dinavigasi balik saat scroll naik. Skill terakhir tetap hadir saat handoff ke Projects. Pada `prefers-reduced-motion`, pin/reveal diganti urutan statis yang mudah dibaca. Browser-check desktop, mobile, small-mobile, scroll balik, dan reduced-motion lulus; tidak ada horizontal overflow.
- **Transisi Skills → Projects (15 Nov 2026):** Terinspirasi dari handoff scroll pada [AVATR Vision](https://vision.avatr.com/). Panel gelap Projects kini naik dan berkembang dari bawah saat bagian My Toolkit berakhir, lalu judul dan intro muncul saat panel hampir menutupi latar terang. Efek bisa berbalik saat scroll naik dan menghormati reduced-motion.
- **Halaman Office 3D:** Adaptasi khusus dari proyek **Ruang** (`mission-control-mvp/ruang`, Three.js / React Three Fiber) hanya untuk halaman `/office`, bukan seluruh website.
- **Status & Repo:** `/home/ubuntu/webPortofolio` (remote `https://github.com/DickyAndrean07/web-profile.git`). Scroll-story dan indikator progress ada di branch `main`, commit `9cfecb3` sudah dipush ke `origin/main`. Preview lokal aktif di `http://127.0.0.1:4173`. Live memakai Caddy root `/var/www/dickyandrean.my.id`; build terbaru masih menunggu copy dengan hak root.

## 2. Rencana Nabungin
- **Konsep:** Aplikasi web tabungan bersama yang terhubung dengan asisten bot Telegram multi-user.
- **Mekanisme:** Identifikasi pengguna melalui Telegram `from.id`, pencatatan transaksi, serta query data ke spreadsheet / Supabase dengan isolasi ketat per workspace.

## 3. Rencana SaaS Pembimbing Skripsi AI
- **Konsep:** Produk SaaS asisten pembimbing skripsi berbasis AI (konteks terstruktur untuk mahasiswa tingkat akhir).

## 4. Infrastruktur 9Router di VPS
- **Endpoint Lokal:** `http://127.0.0.1:20128/v1` (OpenAI-compatible gateway untuk model Hermes dan proyek lokal).
- **Proses Persisten:** Berjalan di sesi tmux bernama `9router`.
- **Dashboard:** `next-server` berjalan satu paket di port `20128`.
