# Tourism Analytics Dashboard — Bali, Malang, Yogyakarta

Dashboard interaktif Streamlit untuk Final Project Analisis Data Statistik B:
*Analisis Preferensi, Rating, dan Segmentasi Wisatawan dalam Strategi Pengembangan Pariwisata di Bali, Malang, dan Yogyakarta*.

## Menjalankan

```bash
pip install -r requirements.txt
streamlit run app.py
```

Pemuatan pertama memerlukan sekitar 20–30 detik karena dataset Excel dibaca, lalu Apriori dan model dijalankan. Setelah itu hasilnya di-cache.

## Struktur

```
app.py              # entry point: navigasi, logo, filter global
analysis.py         # replikasi pipeline notebook (integrasi, dedup, fitur, uji, model)
theme.py            # palet warna, CSS kustom, template Plotly, komponen UI
filters.py          # filter global (destinasi, jenis perjalanan, asal, tahun)
views/              # 6 halaman dashboard
  1_overview.py     # Executive Overview
  2_exploration.py  # Eksplorasi Data (5 tab)
  3_statistics.py   # Uji chi-square + perbandingan rating
  4_modeling.py     # Matriks performa, affinity, association rules, regresi logistik vs KNN
  5_insights.py     # Temuan, strategi per destinasi, daftar aksi, keterbatasan
  6_explorer.py     # Tabel interaktif + unduh CSV
data/               # 9 tabel Excel Dataset 2 + deskripsi
assets/             # logo
.streamlit/         # tema dasar
```

## Catatan kesesuaian dengan notebook

- Semua statistik deskriptif, uji chi-square, matriks performa, affinity index, association rules, dan daftar aksi
  dihitung ulang dengan kode yang sama seperti notebook. Angkanya cocok dengan output notebook.
- **Metrik model dan odds ratio** ditampilkan persis dari output notebook. Split `StratifiedGroupKFold` bisa sedikit berbeda
  antarversi scikit-learn, jadi replikasi model ditaruh terpisah dalam expander.
- Halaman Overview, Eksplorasi, dan Data Explorer mengikuti filter global. Halaman Statistik, Lanjutan, dan Insight memakai
  data penuh, sesuai hasil notebook.
- Hal yang ditambahkan dashboard dan diberi label jelas: versi matriks dengan median per wilayah, cek sensitivitas chi-square
  tanpa kategori *Tidak Diketahui*, dan residual terstandar.
