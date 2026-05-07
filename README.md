# 🏪 Blok M UMKM Data Mining

> Sistem data mining end-to-end untuk menganalisis pola penjualan, segmentasi pedagang, prediksi aktivitas, dan rekomendasi toko pada UMKM kawasan Blok M, Jakarta Selatan — berbasis data publik dan API terbuka.

---

## 📌 Latar Belakang

Kawasan Blok M adalah salah satu pusat perdagangan dan kuliner terbesar di Jakarta Selatan. Ratusan UMKM beroperasi di sana, mulai dari warung makan, toko kelontong, hingga merchant F&B online di platform GoFood dan GrabFood. Sayangnya, sebagian besar pemilik UMKM tidak punya akses ke data analitik yang memadai untuk pengambilan keputusan bisnis — seperti kapan harus menambah stok, produk apa yang sering dibeli bersamaan, atau pelanggan mana yang paling loyal.

Proyek ini hadir untuk menjawab permasalahan itu. Dengan memanfaatkan data publik yang tersedia secara bebas (Google Maps, GoFood, BPS, Jakarta Open Data, BMKG), kita bisa menghasilkan insight bisnis yang actionable tanpa harus punya akses ke database internal UMKM.

---

## 🎯 Tujuan Proyek

| # | Tujuan | Algoritma |
|---|---|---|
| 1 | Menemukan kombinasi produk yang sering dibeli bersamaan | Apriori |
| 2 | Mengelompokkan toko berdasarkan performa dan aktivitas | K-Means Clustering |
| 3 | Meramalkan volume penjualan 7/14/30 hari ke depan | Prophet + ARIMA |
| 4 | Merekomendasikan toko yang relevan ke pelanggan | Collaborative Filtering (SVD) |

---

## 🗂️ Struktur Proyek

```
blokm-datamining/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/                        # Data mentah hasil scraping & API
│   └── processed/                  # Data bersih siap pakai
├── notebooks/
│   ├── 01_pengambilan_data.ipynb   # Scraping & API calls
│   ├── 02_preprocessing_eda.ipynb  # Cleaning, EDA, konstruksi RFM
│   ├── 03_apriori_asosiasi.ipynb   # Association rules mining
│   ├── 04_kmeans_segmentasi.ipynb  # Customer segmentation
│   ├── 05_prophet_prediksi.ipynb   # Time series forecasting
│   └── 06_collaborative_filtering.ipynb  # Recommendation system
└── output/
    ├── figures/                    # Semua grafik hasil analisis
    └── reports/                    # CSV hasil algoritma
```

---

## 📦 Sumber Data

Semua data diambil **langsung dari sumber hidup** menggunakan `requests` dan `BeautifulSoup`. Tidak ada file CSV eksternal dari Kaggle atau Google Drive yang digunakan sebagai sumber utama.

| Sumber | Endpoint / URL | Data yang Diambil |
|---|---|---|
| **Google Maps Places API** | `maps.googleapis.com/maps/api/place/nearbysearch` | Nama toko, rating, jumlah ulasan, koordinat GPS |
| **BPS Web API** | `webapi.bps.go.id/v1/api/...domain/3171` | Data ekonomi UMKM Jakarta Selatan |
| **Jakarta Open Data** | `data.jakarta.go.id/api/action/datastore_search` | Direktori UMKM terdaftar per kelurahan |
| **GoFood (web scraping)** | `gofood.co.id/jakarta/restaurants` | Nama merchant, kategori menu, rating, kisaran harga |
| **BMKG Open Data** | `data.bmkg.go.id/.../DigitalForecast-DKIJakarta.xml` | Suhu, kelembaban, curah hujan harian |

> Data hasil fetch disimpan sebagai cache lokal di `data/raw/` dan hanya diambil ulang jika sudah lebih dari 7 hari.

---

## 🔬 Penjelasan Algoritma

### 1. Apriori — Association Rule Mining

**Masalahnya apa?**
Pemilik warung di Blok M nggak tahu produk mana yang sering dibeli bareng. Harusnya mereka tahu supaya bisa bikin paket promo atau naruh produk yang berdekatan di rak.

**Cara kerjanya gimana?**
Apriori nyari kombinasi item yang sering muncul bareng dalam satu transaksi. Misalnya dari 500 transaksi, ternyata 65% yang beli minuman juga beli gorengan — itu jadi sebuah *association rule*.

**Parameter yang dipakai:**
- `min_support = 0.3` → kombinasi harus muncul minimal di 30% transaksi
- `min_confidence = 0.7` → kalau beli A, 70% kemungkinan beli B
- `min_lift = 1.2` → hubungannya lebih kuat dari kebetulan (lift = 1 = nggak ada asosiasi)

