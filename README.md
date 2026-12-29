[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/assyifanfj/segmentasi-kesehatan-ibu-negoro-angin/blob/main/negoro_angin.ipynb)

# Segmentasi Profil Kesehatan Ibu Hamil Menggunakan K-Means, Hierarchical Clustering, dan DBSCAN

**Mata Kuliah:** Fundamental Data Science  
**Universitas Islam Indonesia**  
**Kelompok:** Negoro Angin

## Anggota Kelompok dan Pembagian Tugas

| No | Nama | NIM | Model | Tanggung Jawab |
|----|------|-----|-------|----------------|
| 1 | Assyifa Nur Fauziyah Jaelani (**Ketua**) | 25523200 | K-means | Koordinasi kelompok, penyusunan identitas kelompok dan rumusan masalah, penulisan `README.md`, serta pengelolaan repository GitHub |
| 2 | Ahmad Azzuri Pakalessy | 25523120 | Hierarchical Clustering | Pemilihan dan deskripsi dataset, *data understanding*, *preprocessing* (*missing value*, penghapusan data duplikat, seleksi fitur, dan *standard scaling*) |
| 3 | Aufaa Luthfia Surya | 25523197 | DBSCAN | Evaluasi seluruh model (*Silhouette Score* dan *Davies-Bouldin Index*), penyusunan tabel perbandingan, penentuan model terbaik, serta analisis dan kesimpulan |
| 4 | Umami Rosana Mukhson | 25523199 | - | *Exploratory Data Analysis* (EDA) beserta visualisasi dan temuannya, serta pembuatan profil dan visualisasi *cluster* dari model terbaik |

## Deskripsi Proyek

Proyek ini membangun dan membandingkan tiga algoritma *clustering* (*unsupervised learning*) untuk mengelompokkan profil kesehatan ibu hamil berdasarkan enam indikator tanda vital klinis. Alur kerja mencakup pemahaman data, *preprocessing* (penghapusan duplikat dan *scaling*), EDA, pemodelan, evaluasi, penentuan model terbaik, hingga interpretasi profil *cluster* dan rekomendasi tindak lanjut medis.

## Dataset

| Komponen | Keterangan |
|----------|------------|
| Nama dataset | Maternal Health Risk Data Set |
| Sumber | [UCI Machine Learning Repository (ID: 863)](https://archive.ics.uci.edu/dataset/863/maternal+health+risk) / [Kaggle Mirror](https://www.kaggle.com/datasets/csafrit2/maternal-health-risk-data) |
| Jumlah baris | 1.014 baris awal (452 baris unik setelah penghapusan duplikat) |
| Jumlah fitur | 6 fitur numerik (`Age`, `SystolicBP`, `DiastolicBP`, `BS`, `BodyTemp`, `HeartRate`) |
| Kolom yang tidak dipakai | `RiskLevel` (label kelas risiko) |

## Algoritma yang Digunakan

1. K-Means (`n_clusters=4`, `random_state=25523200`)
2. Hierarchical Clustering (`n_clusters=4`, `linkage='ward'`)
3. DBSCAN (`eps=1.20`, `min_samples=7`)

## Struktur Repository
```
.
├── dataset/
│   └── maternal_health_risk.csv
├── README.md
└── negoro_angin.ipynb
```

## Hasil Evaluasi

| Model | Parameter | Jumlah Cluster | Noise | Silhouette Score | Davies-Bouldin Index |
|-------|-----------|----------------|-------|------------------|----------------------|
| K-Means | `n_clusters=4, random_state=25523200` | 4 | 0 (0.00%) | 0.3044 | 1.1817 |
| Hierarchical (Ward) | `n_clusters=4, linkage='ward'` | 4 | 0 (0.00%) | 0.2906 | 1.1692 |
| DBSCAN | `eps=1.20, min_samples=7` | 5 (non-noise) | 76 (16.81%) | 0.1804 | 0.9895 |

**Model terbaik:** K-Means ($K = 4$), karena memperoleh *Silhouette Score* tertinggi di antara ketiga model ($0{,}3044$), memetakan seluruh 452 data unik tanpa membuang data sebagai *noise*, serta menghasilkan empat segmen klinis yang jelas.

## Cara Menjalankan

1. Klik tombol **Open In Colab** di bagian atas README ini.
2. Dataset dibaca otomatis dari repository ini (`dataset/maternal_health_risk.csv`), dengan UCI Repository sebagai cadangan, jadi tidak perlu mengunggah file manual.
3. Jalankan seluruh sel dari atas ke bawah (**Runtime > Run all**).

## Teknologi

Python, Google Colab, pandas, NumPy, matplotlib, seaborn, scikit-learn, SciPy.
