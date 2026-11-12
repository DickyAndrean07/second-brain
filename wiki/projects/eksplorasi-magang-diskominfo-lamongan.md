---
type: project-exploration
title: Eksplorasi Magang — Diskominfo Kabupaten Lamongan
created: 2026-11-12
updated: 2026-11-12
status: exploration
tags:
  - magang
  - ai-automation
  - diskominfo-lamongan
  - web-dev
---

# Eksplorasi Magang: Pemkab & Diskominfo Kabupaten Lamongan

Catatan hasil inspeksi *read-only* portal `lamongankab.go.id`, `diskominfo.lamongankab.go.id`, `csirt.lamongankab.go.id`, `spbe.lamongankab.go.id`, dan `bapperida.lamongankab.go.id` pada 12 November 2026 sebagai opsi cadangan/alternatif sambil menunggu verifikasi SEPEKAN Diskominfo Gresik.

---

## 1. Gambaran Portal & Ekosistem Web

- **Portal Utama (`https://lamongankab.go.id/`)**: Berfungsi sebagai *Rumah Layanan* (launcher) berisi tautan portal berita (`portal.lamongankab.go.id`), PPID (`ppid.lamongankab.go.id`), aplikasi layanan OPD, direktori Rumah Inovasi, serta puluhan situs OPD, kecamatan, kelurahan, puskesmas, dan RSUD.
  - Catatan teknis teramati: masih ada tautan memakai `http://` (mis. `http://jdih.lamongankab.go.id/`, `http://sipadiplus.lamongankab.go.id/`, `http://satudata.lamongankab.go.id/`, `http://laporwbs.lamongankab.go.id/`), serta satu tautan rusak pada menu Layanan Administrasi Desa (`https://lamongankab.go.id/sigenduk.lamongankab.go.id`).
- **Portal Diskominfo (`https://diskominfo.lamongankab.go.id/`)**: Aktif dan terkelola rapi (`© 2026`), menampilkan berita, pengumuman SK, FAQ (61 entri PPID & SP4N-LAPOR!), klarifikasi `[HOAKS]`, rekap bulanan LAPOR!, serta katalog layanan.
- **Layanan & Sub-portal Kunci Diskominfo**:
  - **Lapor Pak YES! (`https://laporpakyes.lamongankab.go.id/`)**: Kanal pengaduan publik terintegrasi SP4N-LAPOR!, WhatsApp (`0811-3021-708`), Instagram, Telegram, dan Facebook. Berita Diskominfo 11 Nov 2026 mencatat predikat pengelolaan pengaduan masih "sedang" (2024) sehingga baru diadakan FGD percepatan respon antar-OPD.
  - **LAMONGANKAB-CSIRT (`https://csirt.lamongankab.go.id/`)**: Aktif menerbitkan advisori siber. Pada 2 Feb 2026 Diskominfo merilis peringatan resmi **Domain Spoofing** (domain palsu menyerupai OPD seperti `dlhlamongan.co.id`, `bappedakablamongan.com`, `disdiklamongan.com`, `dinkeslamongan.com`), selain hoaks WhatsApp palsu mengatasnamakan Diskominfo (6 Nov 2026).
  - **KMS SPBE (`https://spbe.lamongankab.go.id/`)** & **Tim Pengelola Web PD**: Ada SK Bupati 6 Juli 2026 tentang Tim Pengelola Web Perangkat Daerah Kabupaten Lamongan; tampilan beranda `spbe.lamongankab.go.id` masih banyak menampilkan pengumuman 2023–2024.
  - **Satu Data & SIMALAYA (`https://satudata.lamongankab.go.id/`)**: Terproteksi *SafeLine WAF* (tantangan verifikasi manusia saat diakses browser), disertai sistem monitoring permintaan data statistik SIMALAYA.

---

## 2. Prosedur Resmi Magang di Diskominfo Lamongan

Sumber: `https://diskominfo.lamongankab.go.id/posting/36478` (*Ayo Magang di Dinas Komunikasi dan Informatika Kabupaten Lamongan!*) dan `https://bapperida.lamongankab.go.id/layanan/389`.

- **Ketentuan**: Mahasiswa aktif / siswa SMK, wajib **WFO** (*Work From Office*), non-berbayar, memperoleh sertifikat, kuota terbatas, penempatan sesuai kebutuhan unit.
- **Syarat & Tenggat**: Berkas dikirim **maksimal 2 minggu sebelum tanggal pelaksanaan magang**.
- **Langkah Pendaftaran Resmi**:
  1. Cek ketersediaan kuota via Email `diskominfo@lamongankab.go.id` atau WhatsApp `0811-3021-708` (bahasa formal dan sopan).
  2. Kirim Surat Pengantar/Permohonan Magang ditujukan kepada **Kepala Dinas Komunikasi dan Informatika Kabupaten Lamongan** (Jl. Basuki Rahmad No. 1, Lamongan; Gedung Pemkab Lt. 6).
  3. Lampirkan **Proposal Magang**.
  4. Konfirmasi ke kenalan/unit apakah diperlukan juga surat rekomendasi izin magang melalui **Bapperida Kabupaten Lamongan** (`bapperida.lamongankab.go.id/layanan/389`).

---

## 3. Opsi Ide Proyek Magang (Sesuai Kebutuhan Nyata)

1. **Bidang IKP (`Lapor Pak YES!` / PPID / Anti-Hoaks)**: Web dashboard *triage* aduan warga dan asisten tanya-jawab berbasis data FAQ PPID serta arsip klarifikasi `[HOAKS]` untuk mempercepat respon dan klasifikasi dinas tujuan sebelum diteruskan petugas ke SP4N-LAPOR!.
2. **Bidang Persandian & Statistik (`LAMONGANKAB-CSIRT`)**: Sistem pemantauan berkala situs OPD (`*.lamongankab.go.id`) untuk cek status HTTP, masa aktif SSL/tautan `http://` atau link rusak, indikasi deface, serta deteksi domain tiruan (*domain spoofing*) dengan alert Telegram ke tim CSIRT.
3. **Bidang Aptika (`Tim Pengelola Web PD` / `SPBE`)**: Dashboard audit keaktifan pembaruan konten dan kelayakan tautan pada situs perangkat daerah, kecamatan, serta puskesmas sebagai pendukung SK Tim Pengelola Web PD.