**Output untuk bisnis:**
- Daftar pasangan/kombinasi produk yang sering bareng
- Rekomendasi bundle promo
- Panduan tata letak produk di toko

---

### 2. K-Means Clustering — Segmentasi UMKM

**Masalahnya apa?**
Dinas UMKM atau asosiasi pedagang Blok M mau kasih program bantuan, tapi nggak tahu toko mana yang butuh apa. Toko yang sudah bagus performanya tentu butuh program yang beda dibanding toko yang hampir tutup.

**Cara kerjanya gimana?**
K-Means ngelompokin toko berdasarkan kesamaan nilai RFM:
- **Recency** → seberapa baru toko ini masih aktif
- **Frequency** → seberapa sering dikunjungi pelanggan (proxy: jumlah ulasan)
- **Monetary** → kualitas layanan (proxy: rating Google Maps)

K-Means nyari titik tengah (*centroid*) dari setiap cluster dan ngasignin setiap toko ke cluster yang centroid-nya paling dekat.

**Kenapa k=4?**
Karena dari hasil *Elbow Method* dan *Silhouette Score*, k=4 adalah titik di mana penambahan cluster nggak lagi ngasih penurunan error yang signifikan. Selain itu, 4 segmen ini juga intuitif secara bisnis.

**Output untuk bisnis:**
- **VIP** → rating dan ulasan sangat tinggi, masih aktif. Program: sertifikat UMKM Unggulan, prioritas tampil di platform
- **Loyal** → performa stabil. Program: pelatihan digital marketing, akses KUR
- **Casual** → aktivitas sporadis. Program: subsidi biaya listing, program referral
- **At-Risk** → hampir tutup. Program: pendampingan intensif, akses modal mikro

---

### 3. Prophet + ARIMA — Prediksi Penjualan

**Masalahnya apa?**
Pemilik UMKM sering kekurangan stok di akhir pekan atau pas Lebaran karena nggak punya prediksi kapan bakal ramai. Kalau bisa tahu 7–30 hari ke depan, mereka bisa prepare lebih awal.

**Cara kerjanya gimana?**

**Prophet** (model utama) mendekomposisi time series jadi tiga komponen:
- **Tren** → pertumbuhan jangka panjang
- **Seasonality** → pola mingguan (akhir pekan vs weekday) dan tahunan (Ramadan, Lebaran)
- **Regressor eksternal** → curah hujan dari BMKG. Hujan deras = kunjungan turun

**ARIMA** dipakai sebagai pembanding klasik. Modelnya lebih sederhana tapi bagus juga untuk baseline.

**Parameter Prophet yang dipakai:**
- `yearly_seasonality=True` → tangkap pola Ramadan, Lebaran, liburan sekolah
- `weekly_seasonality=True` → tangkap lonjakan weekend
- `changepoint_prior_scale=0.05` → sensitivitas rendah biar nggak overfitting ke lonjakan sesaat
- `add_regressor('curah_hujan')` → korelasi aktivitas dengan cuaca

**Output untuk bisnis:**
- Grafik prediksi 30 hari ke depan dengan confidence interval 95%
- Identifikasi hari tersibuk dan tersenyap dalam sebulan ke depan
- Perbandingan akurasi Prophet vs ARIMA (MAE, RMSE, MAPE)

---

### 4. Collaborative Filtering (SVD) — Sistem Rekomendasi

**Masalahnya apa?**
Platform agregator UMKM Blok M mau nampilin *"Toko yang mungkin kamu suka"* kayak Tokopedia atau GoFood. Tapi gimana caranya tahu pelanggan A bakal suka toko B yang belum pernah dikunjungi?

**Cara kerjanya gimana?**
SVD (Singular Value Decomposition) nyari pola tersembunyi dari matriks rating user–toko. Intinya: kalau user A dan user B punya pola kunjungan yang mirip, dan user B pernah ngasih rating tinggi ke toko X, maka user A kemungkinan juga bakal suka toko X.

Secara matematis, matriks rating R (user × toko) didekomposisi jadi:
```
R ≈ U × Σ × Vᵀ
```
- **U** → preferensi tersembunyi tiap user
- **Σ** → seberapa penting tiap dimensi laten
- **Vᵀ** → karakteristik tersembunyi tiap toko

Mengalikan balik ketiga matriks ini menghasilkan prediksi rating untuk semua pasangan user–toko, termasuk yang belum pernah dikunjungi.

**Parameter yang dipakai:**
- `n_factors = 50` → jumlah dimensi laten
- Evaluasi dengan **5-fold cross validation**
- Metrik: RMSE dan MAE

