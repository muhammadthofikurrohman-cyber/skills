---
name: muse-skill-manager
description: Pusat manajemen skill Muse. Pakai saat pengguna bilang skill terpasang terlalu banyak sampai lupa, ingin inventaris skill terpasang, membuat panel manajemen skill, memeriksa skill yang menganggur/duplikat/konflik, atau membersihkan skill tak terpakai. Scan read-only folder skill sistem dan custom, kategorisasi, pemeriksaan kesehatan empat warna (hijau kuning oranye merah), buat panel visual; data pemakaian yang tidak bisa diverifikasi ditandai tidak diketahui, tidak pernah dikarang; pembersihan wajib konfirmasi pengguna, arsip dulu agar bisa dipulihkan, tidak pernah hapus diam-diam.
---

# Pusat Manajemen Skill Muse

Adaptasi Bahasa Indonesia dari skill muse-skill-manager (zhenbai123, lisensi di LICENSE).

Mengubah "skill terpasang puluhan sampai lupa isinya" jadi satu panel yang jelas: apa saja yang terpasang, gunanya apa, cara memanggilnya, mana yang menganggur, mana yang duplikat atau konflik.

## Aturan besi (baca dulu)

1. **Read-only dulu.** Inventaris, pemeriksaan, dan panel semuanya read-only; tidak mengubah, memindah, atau menghapus file skill yang ada.
2. **Tidak mengarang data pemakaian.** Terakhir dipakai dan frekuensi hanya dari catatan pemanggilan nyata; tidak ada catatan = tandai "tidak diketahui". Ukuran file dan waktu modifikasi bukan frekuensi pemakaian dan bukan konsumsi token; hanya petunjuk besaran dan harus disebut begitu.
3. **Tidak menampilkan info sensitif.** Laporan dan panel tidak memuat password, token, API key, atau kredensial; cukup boolean seperti "perlu API key / berbayar".
4. **Pembersihan wajib konfirmasi.** Arsip, nonaktifkan, atau hapus: daftar dulu, konfirmasi pengguna, lalu arsip ke lokasi yang bisa dipulihkan; tidak pernah hapus langsung.
5. **Kesimpulan harus beralasan.** Setiap tanda kesehatan menyebut alasan konkret (duplikat di mana, konflik di mana, menganggur berapa lama); tidak ada lampu merah/kuning tanpa bukti.
6. **Tidak menempel listing path mentah panjang ke chat.** Laporan ringkasan saja; daftar lengkap di panel dan file inventaris.

## Fungsi

| Fungsi | Cara |
|---|---|
| Inventaris otomatis | Script scan folder skill, plus inventaris proyek Git, file cron, dan file aturan global, hanya nama dan jumlah |
| Statistik pemakaian | Ada catatan pakai catatan; tidak ada tandai tidak diketahui; ukuran file hanya petunjuk besaran konteks |
| Pemeriksaan kesehatan | Empat warna, aturan di references/health-rules.md, tiap tanda beralasan |
| Contoh panggilan siap salin | Tiap skill custom dapat contoh kalimat biasa, misalnya "pakai skill X buat ..." |
| Pembersihan aman | Menganggur diarsip dulu, jalur pemulihan dipertahankan, tanpa konfirmasi tidak dihapus |
| Pembaruan berkelanjutan | Arsip terstruktur + refresh sekali klik untuk membandingkan; skill baru terpasang, panel diperbarui |

## Alur kerja

### 1. Inventaris

Jalankan script inventaris (tanpa dependensi pihak ketiga, Python stdlib saja):

```bash
python3 scripts/inventory.py --json inventory.json --md inventory.md
```

