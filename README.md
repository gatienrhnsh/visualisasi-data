# Visualisasi Data

Kumpulan proyek visualisasi data dari mata kuliah Visualisasi Data: **peta choropleth** untuk data spasial dan **analisis jaringan (network graph)** untuk data relasional.

| # | Proyek | Teknik | Library |
|---|---|---|---|
| 01 | [Peta Choropleth Kepadatan Penduduk Indonesia](01-peta-choropleth-kepadatan-penduduk/) | Choropleth, perbandingan metode klasifikasi warna, peta interaktif | GeoPandas, mapclassify, Folium |
| 02 | [Jaringan Kolaborasi Aktor Netflix](02-jaringan-kolaborasi-aktor-netflix/) | Network graph, centrality, community detection | NetworkX, python-louvain, Plotly |

> Dikerjakan sebagai tugas kelompok mata kuliah Visualisasi Data.

---

## 01 · Peta Choropleth Kepadatan Penduduk Indonesia (2021)

Memetakan kepadatan penduduk (jiwa/km²) di 34 provinsi dengan menggabungkan data BPS dan GeoJSON batas provinsi, lalu membandingkan tiga metode klasifikasi warna.

![Natural Breaks](01-peta-choropleth-kepadatan-penduduk/assets/natural_breaks.png)

**Temuan utama**
- **DKI Jakarta** adalah provinsi terpadat dengan **15.978 jiwa/km²**, sekitar 11× lebih padat dari Jawa Barat di posisi kedua (1.379 jiwa/km²). Tiga provinsi berikutnya juga berada di Pulau Jawa: Banten, DI Yogyakarta, dan Jawa Tengah.
- Provinsi terjarang ada di Kalimantan dan Papua, dengan **Kalimantan Utara** paling rendah (9 jiwa/km²).
- Karena Jakarta menjadi *outlier* ekstrem, metode **Equal Interval** membuat hampir semua provinsi jatuh di kelas warna terendah. **Natural Breaks** dan **Quantile** jauh lebih informatif untuk data yang timpang seperti ini.

| Equal Interval | Quantile |
|---|---|
| ![](01-peta-choropleth-kepadatan-penduduk/assets/equal_interval.png) | ![](01-peta-choropleth-kepadatan-penduduk/assets/quantile.png) |

**Tantangan data yang ditangani**
- Penulisan nama provinsi berbeda antara data BPS dan GeoJSON. Tanpa penyamaan nama, **4 provinsi hilang diam-diam saat join**: DKI Jakarta, DI Yogyakarta, Kepulauan Riau, dan Kepulauan Bangka Belitung. Notebook ini menormalisasi nama di kedua sisi dan mencetak nama yang belum cocok, sehingga semua 34 provinsi dipastikan ikut ter-join.
- File CSV BPS memiliki baris judul yang terbaca sebagai data dan nama kolom default (`Unnamed: 1`). Keduanya dirapikan sebelum analisis.

---

## 02 · Jaringan Kolaborasi Aktor Netflix

Membangun graf kolaborasi dari 150 judul Netflix pertama yang memiliki data pemeran. Setiap **node** adalah aktor, dan setiap **edge** menghubungkan dua aktor yang tampil di judul yang sama, dengan bobot sebanyak jumlah judul bersama.

![Komunitas Louvain](02-jaringan-kolaborasi-aktor-netflix/assets/graf_komunitas_louvain.png)

**Temuan utama**
- Graf terdiri atas **1.243 aktor** dan **6.738 relasi kolaborasi**. Metode Louvain menemukan **96 komunitas**.
- Aktor dengan *degree* dan *closeness centrality* tertinggi adalah Junko Takeuchi dan Chie Nakamura, sedangkan *eigenvector centrality* tertinggi dimiliki Daisuke Ono. Mereka berasal dari kelompok pengisi suara anime Jepang yang sering tampil bersama di banyak judul.
- *Betweenness centrality* tertinggi dimiliki Harris Yulin dan Denzel Washington. Keduanya menjadi "jembatan" antarkelompok aktor.
- Density keseluruhan graf rendah (0,0087). Pada komponen terhubung terbesar, diameter grafnya 11 dan rata-rata jarak terpendeknya 4,99.

**Catatan & keterbatasan**
- *Average clustering coefficient* bernilai sangat tinggi (0,96), tapi ini sebagian besar disebabkan oleh **cara graf dibangun**: semua aktor dalam satu judul otomatis saling terhubung, sehingga setiap judul membentuk satu klik penuh. Nilai ini tidak sepenuhnya mencerminkan kecenderungan aktor membentuk kelompok, sehingga klaim *small-world* perlu dibaca dengan hati-hati.
- Hanya 150 judul pertama yang dipakai, supaya graf masih bisa divisualisasikan dan dibaca dengan jelas.

---

## Sumber data

| Proyek | Data | Sumber |
|---|---|---|
| 01 | Kepadatan Penduduk menurut Provinsi, 2021 | Badan Pusat Statistik (BPS) |
| 01 | Batas provinsi Indonesia (`indonesia.geojson`) | Repositori `indonesia-geojson` di GitHub |
| 02 | Netflix Movies and TV Shows (`netflix_titles.csv`) | [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) |

Dataset tidak disertakan di repositori ini.

## Cara menjalankan

Kedua notebook dibuat di **Google Colab**.

1. Unduh dataset dari sumber di atas dan simpan di Google Drive.
2. Buka notebook di Colab, lalu sesuaikan `DATA_DIR` (proyek 01) atau `DATA_PATH` (proyek 02).
3. Pilih *Runtime → Run all*.

> Peta Folium (proyek 01) dan graf Plotly (proyek 02) bersifat interaktif dan **tidak tampil di pratinjau GitHub**. Buka notebook di Colab untuk melihat versi interaktifnya.

Untuk menjalankan secara lokal:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Struktur repositori

```
├── 01-peta-choropleth-kepadatan-penduduk/
│   ├── peta_choropleth_kepadatan_penduduk.ipynb
│   └── assets/
├── 02-jaringan-kolaborasi-aktor-netflix/
│   ├── jaringan_kolaborasi_aktor_netflix.ipynb
│   └── assets/
├── requirements.txt
└── README.md
```