**Kenapa tidak pakai scikit-surprise?**
Library diganti ke `scipy.sparse.linalg.svds` untuk lebih ringan dan fleksibel, tanpa dependensi tambahan yang berat.

**Output untuk bisnis:**
- Top-10 rekomendasi toko untuk tiap pelanggan
- Hanya rekomendasikan toko yang belum pernah dikunjungi
- Dilengkapi info segmen toko dari hasil K-Means

---

## 🛠️ Cara Install & Menjalankan

### Prasyarat

- Python 3.9+
- Jupyter Notebook atau JupyterLab
- API key Google Maps (gratis trial di Google Cloud Console)
- API key BPS (gratis di webapi.bps.go.id)

### 1. Clone Repo

```bash
https://github.com/jojohyperbackend-hub/BlokM-datamining.git
cd BlokM-datamining
```

> Ganti `username` dengan username GitHub kamu.

### 2. Install Dependensi

**Pakai pip (PowerShell / CMD):**
```powershell
pip install -r requirements.txt
```

**Atau install manual:**
```bash
pip install requests beautifulsoup4 pandas numpy scipy scikit-learn mlxtend prophet statsmodels matplotlib seaborn notebook
```

### 3. Set API Key

**Windows (PowerShell):**
```powershell
$env:GMAPS_KEY = "your_google_maps_api_key_here"
$env:BPS_KEY   = "your_bps_api_key_here"
```

**Linux / Mac:**
```bash
export GMAPS_KEY="your_google_maps_api_key_here"
export BPS_KEY="your_bps_api_key_here"
```

### 4. Jalankan Notebook

```bash
jupyter notebook
```

Buka browser, navigasi ke folder `notebooks/`, lalu jalankan **secara berurutan**:

```
01 → 02 → 03 → 04 → 05 → 06
```

> ⚠️ Urutan penting karena setiap notebook menggunakan output dari notebook sebelumnya.
> Notebook 03–06 punya **fallback simulasi** otomatis — bisa dijalankan langsung untuk testing meskipun data riil belum tersedia.

---

## 📋 Requirements

```
requests
beautifulsoup4
pandas
numpy
scipy
scikit-learn
mlxtend
prophet
statsmodels
matplotlib
seaborn
notebook
```

---

## 📊 Contoh Output

### Association Rules (Apriori)
```
Antecedent      →  Consequent       Support  Confidence  Lift
Minuman         →  Makanan Ringan   0.412    0.847       1.85
Ayam Geprek     →  Minuman          0.381    0.791       1.72
Kopi            →  Dessert          0.334    0.712       1.63
```

### Segmen K-Means
```
Segmen    Jumlah Toko  Avg Recency  Avg Frequency  Avg Monetary
VIP            18          5.0           4.8            4.9
Loyal          34          4.2           3.7            4.1
Casual         48          2.1           2.3            3.4
At-Risk        20          1.0           1.2            2.1
```

### Metrik Evaluasi Model
```
Prophet  → MAE: 8.24  | RMSE: 11.37 | MAPE: 6.2%
ARIMA    → MAE: 12.51 | RMSE: 16.84 | MAPE: 9.8%

SVD Cross Validation (5-fold)
→ RMSE: 0.3821 ± 0.0124
→ MAE : 0.2947 ± 0.0098
```

---

## ⚖️ Etika Pengambilan Data

Proyek ini mengikuti prinsip ethical data collection:

- **Scraping GoFood/GrabFood** hanya untuk data publik (nama toko, kategori, rating) — bukan data pribadi pengguna
- **`time.sleep(2)`** diterapkan di antara setiap HTTP request untuk tidak membebani server
- **User ID reviewer** Google Maps dianonimkan dengan hash MD5 sebelum digunakan
- **Tidak menyimpan** data yang mengandung informasi identitas pribadi ke dalam repository
- Data digunakan semata-mata untuk keperluan riset dan pengembangan insight bisnis non-komersial

---

## 🤝 Kontribusi

Pull request dan issue sangat welcome. Untuk perubahan besar, buka issue terlebih dahulu untuk mendiskusikan apa yang ingin diubah.

1. Fork repo ini
2. Buat branch baru (`git checkout -b feature/nama-fitur`)
3. Commit perubahan (`git commit -m 'feat: tambah fitur X'`)
4. Push ke branch (`git push origin feature/nama-fitur`)
5. Buka Pull Request

---

## 📄 Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).

---

<div align="center">
  <sub>Dibuat untuk keperluan riset dan analisis UMKM kawasan Blok M, Jakarta Selatan.</sub>
</div>
