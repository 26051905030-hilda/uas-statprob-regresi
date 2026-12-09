# Deskripsi Sumber Data

- **Nama survei:** Stack Overflow Developer Survey 2024
- **Penerbit:** Stack Overflow
- **Waktu pengumpulan:** Mei 2024
- **Halaman survei:** https://survey.stackoverflow.co/2024
- **Berkas data (CSV):** https://github.com/StackExchange/Survey/raw/refs/heads/main/packages/archive/2024/results.csv
- **Jenis data:** sekunder, terbuka, tanpa identitas pribadi (satu baris = satu responden, kolom `ResponseId`)
- **Jumlah responden awal:** 65.437 (global)
- **Kriteria seleksi:**
  1. Negara: Indonesia, Malaysia, Singapore, Philippines, Viet Nam, Thailand (1.331 responden)
  2. Status kerja mengandung "Employed, full-time" dan kolom ConvertedCompYearly, WorkExp, RemoteWork, OrgSize, EdLevel terisi lengkap (259 responden)
  3. Kategori OrgSize dan EdLevel dapat dikelompokkan (freelancer, "I don't know", dan "Something else" dibuang), WorkExp <= 50 tahun, gaji di antara persentil ke-1 dan ke-99
- **Jumlah data final:** 245 observasi (Indonesia 68, Malaysia 43, Singapura 38, Vietnam 37, Filipina 31, Thailand 28)
- **Variabel:** Y = ln(ConvertedCompYearly); X1 = WorkExp; X2 = RemoteWork (Kantor/Hybrid/Remote); X3 = OrgSize (Kecil/Menengah/Besar); X4 = EdLevel (BawahS1/S1/S2S3); kontrol = Country
- **Catatan:** analisis bersifat deterministik (tanpa unsur acak), sehingga tidak memerlukan random seed.
