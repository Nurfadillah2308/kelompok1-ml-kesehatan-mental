# Klasifikasi Kategori Keparahan Depresi dan Kecemasan Mahasiswa Gen-Z Indonesia

Proyek Mata Kuliah Pemelajaran Mesin — Kelompok 1 (Jurusan Teknik Informatika, UIN Alauddin Makassar)

## Anggota Kelompok
- Muh. Habib Fahrezy (60200124127)
- Muhammad Akbar Fisal (60200124132)
- Muhammad Mufti Ali Iwan (60200124162)
- Nur Rahma Karyadi (60200124017)
- A. Reski Nur Fadillah (60200124006)

## Deskripsi Singkat & Ringkasan Hasil
Proyek ini membangun model klasifikasi multikelas untuk memetakan tingkat keparahan gejala depresi dan kecemasan mahasiswa (*Minimal*, *Ringan*, *Sedang*, dan *Berat / Kritis*) berdasarkan 18 fitur akademik, finansial, gaya hidup, dan psikososial. Model final **Tuned Random Forest** mencapai **Macro F1-Score = 0,8668 ± 0,0058** pada validasi silang 5-*fold* dan **Macro F1 = 0,9002** (`95% Bootstrap CI: [0,8837; 0,9145]`) pada 2.000 data uji.

## Struktur Repositori
- `data/`: Dataset mentah (`indonesia_kesehatan_mental_gen_z_akademik_enriched_2026 (1).csv`)
- `notebooks/mlfinal-project.ipynb`: Notebook eksplorasi data (EDA), audit kebocoran data, *pipeline* pra-pemrosesan, pemodelan, *tuning*, dan evaluasi
- `models/model_final_rf.joblib`: Model final *Tuned Random Forest* tersimpan
- `results/experiments.csv`: Tabel rekapitulasi hasil eksperimen validasi silang dan data uji
- `docs/Laporan minggu1.pdf`: Laporan ringkas proyek Minggu 1
- `requirements.txt`: Daftar pustaka Python yang digunakan

## Sumber Dataset
- **Kaggle:** `luthfimuthathohirin/indonesia-kesehatan-mental-gen-z-akademik-2026`
- **Lisensi:** CC0 1.0 (Domain Publik)
- **Tanggal Unduh:** April 2026

## Cara Menjalankan Notebook
1. Pastikan Python $\ge$ 3.10 telah terpasang.
2. Instal seluruh dependensi melalui terminal:
   ```bash
   pip install -r requirements.txt
