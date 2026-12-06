---
type: entity
title: "Codex CLI (@openai/codex)"
entity_type: tool
created: 2026-11-11
updated: 2026-11-11
tags:
  - entity/tool
  - entity/coding-agent
  - entity/codex
aliases:
  - "Codex CLI"
  - "@openai/codex"
sources:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/skills/bundled/autonomous-ai-agents/autonomous-ai-agents-codex"
---

# 🏛️ Codex CLI (`@openai/codex`)

> [!info] Profil Singkat
> **Codex CLI** (`@openai/codex`, terpasang versi `0.167.1` di `/home/ubuntu/.local/bin/codex`) adalah agen coding CLI dari OpenAI yang dipanggil Diva melalui `terminal(..., pty=true)` di dalam repositori Git, mengikuti panduan skill bawaan `codex`.

## 🔧 Kondisi & Autentikasi di VPS
- **Binary**: `/home/ubuntu/.local/bin/codex` (dipasang lokal user via `npm install -g --prefix /home/ubuntu/.local @openai/codex`, tidak perlu `sudo`).
- **Skill Hermes**: Skill bawaan `codex` dipulihkan dan aktif di profil `diva`.
- **Autentikasi Terpisah**: OAuth `openai-codex` milik Hermes tidak otomatis dipakai oleh Codex CLI; CLI memakai sesi `~/.codex/auth.json` (`codex login --device-auth` via SSH) atau `OPENAI_API_KEY`. Status per 11 Nov 2026: **sudah login** (`Logged in using ChatGPT`), config `~/.codex/config.toml` memakai `model = "gpt-6-sol"` (`model_reasoning_effort = "medium"`).

## 🚦 Aturan Wajib 1 Pekerjaan Sekaligus (Beban VPS 2 vCPU / 3.6 GiB RAM)
1. **Maksimal 1 pekerjaan coding aktif dalam satu waktu** — dilarang menjalankan beberapa proses `codex` paralel atau berbarengan dengan `npm run build`, dev server berat, atau Playwright.
2. **Wajib di dalam repo/worktree Git terisolasi** (jangan di `main` atau folder sistem).
3. **Gateway Sandbox & Izin Per Perintah**: Mode `--sandbox workspace-write` gagal di VPS ini karena `bubblewrap` belum terpasang dan `kernel.apparmor_restrict_unprivileged_userns = 1` (tes 11 Nov 2026). Mas Dicky **mengizinkan `--sandbox danger-full-access` per perintah** (bukan menonaktifkan semua pengamanan global), dengan batas aman ketat: workdir eksplisit, `git status` bersih sebelum jalan, audit `git diff`, dan verifikasi test nyata sebelum commit.
4. **Satu langkah konfirmasi**: Jika ada perintah login interaktif (`codex login --device-auth`), jalankan sendiri oleh Mas Dicky di terminal SSH/Termius tanpa membagikan kredensial atau kode ke chat.
