# Prediksi Kualitas Tidur Mahasiswa Berdasarkan Tingkat Smartphone Addiction Menggunakan Decision Tree

Kelompok 4, Metodologi Penelitian, Teknik Informatika, Universitas Palangka Raya.

Prediktor: skor SAS-SV (X1) dan durasi penggunaan HP per hari (X2). Target: kualitas tidur dari skor global PSQI (0 = baik, ≤5; 1 = buruk, >5).

> **Catatan data:** berkas di folder `data/` adalah data simulasi, bukan jawaban responden nyata. Ganti dengan ekspor Google Form asli (format kolom sama) sebelum hasilnya dilaporkan sebagai temuan penelitian.

## Struktur

```
notebooks/
  01_Uji_Validitas.ipynb              corrected item-total SAS-SV dan komponen PSQI
  02_Uji_Reliabilitas.ipynb           Cronbach's Alpha SAS-SV dan PSQI
  03_Decision_Tree_Kualitas_Tidur.ipynb   split 80:20, GridSearchCV, evaluasi, feature importance, pohon
data/
  Data Mentah Metopen.xlsx            jawaban mentah Google Form (untuk notebook 01 dan 02)
  DATASET_SCORING.xlsx                ID, SAS-SV (X1), Durasi HP (X2), PSQI, Kualitas Tidur (Y) (untuk notebook 03)
outputs/                              tabel dan gambar hasil
```

## Cara menjalankan

Buka tiap notebook di Google Colab (Open in Colab dari GitHub) dan jalankan berurutan 01, 02, 03. Saat sel upload muncul, pilih file dari folder `data/` sesuai catatan di atas. Di komputer sendiri, taruh file data di folder yang sama dengan notebook.
