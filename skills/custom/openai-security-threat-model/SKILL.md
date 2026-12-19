---
name: openai-security-threat-model
description: Threat modeling berbasis repo — trust boundary, aset, kemampuan penyerang, abuse path, mitigasi — ditulis sebagai Markdown ringkas. Pakai hanya bila pengguna eksplisit minta threat model/AppSec. Adaptasi Muse dari openai/skills security-threat-model (Apache-2.0).
---

# Security Threat Model (adaptasi Muse)

Sumber: github.com/openai/skills `skills/.curated/security-threat-model`, diaudit 19 Dec 2026. Tanpa script; hanya instruksi + referensi.

## Alur

1. Kumpulkan input: path repo, penggunaan, model deployment, paparan internet, ekspektasi auth. Gunakan `references/prompt-template.md` untuk ringkasan repo dan kontrak outputnya.
2. Petakan komponen, data store, integrasi eksternal, entrypoint; pisahkan runtime dari CI/build/test. Jangan mengklaim komponen/kontrol tanpa bukti di repo.
3. Turunkan trust boundary konkret (protokol, auth, enkripsi, validasi, rate limit), aset yang menggerakkan risiko, dan entrypoint.
4. Kalibrasi kemampuan penyerang yang realistis, termasuk non-kemampuan agar severity tidak membengkak.
5. Enumerasi ancaman sebagai abuse path menuju aset; sedikit tapi berkualitas. Prioritaskan likelihood × impact dengan justifikasi, perhitungkan kontrol yang sudah ada.
6. Validasi asumsi kunci ke pengguna (1–3 pertanyaan terarah) sebelum laporan final; bila tidak terjawab, nyatakan asumsi tersisa dan pengaruhnya.
7. Rekomendasikan mitigasi spesifik per lokasi/komponen, bedakan yang sudah ada (dengan bukti) vs usulan.
8. Quality check: semua entrypoint tercakup, tiap boundary terwakili, asumsi eksplisit, format sesuai `references/prompt-template.md`. Tulis hasil ke `<nama-repo>-threat-model.md`.

Panduan prioritas: High = RCE pre-auth, bypass auth, akses lintas tenant, eksfiltrasi data sensitif, pencurian key/token, sandbox escape. Medium = DoS terarah, paparan data parsial, bypass rate-limit berdampak. Low = kebocoran info non-sensitif, DoS berbiaya mitigasi rendah.
