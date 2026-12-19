---
name: openai-skill-creator
description: Panduan membuat/memperbarui custom skill Muse yang efektif di ~/workspace/custom-skills/. Pakai bila pengguna minta membuat skill baru atau merevisi skill ada. Adaptasi Muse dari openai/skills skill-creator (Apache-2.0), disesuaikan dari format Codex ke format Muse.
---

# Skill Creator untuk Muse (adaptasi)

Sumber: github.com/openai/skills `skills/.system/skill-creator`, diaudit 19 Dec 2026. Bagian Codex (agents/openai.yaml, $skill-installer, CODEX_HOME) dibuang; format Muse yang berlaku di bawah ini.

## Format custom skill Muse

- Lokasi: `~/workspace/custom-skills/<nama-skill>/SKILL.md`, nama folder huruf kecil dengan tanda hubung.
- Frontmatter YAML: `name` (sama dengan nama folder) dan `description` (kapan skill dipakai, pemicu eksplisit, batasan). Contoh nyata: `fast-clue-research`, `muse-active-learning`.
- Isi: instruksi prosedural ringkas, langkah bernomor, batas keamanan, dan rujukan file pendukung (`references/`, `scripts/`, `assets/`) yang hanya dibaca bila perlu.
- Script pendukung harus diaudit sebelum pertama dijalankan: network call, kredensial, perintah destruktif, dependensi. Jangan menginstal package tanpa kebutuhan dan persetujuan.

## Alur membuat skill

1. Pahami pemicu dan hasil yang diinginkan dari contoh nyata pengguna; jangan membuat skill generik tanpa kebutuhan.
2. Tulis SKILL.md: description menentukan kapan skill terpilih, jadi sebutkan pemicu dan kapan TIDAK dipakai.
3. Tambahkan referensi/script hanya bila menambah nilai nyata dibanding instruksi teks.
4. Backup versi lama sebelum menimpa skill yang ada (mis. `SKILL-v1-backup-<tanggal>.md`), jangan menghapus versi lama tanpa persetujuan.
5. Validasi: `python3 scripts/quick_validate.py <folder-skill>` untuk cek frontmatter, lalu pastikan skill terdaftar lewat pencarian skill Muse dan uji fungsi dasar yang aman (mis. script `--help`, scaffold ke /tmp).
6. Laporkan bukti uji, bukan klaim. Satu pengujian belum membuktikan keandalan penuh.
