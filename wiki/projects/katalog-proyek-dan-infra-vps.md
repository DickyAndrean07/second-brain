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

## 1. Web Profile (`dickyandrean.my.id`)
- **Tujuan:** Pintu utama personal brand Mas Dicky sekaligus promosi jasa web development dan AI automation.
- **Konsep & Visual:** Gaya scrollytelling / scroll animation dengan tema gelap editorial (`#111827`, aksen `#A9A8FF`).
- **Halaman Office 3D:** Adaptasi khusus dari proyek **Ruang** (`mission-control-mvp/ruang`, Three.js / React Three Fiber) hanya untuk halaman `/office`, bukan seluruh website.
- **Status & Repo:** `https://github.com/DickyAndrean07/web-profile.git` (homepage & preloader standalone di branch `bagus/web-profile-homepage`, rencana deploy ke VPS).

## 2. Rencana Nabungin
- **Konsep:** Aplikasi web tabungan bersama yang terhubung dengan asisten bot Telegram multi-user.
- **Mekanisme:** Identifikasi pengguna melalui Telegram `from.id`, pencatatan transaksi, serta query data ke spreadsheet / Supabase dengan isolasi ketat per workspace.

## 3. Rencana SaaS Pembimbing Skripsi AI
- **Konsep:** Produk SaaS asisten pembimbing skripsi berbasis AI (konteks terstruktur untuk mahasiswa tingkat akhir).

## 4. Infrastruktur 9Router di VPS
- **Endpoint Lokal:** `http://127.0.0.1:20128/v1` (OpenAI-compatible gateway untuk model Hermes dan proyek lokal).
- **Proses Persisten:** Berjalan di sesi tmux bernama `9router`.
- **Dashboard:** `next-server` berjalan satu paket di port `20128`.
