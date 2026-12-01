# Aturan Coding
Dokumen ini berisi aturan agent dalam coding, untuk struktur folder projek lihat di `Readme.md`. 

## Aturan Wajib : 
1. **Import di Paling Atas:** Setiap mengimpor modul/library, selalu letakkan di cell paling atas notebook.
2. **Laporan Bahasa Manusia:** Selalu buat laporan singkat ke user terkait apa saja yang baru dikerjakan setelah selesai coding (dalam bahasa manusia yang mudah dipahami).
3. **Dataset Bersifat Read-Only:** Dilarang keras mengubah, menimpa, atau menghapus file asli di dalam folder `dataset/`.
4. **Gunakan Path Relatif:** Saat memuat data, selalu gunakan path relatif (misalnya `../dataset/youtube_educational_content.csv`), jangan pernah pakai path absolut (`/home/sulthan/...`).
5. **Reproducibility:** Wajib menyertakan `random_state=42` pada setiap proses yang mengandung unsur acak (splitting, sampling, modeling, clustering).
6. **Sertakan Penjelasan Markdown:** Setiap menambahkan tahap penting (preprocessing, modeling, evaluasi), tambahkan cell Markdown singkat yang menjelaskan tujuan dan interpretasi hasilnya.
7. **Edit Secara Terarah:** Jangan menghapus atau menimpa cell yang sudah dibuat sebelumnya tanpa izin. Cukup modifikasi atau tambahkan cell sesuai tugas yang sedang diminta.
8. **Izin Sebelum Install Library:** Gunakan library yang sudah ada di `.venv`. Jika butuh menginstal package baru, konfirmasi ke user terlebih dahulu sebelum menjalankan `pip install`.
9. **Kerapian Output & Grafik:** Jangan mencetak seluruh DataFrame (gunakan .describe(), .info(), .head() atau ringkasan agregat). Setiap visualisasi wajib memiliki judul, label sumbu X/Y yang jelas.
10. **Branch**: Jangan buat branch mandiri, itu tugas developer.
11. **Commit & Push**: Jangan commit push sendiri, itu tugas developer.