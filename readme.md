# Pengaruh Penghapusan Stopword dan Preservasi Negasi pada Klasifikasi Sentimen Berbasis SVM

Repository ini berisi implementasi eksperimen penelitian mengenai pengaruh strategi *text preprocessing*, khususnya penghapusan *stopword* dan preservasi kata negasi, terhadap kinerja klasifikasi sentimen ulasan produk *e-commerce* berbahasa Indonesia menggunakan algoritma **Support Vector Machine (SVM)**.

Penelitian membandingkan tiga skenario prapemrosesan dengan menggunakan dataset PRDECT-ID, ekstraksi fitur TF-IDF, dan klasifikasi SVM dengan kernel linear.

## Tujuan Penelitian

Penelitian ini bertujuan untuk menganalisis pengaruh perbedaan strategi penghapusan *stopword* terhadap kinerja klasifikasi sentimen serta mengevaluasi peran preservasi kata negasi dalam mempertahankan informasi polaritas pada ulasan pelanggan.

## Dataset

Dataset yang digunakan adalah **Product Reviews Dataset for Emotions Classification Tasks - Indonesian (PRDECT-ID)** yang diperkenalkan oleh Sutoyo et al. (2022).

Karakteristik dataset:
- Jumlah data: 5.400 ulasan produk.
- Sumber ulasan: Tokopedia.
- Kategori produk: 29 kategori.
- Bahasa: Indonesia.
- Atribut masukan: `Customer Review`.
- Atribut target: `Sentiment`.
- Kelas sentimen: `Positive` dan `Negative`.

Distribusi kelas sentimen:

| Label | Jumlah | Persentase |
|---|---:|---:|
| Positive | 2.579 | 47,76% |
| Negative | 2.821 | 52,24% |
| **Total** | **5.400** | **100%** |

Dataset tidak disertakan dalam repository ini. Pengguna dapat memperoleh dataset melalui sumber publikasi aslinya.

**Referensi dataset:**

Sutoyo, R., Achmad, S., Chowanda, A., Andangsari, E. W., & Isa, S. M. (2022). PRDECT-ID: Indonesian product reviews dataset for emotions classification tasks. *Data in Brief, 44*, 108554. https://doi.org/10.1016/j.dib.2022.108554

## Skenario Eksperimen

Penelitian membandingkan tiga skenario *text preprocessing* berikut.

### 1. Baseline

Menggunakan daftar *stopword* standar bahasa Indonesia. Kata negasi dan kata penguat yang termasuk dalam daftar tersebut ikut dihapus.

### 2. Tanpa Stopword

Tidak melakukan penghapusan *stopword*. Seluruh kata dipertahankan setelah proses pembersihan teks dasar.

### 3. Modified Stopword

Menggunakan penghapusan *stopword* secara selektif dengan mempertahankan kata negasi dan kata penguat tertentu.

Kata yang dipertahankan meliputi:

- **Negasi:** `tidak`, `tdk`, `gak`, `ga`, `nggak`, `enggak`, `kurang`, `bukan`, `belum`, `jangan`, `tanpa`.
- **Kata penguat:** `sangat`, `terlalu`.

Ketiga skenario menggunakan proses pembersihan dasar yang sama, yaitu:
1. Case folding.
2. Penghapusan karakter non-alfabet menggunakan regular expression.
3. Normalisasi spasi.

## Metodologi

Tahapan eksperimen meliputi:

1. Memuat dataset PRDECT-ID.
2. Melakukan pembersihan teks dasar.
3. Menerapkan tiga skenario *text preprocessing*.
4. Membagi dataset menjadi data latih dan data uji menggunakan stratified split.
5. Melakukan ekstraksi fitur menggunakan TF-IDF.
6. Melatih model klasifikasi menggunakan Linear SVM.
7. Melakukan evaluasi menggunakan 5-Fold Stratified Cross Validation dan data uji.
8. Menganalisis hasil klasifikasi dan kesalahan prediksi.

### Konfigurasi Eksperimen

| Parameter | Konfigurasi |
|---|---|
| Total dataset | 5.400 ulasan |
| Data latih | 4.320 ulasan (80%) |
| Data uji | 1.080 ulasan (20%) |
| Pembagian data | Stratified Split |
| Random state | 42 |
| Ekstraksi fitur | TF-IDF |
| N-gram range | (1, 2) |
| Algoritma | Linear Support Vector Machine |
| Cross validation | 5-Fold Stratified |
| Evaluasi | Accuracy, Precision, Recall, F1-Score |
| Analisis tambahan | Confusion Matrix dan Error Analysis |

