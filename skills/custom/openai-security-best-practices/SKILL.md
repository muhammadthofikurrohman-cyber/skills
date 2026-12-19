---
name: openai-security-best-practices
description: Review keamanan kode per bahasa/framework (Python, JS/TS, Go) memakai referensi resmi OpenAI. Pakai hanya bila pengguna eksplisit minta review keamanan/best-practice keamanan, misalnya sebelum submit bounty make.fun. Adaptasi Muse dari openai/skills security-best-practices (Apache-2.0).
---

# Security Best Practices (adaptasi Muse)

Sumber: github.com/openai/skills `skills/.curated/security-best-practices`, diaudit 19 Dec 2026. Isinya murni instruksi + referensi, tanpa script eksekusi.

## Cara pakai

1. Identifikasi bahasa/framework kode yang direview, lalu baca hanya file referensi yang cocok di `references/` (mis. `python-fastapi-web-server-security.md`, `javascript-typescript-react-web-frontend-security.md`, `golang-general-backend-security.md`).
2. Review kode terhadap referensi itu: autentikasi, otorisasi, validasi input, injection, XSS/CSRF, pengelolaan secret, deserialisasi, SSRF, keamanan dependensi.
3. Laporkan temuan dengan lokasi file/baris, tingkat risiko, dan perbaikan konkret. Pisahkan fakta terbaca dari dugaan.
4. Jangan mengubah kode tanpa persetujuan pengguna untuk perubahan spesifik itu; untuk bounty make.fun, aturan submit Thofik tetap berlaku penuh.

## Batas keamanan

- Jangan pernah mencetak nilai secret/kredensial yang ditemukan; sebut lokasi dan jenisnya saja, sarankan rotasi.
- Referensi menyebut pola berbahaya (eval, os.system, dll) sebagai contoh yang harus dihindari, bukan untuk dijalankan.