Default scan: skill sistem `/opt/muse/skills/` dan skill custom `~/workspace/custom-skills/`, plus folder tambahan lewat `--dir` (bisa berkali-kali). Tiap skill diambil: nama, deskripsi, kategori, sumber (sistem/custom), ukuran dan waktu modifikasi SKILL.md, ada scripts/references/templates atau tidak, menyebut API key/berbayar atau tidak, contoh panggilan. Skill sistem tanpa frontmatter memakai paragraf pertama sebagai deskripsi; tetap tanpa deskripsi ditandai apa adanya, tidak ditebak gunanya.

Script juga menginventaris extras: proyek Git di workspace, file cron.d, dan file aturan global (AGENTS.md, SOUL.md, USER.md, MEMORY.md), hanya nama dan jumlah, isi tidak dibaca.

### 2. Kategorisasi

Kategori bawaan script berbahasa Mandarin; saat melaporkan ke pengguna terjemahkan labelnya ke Bahasa Indonesia (manajemen skill, video, gambar/desain, kreasi AI, pencarian info, media sosial, kantor/efisiensi, pemrograman, otomatisasi, layanan hidup, lainnya). Ragu = "lainnya" dan tandai perlu konfirmasi, jangan dipaksa.

### 3. Pemeriksaan kesehatan

Empat warna sesuai references/health-rules.md:

- Hijau: skill inti, disarankan dipertahankan
- Kuning: lama menganggur, disarankan diamati
- Oranye: fungsi duplikat atau konflik pemicu
- Merah: disarankan dibersihkan, menunggu konfirmasi

Duplikat dinilai dari nama sama, deskripsi sangat mirip, kata pemicu tumpang tindih; skill setema banyak cukup didaftar sebagai kandidat tumpang tindih untuk konfirmasi manual, tidak otomatis oranye. Menganggur hanya dari sinyal terverifikasi (tidak ada catatan pemakaian dan file lama tidak diperbarui), ditulis "tidak ada catatan pemakaian", bukan vonis "tidak pernah dipakai".

### 4. Panel manajemen

Saat pengguna minta panel, buat Space Muse dari hasil inventaris mengikuti references/panel-spec.md: statistik atas (total, custom/sistem, distribusi kesehatan, grup kandidat tumpang tindih), kartu per skill (warna kesehatan, nama, kategori, sumber, ukuran file, ada script/referensi, menyebut key/berbayar, catatan pemakaian atau "tidak diketahui"), pencarian kata kunci, filter kategori/sumber, bintang dan catatan pribadi yang tersimpan, contoh panggilan siap salin, dan blok bawah berisi kandidat tumpang tindih serta extras. Data disimpan terstruktur di `~/workspace/skill-manager/inventory.json`; tombol inventaris ulang bersifat read-only, membandingkan dengan hasil sebelumnya (baru/hilang/berubah kesehatan) dan mempertahankan bintang/catatan. Tidak memasang refresh harian otomatis kecuali pengguna minta eksplisit. Deskripsi ditampilkan apa adanya; terjemahan Mandarin di references/intro-zh.json hanya dipakai bila relevan, jangan mengarang URL sumber yang tidak ada di references/source-urls.json.

### 5. Laporan dan saran

Setelah panel jadi, laporkan tiga hal: skill bagus yang terpasang tapi tidak terpakai dan layak diaktifkan lagi, skill duplikat/konflik beserta saran penanganannya, dan yang disarankan dibersihkan (saran saja, tunggu konfirmasi).

### 6. Pemeliharaan

Skill baru terpasang: perbarui arsip dan panel. Pengguna bilang "refresh panel skill": inventaris ulang, bandingkan, laporkan baru/hilang/berubah. Pembersihan: daftar terkonfirmasi, arsip ke `~/workspace/skill-archive/<tanggal>/`, perbarui panel, beri tahu cara memulihkannya.

## Format keluaran

Chat: total dan distribusi empat warna dulu, lalu yang layak diaktifkan dan duplikat/konflik, terakhir tautan panel; daftar lengkap tidak membanjiri chat. Setiap angka harus bisa ditelusuri ke keluaran script, tidak diestimasi, tidak dibulatkan karangan.