Pada proses validasi silang, TF-IDF dan SVM digunakan dalam sebuah pipeline agar pembentukan kosakata dan bobot TF-IDF dilakukan berdasarkan data pelatihan pada setiap fold.

## Struktur Repository

```text
svm-sentiment-stopword-negation/
│
├── notebooks/
│   ├── 01_Baseline_SVM_Stopword_Standar.ipynb
│   ├── 02_Eksperimen1_SVM_Tanpa_Stopword.ipynb
│   └── 03_Eksperimen2_SVM_Modified_Stopword.ipynb
│
├── results/
│   ├── skenario1baseline/
│   ├── skenario2noStopWord/
│   └── skenario3modifiedStopWord/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Hasil Eksperimen

### Hasil 5-Fold Stratified Cross Validation

| Skenario | Rata-rata Akurasi | Standar Deviasi |
|---|---:|---:|
| Baseline | 92,11% | 0,45% |
| Tanpa Stopword | **95,46%** | 0,52% |
| Modified Stopword | 95,12% | 0,81% |

Skenario Tanpa Stopword memperoleh rata-rata akurasi validasi tertinggi sebesar 95,46%.

### Hasil Evaluasi Data Uji

| Metrik | Baseline | Tanpa Stopword | Modified Stopword |
|---|---:|---:|---:|
| Accuracy | 92,04% | 94,91% | 94,91% |
| Precision | 92,83% | **96,57%** | 96,01% |
| Recall | 90,31% | 92,64% | **93,22%** |
| F1-Score | 91,55% | 94,56% | **94,59%** |

### Ringkasan Confusion Matrix

| Komponen | Baseline | Tanpa Stopword | Modified Stopword |
|---|---:|---:|---:|
| True Negative (TN) | 528 | 547 | 544 |
| False Positive (FP) | 36 | 17 | 20 |
| False Negative (FN) | 50 | 38 | 35 |
| True Positive (TP) | 466 | 478 | 481 |
| Prediksi Benar | 994 | 1.025 | 1.025 |
| Prediksi Salah | 86 | 55 | 55 |

Hasil eksperimen menunjukkan bahwa Tanpa Stopword memperoleh akurasi validasi tertinggi dan Precision tertinggi. Sementara itu, Modified Stopword memperoleh Recall dan F1-Score tertinggi.

Kedua skenario tersebut menghasilkan akurasi pengujian yang sama, yaitu 94,91%, dengan 55 kesalahan klasifikasi.

Temuan ini menunjukkan bahwa preservasi negasi berpotensi mempertahankan informasi polaritas dalam teks ulasan, tetapi belum memberikan peningkatan kinerja klasifikasi yang dominan dibandingkan skenario Tanpa Stopword.

## Cara Menjalankan Notebook

1. Clone repository:

```bash
git clone https://github.com/dipszi6/svm-sentiment-stopword-negation.git
```

2. Masuk ke direktori repository:

```bash
cd svm-sentiment-stopword-negation
```

3. Instal dependensi yang tercantum pada `requirements.txt`:

```bash
pip install -r requirements.txt
```

4. Siapkan dataset PRDECT-ID sesuai struktur dan lokasi file yang digunakan dalam notebook.

5. Buka Jupyter Notebook:

```bash
jupyter notebook
```

6. Jalankan notebook sesuai skenario eksperimen yang ingin direproduksi.

**Catatan:** Pastikan lokasi dataset pada notebook telah disesuaikan dengan direktori penyimpanan dataset di lingkungan masing-masing.

## Teknologi dan Library

Eksperimen menggunakan Python dengan library pendukung untuk pengolahan data, ekstraksi fitur teks, dan klasifikasi machine learning.

Komponen utama:
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Referensi

Sutoyo, R., Achmad, S., Chowanda, A., Andangsari, E. W., & Isa, S. M. (2022). PRDECT-ID: Indonesian product reviews dataset for emotions classification tasks. *Data in Brief, 44*, 108554. https://doi.org/10.1016/j.dib.2022.108554

## Author

**Pradipa Amanta**

https://github.com/Dipszi6/

---

*Repository ini disusun sebagai dokumentasi implementasi eksperimen penelitian klasifikasi sentimen ulasan produk e-commerce menggunakan SVM.*