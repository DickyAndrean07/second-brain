---
type: meeting-notes
judul: Arahan Mas Aris — AI Subdomain Guard, 27 November 2026
created: 2026-11-27
updated: 2026-11-30
status: reported-by-dicky
project: "[[wiki/projects/usulan-ai-automation-magang-diskominfo-pt-gcs]]"
---

# Arahan Mas Aris — AI Subdomain Guard (dilaporkan 27 Nov 2026)

Mas Dicky melaporkan jawaban Mas Aris setelah undangan Google Meet. Bentuk/rekaman rapat tidak diterima; catatan ini berdasarkan laporan Dicky.

## Keputusan dan arahan yang dilaporkan

1. **Target pilot:** Dicky dapat memilih minimal **5 subdomain yang dapat ditemukan di internet**. Ini bukan instruksi atau izin otomatis memeriksa semua subdomain Pemkab. Daftar host pasti, batas laju, waktu, dan volume crawl belum dicatat.
2. **Cakupan halaman MVP:** mulai dari **beranda** masing-masing subdomain. Halaman dalam bukan syarat awal.
3. **Hasil akhir magang:** **demo aplikasi dan source code**, bukan deployment ke server Diskominfo sebagai syarat yang dinyatakan.
4. **Stack yang diminta:** **Laravel 13** dan **versi PHP terbaru**. Berdasarkan pemeriksaan situs resmi pada 27 Nov 2026, PHP 8.6.0 dirilis 19 Nov 2026; Laravel 13 membutuhkan PHP minimal 8.3. Versi patch PHP, ketersediaan paket di komputer lokal tempat demo, dan kompatibilitas semua dependensi masih harus diuji secara nyata sebelum mengunci kombinasi.
5. **Target progres Jumat berikutnya, 4 Des 2026:** sudah ada **proyek Laravel yang dapat dijalankan dengan CRUD dan crawler yang bisa dijalankan**. Ini target demonstrasi kerja, bukan klaim bahwa sistem sudah selesai/AI aktif/PDF selesai minggu depan.
6. **Klarifikasi Dicky, 30 Nov 2026:** Mas Aris mengarahkan agar proyek **dijalankan secara lokal**, bukan VPS/deployment server dinas untuk tahap ini. Dicky juga menangkap bahwa Laravel memiliki cara agar crawler dapat berjalan otomatis/terjadwal dan menyebut "tombol apa gitu"; nama mekanisme serta apakah mentor meminta tombol di UI **belum jelas**. Interpretasi teknis yang perlu dikonfirmasi: Laravel Scheduler (`schedule:work` di lingkungan pengembangan) untuk otomatisasi; tombol "Jalankan sekarang" di dashboard, jika diinginkan, adalah fitur UI buatan aplikasi, bukan tombol bawaan Scheduler. Jangan catat tombol sebagai permintaan pasti dari mentor.

## Interpretasi pelaksanaan yang masih usulan

- CRUD awal dapat mengelola daftar target yang diizinkan dan aktif/nonaktif; crawler pada tahap pertama memeriksa beranda dari target terpilih dengan identitas pengunjung biasa dan simulasi Googlebot, menyimpan hasil perbandingan dan bukti teks.
- Jika hasil berbeda, label **perlu ditinjau**; indikasi judol memerlukan sinyal konten, bukan sekadar perbedaan. Bila kedua identitas sama-sama memuat judol, jangan terlewat.
- Screenshot otomatis, Telegram, AI eksternal, dan PDF lengkap tetap perlu diposisikan sesuai prioritas dan persetujuan mentor; jangan menjanjikannya untuk demo minggu depan bila belum diuji.

## Sumber verifikasi versi (resmi)

- [Laravel 13 deployment requirements](https://laravel.com/framework/docs/13.x/deployment): PHP minimal 8.3 dan ekstensi terkait.
- [Laravel framework v13.0.0](https://github.com/laravel/framework/releases/tag/v13.0.0): rilis utama 17 Maret 2026.
- [Arsip rilis PHP 2026](https://www.php.net/archive/2026.php): PHP 8.6.0 dirilis 19 November 2026.

## Masih terbuka

- Host mana yang dipilih dan disetujui sebagai 5 target uji pertama; batas laju, jam sepi traffic, frekuensi, dan apakah user-agent simulasi serta pengambilan konten boleh dijalankan otomatis pada host tersebut.
- Detail lingkungan lokal untuk demo (laptop/PC yang digunakan, PHP/Composer/ekstensi/database) belum diperiksa; jangan menganggap hasil pemeriksaan VPS berlaku untuk komputer lokal Dicky.
- Apakah pengiriman konten/screenshot ke AI eksternal diizinkan; jika tidak, MVP berbasis aturan/perbandingan harus disebut demikian, bukan AI yang sudah bekerja.
- Definisi CRUD minimum dan format laporan PDF akhir. Permintaan laporan PDF dari diskusi sebelumnya tetap ada, tetapi **tidak dinyatakan sebagai target yang harus selesai Jumat berikutnya**.
