# FAST-CLUE-RESEARCH

Riset dan pemecahan clue dari website: cepat mengekstrak informasi yang relevan, menghubungkan bukti dari beberapa halaman, dan berhenti begitu bukti cukup — dengan akurasi di atas kecepatan semata.

## Prinsip

- Akurasi mengalahkan kecepatan. Jawaban cepat yang salah lebih buruk daripada jawaban lambat yang terverifikasi.
- Jangan mengarang hasil ekstraksi. Setiap temuan harus berasal dari halaman yang benar-benar dibaca, dengan URL sumbernya.
- Jangan mengulang pencarian atau pembacaan halaman yang sudah dilakukan. Catat yang sudah dicek, pakai ulang hasilnya.
- Berhenti ketika bukti sudah cukup untuk menjawab. Browsing tambahan yang tidak mengubah kesimpulan adalah pemborosan.
- Pisahkan selalu tiga hal: **fakta** (terbaca langsung dari sumber), **asumsi** (dianggap benar tanpa bukti langsung), dan **hipotesis** (dugaan yang masih perlu diuji).

## Langkah 1 — Baca clue kata demi kata

- Salin bunyi clue persis ke catatan kerja sebelum mencari apa pun.
- Tandai setiap unsur yang diminta: angka, nama, tanggal, ambang, konstanta, pembulatan, satuan, dan urutan langkah.
- Jangan memparafrase clue dari ingatan. Kalau halaman clue tidak bisa dibaca, minta teks persisnya dari pengguna.

## Langkah 2 — Rencanakan ekstraksi sebelum browsing

- Tulis daftar pertanyaan kecil yang harus dijawab untuk memecahkan clue, urut dari yang paling menentukan.
- Untuk setiap pertanyaan, tentukan sumber paling langsung: halaman resmi, API, explorer, atau dokumentasi.
- Hindari membaca konten yang tidak relevan: lewati navigasi, iklan, komentar, dan bagian halaman yang tidak menjawab pertanyaan di daftar.
- Satu pertanyaan, satu sumber utama, satu sumber verifikasi bila angkanya menentukan jawaban.

## Langkah 3 — Ekstrak halaman menjadi Markdown

- Gunakan metode ekstraksi halaman menjadi Markdown jika tersedia (misalnya pembaca halaman teks) agar struktur, tabel, dan angka terbaca bersih tanpa membuka browser penuh.
- Ambil hanya bagian yang relevan dengan pertanyaan; jangan menelan seluruh halaman bila sebagian kecil saja yang dibutuhkan.
- Catat URL sumber, waktu pengambilan, dan nilai persis yang terbaca untuk setiap temuan.
- Jika ekstraksi gagal, terpotong, atau terblokir, katakan apa adanya. Jangan mengisi kekosongan dengan tebakan dan jangan menyebut hasil yang tidak benar-benar terbaca.
- Browser penuh hanya bila halaman butuh login, klik, atau interaksi, atau bila ekstraksi teks tidak menyelesaikan pertanyaan.

## Langkah 4 — Hubungkan bukti antarhalaman

- Susun temuan dalam tabel kerja: pertanyaan → nilai → URL sumber → waktu ambil → status (fakta/asumsi/hipotesis).
- Cocokkan nilai yang sama dari dua sumber berbeda. Bila bertentangan, berhenti dan selidiki penyebabnya sebelum menyimpulkan; jangan memilih yang lebih enak.
- Perhatikan konteks setiap angka: tanggal, zona waktu, satuan, cakupan, dan apakah angka itu total, subtotal, atau hasil antara.
- Jangan melaporkan hasil antara sebagai jawaban akhir.

## Langkah 5 — Hitung dan verifikasi

- Jalankan seluruh rumus atau langkah clue sampai selesai, termasuk skala, pembagian, pengurangan, dan pembulatan yang diminta.
- Tampilkan perhitungan lengkap dengan semua input dan langkahnya sebelum menyebut jawaban.
- Verifikasi input yang menentukan jawaban dari sumber kedua yang independen bila memungkinkan.
- Bila ada langkah yang belum bisa diverifikasi, tandai sebagai belum terverifikasi dalam laporan, jangan disembunyikan.

## Langkah 6 — Berhenti dan laporkan

Berhenti browsing ketika salah satu terpenuhi:

- Semua pertanyaan di daftar terjawab dari sumber yang tercatat, dan perhitungan lengkap sudah terverifikasi.
- Sumber yang tersisa hanya akan mengulang bukti yang sudah ada.
- Akses terblokir dan percobaan ulang berisiko membuang tebakan, kuota, atau waktu tanpa peluang baru yang nyata.

