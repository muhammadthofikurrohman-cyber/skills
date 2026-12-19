---
name: openai-jupyter-notebook
description: Buat/scaffold/edit Jupyter notebook (.ipynb) untuk eksperimen, eksplorasi data, atau tutorial memakai template bawaan. Pakai bila pengguna minta notebook. Adaptasi Muse dari openai/skills jupyter-notebook (Apache-2.0).
---

# Jupyter Notebook (adaptasi Muse)

Sumber: github.com/openai/skills `skills/.curated/jupyter-notebook`, diaudit 19 Dec 2026. Script `scripts/new_notebook.py` hanya menulis file .ipynb dari template di `assets/`; tanpa network, tanpa instalasi.

## Alur

1. Tentukan jenis: eksperimen (`assets/experiment-template.ipynb`) atau tutorial (`assets/tutorial-template.ipynb`). Baca `references/notebook-structure.md` dan pola terkait (`experiment-patterns.md`/`tutorial-patterns.md`) seperlunya.
2. Scaffold dengan `python3 scripts/new_notebook.py --help` untuk opsi, lalu buat notebook di folder kerja pengguna (bukan folder skill).
3. Isi sel secara bertahap: tujuan, setup, data, analisis, kesimpulan. Setiap sel kode harus bisa dijalankan berurutan dari atas; nyatakan dependensi, jangan menginstal package tanpa persetujuan.
4. Validasi dengan `references/quality-checklist.md`: output bersih, tidak ada secret/seed di sel, angka yang diklaim berasal dari output nyata.
5. Untuk analisis trading/Taostats Thofik, notebook adalah alat eksplorasi; keputusan dan submit tetap mengikuti aturan tugas asalnya.
