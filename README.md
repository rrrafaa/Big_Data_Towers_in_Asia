# Big_Data_Towers_in_Asia

Dashboard Streamlit untuk eksplorasi dan prediksi menara telekomunikasi ASEAN berbasis data HDFS dan pipeline Spark/ML.

## Struktur singkat

- [Visualisasi_Web/app.py](Visualisasi_Web/app.py): halaman utama dashboard (analisis deskriptif awal).
- [Visualisasi_Web/pages/01-Analisis _Geografis.py](Visualisasi_Web/pages/01-Analisis%20_Geografis.py): zonasi geografis K-Means dan profil cluster.
- [Visualisasi_Web/pages/02-Analisis_Keandalan_Data.py](Visualisasi_Web/pages/02-Analisis_Keandalan_Data.py): keandalan data (GMM).
- [Visualisasi_Web/pages/03-Prediksi_Random_Forest.py](Visualisasi_Web/pages/03-Prediksi_Random_Forest.py): prediksi klasifikasi Random Forest.
- [Visualisasi_Web/utils/hdfs_connection.py](Visualisasi_Web/utils/hdfs_connection.py): koneksi HDFS dan helper pembacaan CSV.
- [Visualisasi_Web/utils/ui.py](Visualisasi_Web/utils/ui.py): tema, warna, dan komponen UI reusable.
- [Visualisasi_Web/test_koneksi.py](Visualisasi_Web/test_koneksi.py): uji koneksi HDFS sederhana.

## Mekanisme kode saat ini

### 1) Alur data

1. Pipeline Spark/ML menulis output ke HDFS sebagai folder berisi file CSV.
2. Dashboard membaca folder HDFS tersebut secara langsung saat halaman dibuka.
3. Data ditampilkan sebagai grafik Plotly dan tabel interaktif Streamlit.

### 2) Koneksi HDFS dan cache

- Koneksi HDFS memakai `InsecureClient` ke `http://localhost:9870` dengan user `marit`.
- Fungsi `read_csv_from_hdfs(path_hdfs)`:
	- melakukan `list` pada folder HDFS,
	- mengambil file `.csv` pertama,
	- membaca ke `pandas.DataFrame`.
- Fungsi dibungkus `@st.cache_data` agar refresh halaman tidak membebani HDFS.

Sumber kode: [Visualisasi_Web/utils/hdfs_connection.py](Visualisasi_Web/utils/hdfs_connection.py).

### 3) Tema dan komponen UI

- `apply_dashboard_styles()` menyuntikkan CSS global (latar gradasi, sidebar, kartu grafik, dan metric box).
- `chart_card(title, description)` adalah context manager untuk membungkus grafik di kartu berjudul.
- `PALETTE` dan `PALETTE_SCALE` dipakai sebagai skema warna konsisten.

Sumber kode: [Visualisasi_Web/utils/ui.py](Visualisasi_Web/utils/ui.py).

### 4) Halaman utama dashboard

Halaman utama di [Visualisasi_Web/app.py](Visualisasi_Web/app.py) berisi:

- Hero section yang menjelaskan proyek dan pipeline ML.
- Analisis deskriptif makro:
	- Top 10 operator (bar chart).
	- Komposisi teknologi radio (pie chart).
	- Sunburst hierarki regional (negara -> operator).
	- Top 3 operator per negara (grouped bar).
	- Tren pertumbuhan tahunan (line chart).
	- Rasio modernisasi usia data (bar chart).
- Expander untuk menampilkan sampel data HDFS mentah.

Semua dataset ditarik dari path HDFS di bawah `/Project_akhir/visualisasi_asean/`.

### 5) Analisis geografis (K-Means)

Halaman [Visualisasi_Web/pages/01-Analisis _Geografis.py](Visualisasi_Web/pages/01-Analisis%20_Geografis.py) menampilkan:

- KPI per cluster (jumlah menara, radius rata-rata, sampel sinyal).
- Peta centroid (scatter map) dan peta sebaran riil (sample) pada tab terpisah.
- Sunburst hierarki cluster -> negara -> operator.
- Dominasi teknologi jaringan (stacked bar) dan jangkauan wilayah (grouped bar).
- Expander tabel data mentah HDFS.

Path HDFS yang dipakai:

- `/Project_akhir/visualisasi_asean/profiling_cluster/stats_utama`
- `/Project_akhir/visualisasi_asean/profiling_cluster/Hierarki-Cluster-Lengkap`
- `/Project_akhir/visualisasi_asean/profiling_cluster/Dominasi-teknologi`
- `/Project_akhir/visualisasi_asean/profiling_cluster/Dominasi-Wilayah`
- `/Project_akhir/visualisasi_asean/profiling_cluster/sample_map_tower`

### 6) Uji koneksi

Jalankan [Visualisasi_Web/test_koneksi.py](Visualisasi_Web/test_koneksi.py) untuk memverifikasi HDFS:

- Mengecek akses root HDFS.
- Mengecek folder `/Project_akhir/visualisasi_asean`.

## Menjalankan dashboard

1. Pastikan HDFS aktif di `http://localhost:9870` dan folder HDFS sudah terisi data.
2. Instal dependensi Python yang dibutuhkan (streamlit, plotly, pandas, hdfs).
3. Jalankan dari folder Visualisasi_Web:

```bash
streamlit run app.py
```

## Catatan penting

- Setiap halaman membaca data langsung dari HDFS; bila data kosong, dashboard akan menampilkan peringatan.
- Pastikan path HDFS konsisten dengan output pipeline Spark/ML.
- Jika CSV di suatu folder lebih dari satu, saat ini yang dibaca adalah file `.csv` pertama.