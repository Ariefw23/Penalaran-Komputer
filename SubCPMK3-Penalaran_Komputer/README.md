# Sistem Case-Based Reasoning (CBR) – Analisis Putusan Cerai Gugat

> **Mata Kuliah:** Penalaran Komputer  
> **Semester:** Genap Tahun Akademik 2025/2026  
> **Fakultas Teknik Informatika – Universitas Muhammadiyah Malang**

---

## Deskripsi Proyek

Proyek ini mengimplementasikan sistem **Case-Based Reasoning (CBR)** berbasis Python untuk mendukung analisis putusan pengadilan pada perkara **Perdata Agama – Cerai Gugat**. Dataset yang digunakan berasal dari **Direktori Putusan Mahkamah Agung Republik Indonesia**, dengan dokumen putusan Pengadilan Agama yang telah diproses menjadi teks terstruktur.

Sistem ini mengikuti siklus CBR lengkap:
1. **Membangun Case Base** – Ekstraksi dan preprocessing 40 dokumen PDF putusan.
2. **Case Representation** – Ekstraksi metadata dan feature engineering dari setiap putusan.
3. **Case Retrieval** – Pencarian kasus paling mirip menggunakan TF-IDF dan cosine similarity.
4. **Case Solution Reuse** – Reuse solusi putusan menggunakan weighted similarity dan majority vote.
5. **Model Evaluation** – Evaluasi performa retrieval, reuse, dan analisis error.

---

## Struktur Repository

```bash
cbr-putusan-cerai-gugat/
├── data/
│   ├── raw/                    # Teks putusan hasil preprocessing (.txt)
│   │   ├── case_001.txt
│   │   ├── case_002.txt
│   │   └── ...
│   ├── processed/              # Data terstruktur hasil representasi
│   │   ├── cases.csv
│   │   └── cases.json
│   ├── eval/                   # Data evaluasi dan metrik
│   │   ├── queries.json
│   │   ├── retrieval_metrics.csv
│   │   └── prediction_metrics.csv
│   └── results/                # Hasil prediksi solusi
│       └── predictions.csv
├── logs/
│   └── cleaning.log            # Log proses pembersihan dokumen
├── notebooks/
│   └── PenlalaranKomputer_CBR_Putusan_Cerai_Gugat.ipynb
├── output/
│   ├── confusion_reuse_weighted.png
│   ├── label_distribution.png
│   └── model_performance.png
├── README.md
└── requirements.txt
```

---

## Instalasi

### Prasyarat
- Python 3.8 atau lebih baru
- Google Colab (direkomendasikan) **atau** Jupyter Notebook lokal

### Install Dependencies

```bash
pip install -r requirements.txt
```

Atau jika menggunakan Google Colab, pustaka berikut sudah dipasang di Cell 0 notebook:

```python
import subprocess, sys
subprocess.run([sys.executable, '-m', 'pip', 'install', '-q', 'pdfplumber'])
subprocess.run([sys.executable, '-m', 'pip', 'install', '-q', 'pdfminer.six'])
subprocess.run([sys.executable, '-m', 'pip', 'install', '-q', 'nltk'])
subprocess.run([sys.executable, '-m', 'pip', 'install', '-q', 'scikit-learn'])
subprocess.run([sys.executable, '-m', 'pip', 'install', '-q', 'matplotlib'])
subprocess.run([sys.executable, '-m', 'pip', 'install', '-q', 'seaborn'])
```

---

## Cara Menjalankan Pipeline

### Menggunakan Google Colab
1. Upload notebook ke Google Colab.
2. Siapkan folder PDF putusan di Google Drive pada path:
   ```bash
   /MyDrive/Putusan Penalaran/DATA 40 DOKUMEN PUTUSAN/
   ```
3. Jalankan semua cell secara berurutan dari Cell 0 sampai Cell 6.
4. Output akan tersimpan otomatis di:
   ```bash
   /MyDrive/Putusan Penalaran/
   ```

