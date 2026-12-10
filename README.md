# Pengaruh Pengalaman Kerja, Pola Kerja Remote, Ukuran Organisasi, dan Tingkat Pendidikan terhadap Gaji Tahunan Developer Perangkat Lunak di Asia Tenggara

Lampiran Project UAS Probabilitas dan Statistika (Analisis Statistik Terapan Bidang Informatika), Magister Informatika, Universitas Negeri Surabaya.

- **Metode:** Regresi Linier Berganda (OLS, standard error robust HC3)
- **Penulis:** Hilda Bernika (26051905030) dan Titik Ambar Wati (26051905020)
- **Dosen pengampu:** Dr. Wiyli Yustanti, S.Si., M.Kom.

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `Notebook_Regresi_Stack_Overflow_2024.ipynb` | Notebook lengkap dengan output (jalankan di Google Colab) |
| `data/data_bersih.csv` | Data final 245 observasi hasil Langkah 4 (dihasilkan notebook) |
| `data/` (opsional) | Data mentah tidak disertakan karena berukuran sekitar 160 MB; unduh dari tautan di `DESKRIPSI_SUMBER_DATA.md` |
| `hasil/tabel_koefisien.csv`, `hasil/output_model.txt` | Tabel koefisien dan ringkasan model (dihasilkan Langkah 8) |
| `hasil/tabel_koefisien_ringkas.csv` | Salinan ringkas tabel koefisien dari output notebook |
| `gambar/` | Histogram, boxplot, Q-Q plot, dan plot residual |
| `DESKRIPSI_SUMBER_DATA.md` | Sumber data, kriteria seleksi, jumlah data |
| `requirements.txt` | Daftar paket dan versi |

## Cara menjalankan ulang

1. Buka https://colab.research.google.com, lalu unggah notebook (File, Upload notebook).
2. Jalankan seluruh sel (Runtime, Run all). Data diunduh otomatis dari repositori resmi Stack Overflow (1-3 menit).
3. Hasil (CSV, gambar, txt) muncul di panel berkas Colab.

Lingkungan: Python 3.13.18 (Google Colab); versi paket pada `requirements.txt`.

Hasil utama: n = 245; F (robust) = 34,325, p < 0,001; R2 = 0,520; R2 terkoreksi = 0,496.
