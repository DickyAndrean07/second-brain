---
type: index
title: Second Brain Master Index
updated: 2026-12-03
---

# 🧠 Second Brain — Master Index

Katalog konten utama personal knowledge base (LLM Wiki) yang dipelihara secara otomatis oleh AI Agent.

---

## 📚 Sources (`wiki/sources/`)
Daftar ringkasan dan ekstraksi dari dokumen mentah di `raw/`:

- [[wiki/sources/video-1-pengenalan-hermes-dan-instalasi|Video 1 — Pengenalan Hermes AI Agent dan Persiapan Instalasi]] — Konsep dasar AI Agent otonom vs ChatGPT, persiapan VPS, OpenRouter, dan instalasi awal Hermes.
- [[wiki/sources/video-2-hermes-dashboard-telegram-memori|Video 2 — Hermes Dashboard, Telegram, dan Struktur Memori Agent]] — Port forwarding Termius (port 9119), setup bot Telegram dengan proteksi whitelist ID, dan 4 file memori internal (`soul.md`, `memory.md`, `agent.md`, `user.md`).
- [[wiki/sources/video-3-sandbox-google-drive-dan-gws|Video 3 — Sandbox Google Drive dan Integrasi Google Workspace]] — Isolasi Google Drive sandbox, integrasi GWS CLI, Google Sheets API, pembuatan skill input transaksi, dan mitigasi risiko model gratis.
- [[wiki/sources/video-4-struktur-ai-team-dan-arsitektur|Video 4 — Struktur AI Team, Memory, Workspace, Skill, dan MCP]] — Arsitektur multi-agent, peran Lead Agent, short-term vs long-term memory (Obsidian), knowledge LLM Wiki, GitHub backup, dan MCP universal port.
- [[wiki/sources/video-5-membangun-mission-control-ai-team|Video 5 — Membangun Mission Control untuk AI Team]] — Perancangan portal operasional berbasis kebutuhan bisnis, kolaborasi Lead Agent, Lead Engineer, dan OpenCode, serta eksekusi 5 prompt pack.
- [[wiki/sources/video-6-instalasi-ruang-mission-control-3d|Video 6 — Instalasi Ruang Mission Control 3D]] — Pemantauan tim AI interaktif via Office 3D (port 3001), pelacakan konsumsi token, serta sistem keamanan Access Code dan PIN Profile Lock.

---

## 💡 Concepts & Topics (`wiki/concepts/`)
Ide-ide pokok, kerangka berpikir, teori, dan topik yang berkembang secara akumulatif:

- [[wiki/concepts/ai-agent-vs-chatbot|AI Agent vs Chatbot]] — Perbedaan fundamental antara sistem reaktif cloud (ChatGPT) dan sistem otonom proaktif 24/7 di perangkat lokal/VPS.
- [[wiki/concepts/sandbox-security|Sandbox Security]] — Strategi isolasi akun, pembatasan folder per-agen, dan review *human-in-the-loop* untuk memitigasi sifat AI yang probabilistik.
- [[wiki/concepts/agent-memory-architecture|Agent Memory Architecture]] — Tiga lapisan memori: file internal Hermes (short-term), graf Obsidian (long-term), dan LLM Wiki (knowledge/source of truth).
- [[wiki/concepts/multi-agent-system|Multi-Agent System]] — Tim dikonsolidasikan menjadi 1 agen aktif (Diva) setelah profil `web-dev-bagus` dihapus (11 Nov 2026); Diva menangani asisten harian, Second Brain, dan task teknis langsung memakai 6 skill Hub + skill proyek tersisa.
- [[wiki/concepts/skill-as-sop|Skill as SOP]] — Standarisasi instruksi repetitif menjadi modul SOP yang terstruktur dan dapat dipanggil kapan saja.
- [[wiki/concepts/mission-control|Mission Control]] — Portal operasional tim AI yang menggabungkan visualisasi status live (Office 2D/3D), Kanban board, calendar schedule, dan token analytics.
- [[wiki/concepts/model-context-protocol|Model Context Protocol (MCP)]] — Protokol universal standar industri yang menghubungkan AI Agent dengan berbagai aplikasi dan tools pihak ketiga.

---

## 🏛️ Entities (`wiki/entities/`)
Orang, organisasi, tools, aplikasi, framework, dan perangkat lunak penting:

- [[wiki/entities/hermes-agent|Hermes Agent]] — Framework sistem AI Agent otonom dari Nous Research yang berjalan di VPS/lokal.
- [[wiki/entities/codex-cli|Codex CLI (@openai/codex)]] — Agen coding CLI terpasang di `/home/ubuntu/.local/bin/codex` (`0.167.1`); wajib berjalan maksimal 1 pekerjaan aktif sekaligus di VPS, login terpisah via `codex login --device-auth`.
- [[wiki/entities/opencode|OpenCode]] — Framework AI open-source untuk rekayasa perangkat lunak otonom (coding, testing, bug fixing).
- [[wiki/entities/obsidian|Obsidian]] — Aplikasi basis pengetahuan berbasis Markdown lokal dengan bidirectional links untuk memori jangka panjang dan LLM Wiki.
- [[wiki/entities/google-workspace-cli|Google Workspace CLI (GWS CLI)]] — Perangkat baris perintah untuk interaksi agent dengan Google Drive dan Google Sheets.
- [[wiki/entities/termius|Termius]] — Klien SSH dan local port forwarding ke VPS (9119, 5173, 3001, plus localhost preview web/mockup `127.0.0.1:<port>` agar tidak perlu kirim ZIP).
- [[wiki/entities/openrouter|OpenRouter]] — Agregator API multi-model AI terpadu (menyediakan model gratis seperti Nemotron dan model komersial).
- [[wiki/entities/ruang-mission-control|Ruang Mission Control]] — Portal operasional tim AI open-source berbasis visual Office 3D bertema lokal.
- [[wiki/entities/rigorpilot|RigorPilot]] — Framework skill AI untuk mereplikasi kode riset paper ilmiah secara terukur (bounded execution) dari README repositori.

---

## 🚀 Projects & Product Specs (`wiki/projects/`)
Spesifikasi produk, arsitektur teknis, dan PRD proyek yang dibangun:

- [[wiki/projects/edunotify-prd|Product Requirements Document (PRD) — EduNotify MVP]] — Dokumen kebutuhan produk lengkap sistem absensi sekolah estafet berbasis jadwal, integrasi WhatsApp Click-to-Chat manual, Early Warning System deterministik, dan analitik AI provider-agnostic.
- [[wiki/projects/edunotify-tasks|Paket Task Implementasi EduNotify MVP (Handoff Bagus)]] — Spesifikasi 6 task Kanban resmi implementasi EduNotify untuk Bagus mencakup kriteria DoD, dependensi, dan batasan keamanan.
- [[wiki/projects/edunotify-design-system|EduNotify Design System — Desktop & Mobile Webapp]] — Acuan visual resmi redesain UI EduNotify (desktop Light/Dark & mobile responsive) berdasarkan referensi edunotify-design-reference-desktop-mobile.html (Logo 03 Insight).
- [[wiki/projects/skripsi-manajemen-supermatch-elo|Skripsi — Sistem Manajemen Supermatch & Pemeringkatan Atlet Panco dengan Elo]] — Arah produk: leaderboard gabungan lintas komunitas. Hasil diskusi sementara: motivasi atlet sebagai manfaat potensial, bukan klaim kausal utama; persepsi pengguna dapat dievaluasi eksploratif. Tujuan/metode skripsi belum final; repo masih berfokus ISPF Surabaya–Sidoarjo.
- [[wiki/projects/usulan-ai-automation-magang-diskominfo-pt-gcs|Usulan Proyek AI Automation Magang — Diskominfo Gresik vs PT GCS]] — Dicky mengizinkan commit/push T06; remote fitur @ `4f9eb0e` (1 Des), main `4850d45`. Judul/cuplik teks fixture tersimpan; migrasi demo dilaporkan lulus setelah rehearsal salinan, data lama tetap utuh. Tes pascamigrasi 156/701 lulus menurut agent. T06 masih IN_PROGRESS menunggu keputusan pembagian UI evidence ke T09; belum ada trigger, T05-publik BLOCKED.
- [[wiki/projects/arahan-gmeet-subdomain-guard-2026-11-27|Arahan Mas Aris — AI Subdomain Guard, 27 Nov 2026]] — Lima jawaban mentor yang dilaporkan Dicky: target pilot, cakupan beranda, deliverable, stack, serta target progres Jumat berikutnya.
- [[wiki/projects/ai-subdomain-guard-kategori-layanan-publik-gresik|Kategori Layanan Publik Gresik — 13 kategori, 20 subdomain]] — inventaris link portal resmi `jenis=Layanan Publik`, diverifikasi 6 Des 2026; bukan auto-import/izin scan.
- [[wiki/projects/mvp-awal-ai-subdomain-guard|AI Subdomain Guard — Rancangan MVP Awal]] — Referensi baru dari Dicky: portal resmi `gresikkab.go.id/layanan` memakai filter Jenis Layanan + 13 Kategori (contoh Pelayanan Kesehatan → RS Ibnu Sina dengan URL `/web/website`). Diva buka browser dan uji kategori. Ini taksonomi layanan, bukan kategori temuan judol; kartu layanan bisa ke domain luar pemerintah, jadi jangan auto-import/scan tautan. Inventaris detail terpisah berisi 20 subdomain unik untuk `jenis=Layanan Publik`; belum ada keputusan fitur yang diminta dari referensi ini.
- [[wiki/projects/laporan-progres-magang-2026-11-27|Draf Laporan Progres Magang Minggu Pertama — 27 Nov 2026]] — Draf historis sebelum arahan terbaru Mas Aris; belum dikirim. Untuk keputusan setelah undangan Meet, lihat catatan arahan 27 Nov dan revisi MVP.
- [[wiki/projects/eksplorasi-magang-diskominfo-lamongan|Eksplorasi Magang — Diskominfo Kabupaten Lamongan]] — Hasil inspeksi `lamongankab.go.id` & `diskominfo.lamongankab.go.id` (12 Nov 2026), prosedur magang resmi (WFO, cek kuota WA/email, maks H-14), serta 3 opsi ide proyek untuk IKP, CSIRT, dan Aptika.
- [[wiki/projects/agrumea-replication-test|Agrumea Farm — Uji Rekonstruksi Website]] — 17 rute `/en`, 22 capture; mockup Home/Katalog/Detail kini memakai 6 produk pupuk dari `katalog-produk-pupuk.html` (kartu putih membulat karena foto sumber non-transparan; badge berputar ~4°/produk, poligon statis). Menunggu cek Termius Dicky.
- [[wiki/projects/visual-engine|Visual Engine — Browser Automation & Animation Intelligence]] — Visi utama: bahan diskusi orderan web scrollytelling; video rekaman browser oleh Diva/engine menjadi evidence gerak utama, dipasangkan dengan log input/timestamp, screenshot keyframe, dan isi per section. Video dari Dicky opsional; fitur perekaman belum diimplementasikan. Branch `b0661b0` baru menambah screenshot per wheel pulse.
- [[wiki/projects/hermes-web-studio|Hermes Web Studio — Handover Context & Quality Gate Architecture]] — Dokumen acuan arsitektur alur kerja web development bertenaga AI (Phase 4A–4D), integrasi Visual Engine, dan protokol review quality gate untuk evaluasi Codex Desktop.
- [[wiki/projects/katalog-proyek-dan-infra-vps|Katalog Proyek & Infrastruktur VPS]] — Web Profile (`dickyandrean.my.id` / `webPortofolio`) dengan scroll-story My Toolkit terang (lima skill tampil bergantian, indikator urutan, dan cue next), transisi scroll menuju Projects, lampu sorot avatar, serta arahan branding tanpa CTA pencarian magang (`main` di `9cfecb3`, sudah dipush; preview port 4173; deploy Caddy menunggu copy ke web root); rencana Nabungin, SaaS Skripsi AI, dan endpoint 9Router.
- [[wiki/projects/Panduan_Belajar_Presentasi_Opsi_A___Lapor_GUS_AI_Bridge_ke_Mentor|Panduan Presentasi Opsi A — Lapor GUS AI Bridge]] — Skrip dan simulasi tanya jawab mentor Diskominfo Gresik untuk Opsi A.

---

## 🔮 Synthesis & Comparisons (`wiki/synthesis/`)
Analisis lintas-dokumen, jawaban mendalam terhadap pertanyaan riset, dan cetak biru komprehensif:

- [[wiki/synthesis/arsitektur-lengkap-ai-team-otonom|Arsitektur Lengkap AI Team Otonom untuk Bisnis]] — Cetak biru (*blueprint*) 5-layer terintegrasi menggabungkan infrastruktur VPS, memori multi-lapis, orkestrasi multi-agent, skill SOP, integrasi data Google Workspace, dan observabilitas Ruang 3D.

---

## 📥 Inbox (`wiki/inbox.md`)
Catatan sementara dan referensi baru yang belum dikategorikan:

- [[wiki/inbox|Inbox Referensi & Catatan Sementara]] — Referensi situs Justin Jefferson, Lemo-Opuscar, Academic Research Skills, repo skripsi Dicky (`DickyAndrean07/skripsi`; kontennya belum bisa diakses tanpa login), serta bimbingan awal skripsi dengan Pak Farid terjadwal Rabu, 25 Nov 2026 pukul 19.00 di area PPS; nama tempat/titik lokasi masih ditunggu.