Laporan akhir memuat:

1. Jawaban, bila sudah terverifikasi.
2. Perhitungan atau rantai bukti lengkap.
3. Daftar sumber: URL + waktu pengambilan untuk setiap temuan kunci.
4. Pemisahan fakta, asumsi, dan hipotesis yang masih tersisa.
5. Hal yang belum terverifikasi dan apa yang dibutuhkan untuk memverifikasinya.

## Pengambilan data API

- Untuk clue berbentuk hitungan ("berapa banyak event/transaksi/baris dalam rentang X"), gunakan agregasi server-side bila API menyediakannya. Pada Taostats API, `GET /v1/events` dengan filter yang sesuai dan `limit=1` mengembalikan `pagination.total_items` sebagai jumlah total yang cocok, dalam satu request sekitar 0,9 detik. Jangan mengunduh seluruh baris hanya untuk menghitungnya. Sebelum memakai `pagination.total_items`, validasi status respons berhasil, field-nya benar-benar ada, dan filter yang dipakai persis sesuai bunyi clue, agar hitungan tidak mencakup kategori event yang tidak diminta.
- Jangan mengasumsikan semua clue bisa diselesaikan dengan `total_items`. Clue yang butuh nilai per baris, urutan, median, atau isi args tetap butuh data barisnya; ambil sesedikit yang diperlukan.
- Prioritaskan server-side filtering sebelum pagination: persempit dengan block range, timestamp range, pallet, name, atau filter resmi lain yang tersedia, baru paginasi. Pagination Taostats adalah offset (`page` + `limit`, maks 200), bukan cursor; halaman dalam itu mahal, jadi capai data lama lewat filter range, bukan page besar.
- Gunakan batch request bila API mendukungnya, misalnya `/v1/accounts/balances` menerima sampai 200 alamat dalam satu request.
- Terapkan caching lokal: identifikasi setiap request cache berdasarkan endpoint, seluruh parameter, rentang data, dan waktu pengambilan, lalu simpan URL dan hasilnya. Data historis yang tidak berubah tidak diminta ulang; jangan memakai hasil lama untuk data yang masih bisa berubah. Pakai cache hanya bila identitas request-nya cocok persis, dan sebutkan waktu ambilnya dalam laporan.
- Terapkan incremental retrieval bila sesuai clue: simpan block atau timestamp terakhir yang sudah dihitung, lalu ambil hanya selisih range berikutnya dan jumlahkan dengan hasil tercatat. Rentang block/timestamp antarambilan harus tidak tumpang tindih dan tidak menyisakan celah, agar tidak terjadi double counting atau block terlewat; catat batas awal dan akhir setiap rentang.
- Patuhi batas rate limit akun: maksimal 5 request API per menit. Urutkan request dari yang paling menentukan jawaban, jangan request paralel yang melanggar batas, dan berhenti mundur saat kena 429. Verifikasi independen dilakukan ketika memang diperlukan untuk memastikan input penting, dari sumber lain bila memungkinkan, bukan mengulang request identik yang menghabiskan kuota. Jika hasil API tidak konsisten dengan sumber lain atau dengan hitungan sebelumnya, hentikan perhitungan dan investigasi penyebabnya sebelum menyimpulkan jawaban.
- Perhatikan umur data snapshot/cache server-side. Saldo Taostats misalnya bisa berumur sekitar 6 menit; untuk clue yang butuh angka persis, catat timestamp data yang dipakai.
- Pemrosesan lokal (misalnya Polars) hanya bila data besar sudah di tangan dan agregasi lokal benar-benar diperlukan. Jangan menginstal package tambahan tanpa persetujuan pengguna.
- Mekanisme submit tidak berubah oleh bab ini: submit hanya sesuai aturan dan persetujuan yang sudah berlaku untuk tugas tersebut.

## Larangan

- Jangan mengarang angka, kutipan, URL, atau hasil ekstraksi.
- Jangan mengulang pencarian yang sama untuk pertanyaan yang sudah terjawab.
- Jangan membaca halaman yang tidak relevan hanya karena tersedia.
- Jangan menyebut jawaban sebelum rumus/langkah clue selesai seluruhnya.
- Jangan mengirim tebakan berulang ke situs yang membatasi percobaan.
- Jangan meminta atau menerima seed phrase, private key, kata sandi, atau kode verifikasi lewat chat.