### Menggunakan Jupyter Notebook Lokal
1. Clone repository:
   ```bash
   git clone https://github.com/Ariefw23/Penalaran-Komputer.git
   cd Penalaran-Komputer
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Ubah konfigurasi path pada Cell 1:
   ```python
   BASE_PATH = "./Putusan Penalaran"
   DATA_PATH = f"{BASE_PATH}/DATA 40 DOKUMEN PUTUSAN"
   ```

4. Jalankan notebook:
   ```bash
   jupyter notebook notebooks/PenlalaranKomputer_CBR_Putusan_Cerai_Gugat.ipynb
   ```

---

## Dataset

| Atribut | Detail |
|---|---|
| Sumber | [Direktori Putusan Mahkamah Agung RI](https://putusan3.mahkamahagung.go.id) |
| Domain Perkara | Perdata Agama – Cerai Gugat |
| Jumlah Dokumen | 40 putusan |
| Format Asli | PDF |
| Format Hasil | TXT, CSV, JSON |
| Label Utama | `cerai_gugat` |

---

## Metode yang Digunakan

| Tahap CBR | Metode |
|---|---|
| Preprocessing | `pdfplumber`, regex cleaning, normalisasi teks |
| Representasi Teks | TF-IDF, n-gram 1–2, sublinear TF |
| Retrieval | Cosine Similarity |
| Solution Reuse | Weighted Similarity, Majority Vote |
| Evaluasi | Accuracy, Precision, Recall, F1-score |
| Visualisasi | Confusion Matrix, Label Distribution, Model Performance |

---

## Hasil Evaluasi

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Retrieval SVM | 0.3750 | 0.0750 | 0.2000 | 0.1091 |
| Retrieval NB | 0.3750 | 0.0750 | 0.2000 | 0.1091 |
| Reuse Weighted | 0.3750 | 0.0750 | 0.2000 | 0.1091 |
| Reuse Majority | 0.3750 | 0.0750 | 0.2000 | 0.1091 |
| SVM Klasifikasi | 0.3750 | 0.0714 | 0.1667 | 0.1000 |
| NB Klasifikasi | 0.3750 | 0.0750 | 0.2000 | 0.1091 |

> **Catatan:** Nilai evaluasi dapat berubah tergantung pada hasil preprocessing, label yang digunakan, dan konsistensi metadata di setiap dokumen. Pada notebook ini, fokus utama adalah retrieval dan reuse solusi untuk perkara cerai gugat.

---

## Output yang Dihasilkan

Setelah notebook dijalankan, file output yang akan terbentuk antara lain:
- `data/raw/case_001.txt` sampai `case_040.txt`
- `data/processed/cases.csv`
- `data/processed/cases.json`
- `data/eval/queries.json`
- `data/eval/retrieval_metrics.csv`
- `data/eval/prediction_metrics.csv`
- `data/results/predictions.csv`
- `output/confusion_reuse_weighted.png`
- `output/label_distribution.png`
- `output/model_performance.png`

---

## Rekomendasi Pengembangan

1. Gunakan **embedding semantik** seperti IndoBERT atau Sentence-BERT agar pencarian kasus lebih akurat.
2. Tambahkan fitur khusus yang membedakan unsur cerai gugat, misalnya alasan perceraian, petitum, dan amar putusan.
3. Gunakan label yang lebih sesuai dengan konteks cerai gugat, bukan label pasal pidana.
4. Terapkan **confidence threshold** agar sistem dapat menolak hasil yang terlalu rendah kemiripannya.
5. Evaluasi retrieval dengan metrik tambahan seperti **Precision@k** dan **MRR**.

---

## Tim Pengembang

| Nama | NIM |
|---|---|
| Muhammad Saleh Arief Wibowo | 202310370311037 |

---

## Lisensi

Proyek ini dibuat untuk keperluan akademik sebagai tugas mata kuliah Penalaran Komputer, Fakultas Teknik Informatika, Universitas Muhammadiyah Malang.
