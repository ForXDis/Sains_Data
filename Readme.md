# Sains Data — Klasifikasi Konten Viral & Clustering

Proyek analisis data pada dataset `youtube_educational_content.csv` (6.025 baris, 41 kolom) untuk memprediksi konten viral dan mengelompokkan karakteristik video edukasi YouTube.

## Cakupan Tugas
1. **Klasifikasi Konten Viral (`is_viral`):** Membangun dan membandingkan 3 model klasifikasi serta menentukan model terbaik beserta penjelasannya.
2. **Clustering:** Membangun dan membandingkan 2 model clustering serta menentukan model terbaik beserta penjelasannya.
3. **Analisis Cluster:** Menyusun profil dan interpretasi tiap cluster berdasarkan model clustering terbaik.

## Struktur Direktori
```text
Sains_Data/
├── .venv/                           # Virtual environment Python (tidak di-commit)
├── dataset/
│   └── youtube_educational_content.csv  # Dataset utama
├── src-klasifikasi/
│   └── eksperimen-klasifikasi.ipynb      # Notebook eksperimen & evaluasi klasifikasi
├── src-clustering/
│   └── eksperimen-cluster.ipynb     # Notebook eksperimen, evaluasi, & analisis cluster
├── Agents.md                        # Aturan & batasan kerja untuk AI coding agent
├── .gitignore                       # Daftar file/folder yang diabaikan Git
└── Readme.md                        # Dokumentasi struktur dan panduan proyek
```


> **Catatan:** Lihat [`Agents.md`](Agents.md) untuk aturan coding yang wajib dipatuhi AI agent (import di atas, path relatif, `random_state=42`, dataset read-only, dll).
