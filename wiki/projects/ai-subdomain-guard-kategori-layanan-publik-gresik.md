---
type: source-inventory
title: Kategori Layanan Publik Gresik — Subdomain gresikkab.go.id
created: 2026-12-06
status: observed-not-imported
project: "[[wiki/projects/mvp-awal-ai-subdomain-guard]]"
---

# Kategori Layanan Publik Gresik — subdomain resmi

Sumber: https://gresikkab.go.id/layanan?jenis=Layanan+Publik (filter Jenis Layanan = Layanan Publik, lalu 13 pilihan Kategori). Observasi browser Diva pada 6 Desember 2026 WIB. Ketiga halaman daftar tanpa kategori menghasilkan 40 kartu; hasil 13 filter kategori memuat 40 kartu yang sama. Hanya link HTTPS dengan hostname berakhiran tepat `.gresikkab.go.id` yang dihitung; `gresikkab.go.id` sendiri dan domain luar dikecualikan. Hitungan adalah **subdomain unik per kategori**, bukan jumlah kartu/halaman layanan. Total 20 subdomain unik, tanpa duplikasi lintas kategori di data saat pemeriksaan.

- **Administrasi Kependudukan — 1:** `poedak.gresikkab.go.id`
- **Ketenagakerjaan — 1:** `gresikerja.gresikkab.go.id`
- **Komunikasi dan Pengaduan Publik — 3:** `klinikhoaks.gresikkab.go.id`, `ppid.gresikkab.go.id`, `wbs.gresikkab.go.id`
- **Layanan Lainnya — 1:** `mpp.gresikkab.go.id` (tautan `/layanan`)
- **Pajak dan Pendapatan Negara — 2:** `ebphtb.gresikkab.go.id`, `silopinter.gresikkab.go.id` (Silopinter memuat beberapa kartu/path layanan)
- **Pelayanan Kesehatan — 1:** `rsudibnusina.gresikkab.go.id` (tautan `/web/website`)
- **Pendidikan Formal Anak Usia Dini, Dasar, dan Menengah — 0:** kartu yang ada menuju domain luar/apex, bukan subdomain yang dihitung.
- **Pengadaan Barang/Jasa Pemerintah — 0:** filter Layanan Publik menampilkan keadaan kosong.
- **Pengelolaan Kawasan Permukiman — 4:** `morse.gresikkab.go.id`, `rumahkusip.gresikkab.go.id`, `testing-goploong.gresikkab.go.id`, `testing-sigaprtlh.gresikkab.go.id`
- **Pengelolaan Pembangunan Infrastruktur dan Tata Ruang — 4:** `bimamoncer.gresikkab.go.id`, `geodatabase.gresikkab.go.id`, `goputar.gresikkab.go.id`, `mybima.gresikkab.go.id` (tautan `/main`)
- **Penyelenggaraan Peraturan Perundang-undangan — 2:** `jdih.gresikkab.go.id`, `jdihdprd.gresikkab.go.id` (keduanya tautan `/beranda`)
- **Perizinan Berusaha — 0:** kartu yang ada menuju domain luar/apex, bukan subdomain yang dihitung.
- **Riset dan Inovasi — 1:** `sepekan.gresikkab.go.id`

**Batas:** Daftar ini menginventarisasi link pada portal, bukan hasil DNS/keterjangkauan/scan masing-masing subdomain, bukan bukti semua subdomain kabupaten sudah tercakup, dan bukan otorisasi untuk mengimpor atau memindai URL secara otomatis. Kategori layanan berbeda dari kategori temuan judol/SEO spam di AI Subdomain Guard. Belum ada keputusan Dicky untuk menerapkan taksonomi kategori ini ke aplikasi.
