# Pengaruh Segmentasi Thresholding HSV dan K-Means terhadap Klasifikasi Penyakit Daun Tomat Menggunakan SVM

## Deskripsi
Penelitian ini membandingkan pengaruh segmentasi **Thresholding HSV** dan
**K-Means** terhadap klasifikasi **Early Blight** dan **Late Blight** pada daun
tomat menggunakan **Support Vector Machine (SVM) kernel RBF**. Tiga skenario
diuji dengan pra-pemrosesan, ekstraksi fitur, dan skema evaluasi yang sama:

1. **Tanpa segmentasi lesi** (B0), 26 fitur
2. **Thresholding HSV** (E1), 27 fitur
3. **K-Means pada kanal a dan b ruang warna Lab** (E2), 27 fitur

Naskah artikel disusun untuk Jurnal Ilmiah BETRIK. Proyek ini merupakan tugas
UAS mata kuliah Pengolahan Citra Digital, Program Studi Teknik Komputer,
Fakultas Teknik, Universitas Negeri Makassar.

## Hasil Utama (data uji 200 citra)
| Skenario | Akurasi | F1 makro | ROC-AUC |
|---|---|---|---|
| Tanpa segmentasi | 0,910 | 0,9097 | 0,9590 |
| Thresholding HSV | 0,910 | 0,9100 | 0,9667 |
| K-Means | 0,875 | 0,8749 | 0,9514 |

- Parameter terpilih Thresholding HSV: H_bawah = 25, H_atas = 85, V_lesi = 70
- Parameter terpilih K-Means: K = 2
- SVM terpilih: C = 10 pada ketiga skenario
- Waktu segmentasi (satu proses, satu thread): Thresholding HSV 0,76 ms/citra,
  K-Means 149,44 ms/citra (sekitar 197 kali lebih lambat). Nilai waktu dapat
  bervariasi antar-run tergantung beban perangkat.
- Uji McNemar eksak: tidak ada perbedaan signifikan antarskenario
  (p = 1,000; 0,167; 0,210)

Kesimpulan: segmentasi lesi belum terbukti meningkatkan akurasi pada dataset
ini, tetapi Thresholding HSV jauh lebih efisien secara komputasi.

## Dataset
- Sumber: PlantVillage melalui Kaggle, dataset *Tomato Leaf Disease* oleh
  kaustubhb999: https://www.kaggle.com/datasets/kaustubhb999/tomatoleaf
- Berisi 11.000 citra daun tomat dalam 10 kelas. Penelitian ini hanya memakai
  2 kelas: `Tomato___Early_blight` dan `Tomato___Late_blight`.
- Format RGB 256 × 256 piksel.
- Setelah pembersihan (5 citra latih dihapus): 2.195 citra.

| Subset | Early Blight | Late Blight | Total |
|---|---|---|---|
| Latih (folder `train`) | 999 | 996 | 1.995 |
| Uji (folder `val`) | 100 | 100 | 200 |

Dataset **tidak diunggah** ke repository ini karena ukurannya besar. Unduh dari
link Kaggle di atas.

## Fitur
| Kelompok | Jumlah | Keterangan |
|---|---|---|
| Warna HSV | 6 | rata-rata dan simpangan baku kanal H, S, V |
| Tekstur GLCM | 20 | contrast, dissimilarity, homogeneity, energy, correlation pada 0°, 45°, 90°, 135° (jarak 1 piksel, 32 level abu-abu) |
| Rasio area lesi | 1 | luas lesi / luas daun (tidak dipakai pada skenario tanpa segmentasi) |

## Struktur Repository
```
├── eksperimen_segmentasi_svm.ipynb   # notebook eksperimen
├── requirements.txt                  # daftar library
├── README.md
├── archive (4).zip                   # dataset hasil unduhan (Anda letakkan sendiri)
├── tomato/                           # dibuat otomatis oleh notebook (hasil ekstrak zip)
│   ├── train/{Tomato___Early_blight, Tomato___Late_blight}/
│   └── val/{Tomato___Early_blight, Tomato___Late_blight}/
└── hasil/                            # dibuat otomatis oleh notebook (keluaran)
```

## Cara Menjalankan
1. Clone repository:
   ```
   git clone https://github.com/mujasss/segmentasi-hsv-kmeans-svm-daun-tomat.git
   cd segmentasi-hsv-kmeans-svm-daun-tomat
   ```
2. Pasang library (disarankan Python 3.11):
   ```
   pip install -r requirements.txt
   ```
3. Unduh dataset dari Kaggle, lalu letakkan file zip-nya di folder yang sama
   dengan notebook dengan nama **`archive (4).zip`**. Jika nama zip Anda
   berbeda, ubah variabel `ZIP_PATH` pada sel konfigurasi (sel ke-5) notebook.
4. Jalankan notebook:
   ```
   jupyter notebook eksperimen_segmentasi_svm.ipynb
   ```
5. Pilih **Kernel → Restart & Run All**. Notebook akan mengekstrak 2 kelas
   yang dipakai dari zip ke folder `tomato/`, membersihkan data, menjalankan
   ketiga skenario, lalu menyimpan keluaran ke folder `hasil/`.

Catatan:
- Seluruh proses acak memakai seed 42.
- Hasil ekstraksi fitur disimpan sebagai cache `.npy` di folder `hasil/`
  sehingga jalannya berikutnya lebih cepat.
- Untuk uji cepat, ubah `SUBSAMPLE = None` menjadi misalnya `SUBSAMPLE = 100`
  pada sel konfigurasi.

## Keluaran Notebook (folder `hasil/`)
- `ringkasan_pembersihan.csv`: ringkasan audit dan pembersihan data
- `e1_grid_search.csv`: hasil grid search 27 kombinasi Thresholding HSV
- `e2_pilih_K.csv`: hasil pemilihan K = 1 sampai 10
- `ringkasan_hasil.csv`: ringkasan kinerja ketiga skenario
- `mcnemar.csv`: hasil uji McNemar
- `ablasi_rasio.csv`: ablasi fitur rasio lesi
- `waktu_segmentasi.csv`: waktu segmentasi per citra
- `parameter_terpilih.json`: parameter segmentasi dan SVM terpilih
- `prediksi_uji.npz`: prediksi pada data uji
- `hist_hue.png`, `grafik_pilih_K.png`, `gambar4_contoh_segmentasi.png`,
  `cek_visual_segmentasi.png`: gambar

## Lingkungan Eksperimen
Python 3.11.8, Jupyter Notebook, Windows 10, prosesor AMD64 (8 core logis),
RAM 7,4 GB, tanpa GPU.

## Anggota Kelompok
- Fitri Afrianti
- Muja Adila Setiawan
- Yasrin
- Nur Azizah Eka Budiarti

## Dosen Pengampu
- Nur Azizah Eka Budiarti, S.Kom., M.Kom.
- Muhammad Fadhulullah Kh.TQ, S.Si., M.C.S.(AI)

## Sitasi dan Lisensi
Dataset: PlantVillage. Gunakan sesuai ketentuan lisensi dataset asli di Kaggle.
