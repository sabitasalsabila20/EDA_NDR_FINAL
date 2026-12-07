
# EDA NDR Racing Premium Indonesia

**Exploratory Data Analysis untuk Prediksi Volume Penjualan Bersih Harian**

Analisis eksploratif data penjualan NDR Racing Premium Indonesia melalui Shopee, TikTok, dan WhatsApp sebagai dasar pengembangan model prediksi penjualan.

**Periode:** Juli hingga Oktober 2026  
**Tools:** Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

[Notebook](EDA_NDR_SALES_FINAL.ipynb) · [Dataset](data/) · [Visualisasi](images/) · [Hasil Analisis](results/) · [Laporan](reports/)

---

## 📄 Laporan UTS

Laporan lengkap hasil Exploratory Data Analysis (EDA) tersedia dalam folder `reports/`.

**Judul Laporan:**  
Analisis Eksploratif Data Penjualan NDR Racing Premium Indonesia Exhaust untuk Prediksi Volume Penjualan Harian.

**Nama File:**  
26MA41D023 - LAPORAN EDA.pdf

**[Buka Laporan PDF](reports/26MA41D023%20-%20LAPORAN%20EDA.pdf)** | [Lihat Folder Reports](reports/)

---

## Latar Belakang

NDR Racing Premium Indonesia merupakan produsen knalpot sepeda motor matik yang berlokasi di Kecamatan Mrebet, Kabupaten Purbalingga.

Pada awalnya, NDR berfokus pada produksi untuk memenuhi kebutuhan reseller dan pasar ekspor. Sejak awal 2026, NDR mulai mengembangkan penjualan online menggunakan merek sendiri melalui Shopee, TikTok, dan WhatsApp.

Analisis ini bertujuan memahami kualitas data, pola penjualan, karakteristik produk, dan performa setiap kanal sebagai dasar pengembangan model prediksi serta perencanaan persediaan.

## Hasil Utama

| Indikator | Hasil |
| :--- | ---: |
| Data mentah | 2.324 baris |
| Kandidat data bersih | 2.250 baris |
| Jumlah kolom awal | 9 kolom |
| Jumlah kolom hasil pengolahan | 58 kolom |
| Total pembelian | 2.463 unit |
| Total retur | 151 unit |
| Rasio retur periode | 6,13% |
| **Penjualan bersih** | **2.312 unit** |
| **Pertumbuhan penjualan** | **62,3%** |

![Dashboard Hasil EDA NDR Racing](images/25%20Dashboard%20Ringkasan%20Hasil%20EDA%20NDR%20Racing.webp)

## Temuan Bisnis

| Aspek | Temuan |
| :--- | :--- |
| Pertumbuhan penjualan | Meningkat dari 461 unit pada Juli menjadi 748 unit pada Oktober |
| Shopee | Kontribusi penjualan bersih terbesar, yaitu 50,26% |
| WhatsApp | Kontribusi 26,99% dengan rata-rata 2,40 unit bersih per baris |
| TikTok | Kontribusi 22,75% dengan rasio retur tertinggi sebesar 12,77% |
| Penjualan harian | Rata-rata 21,81 unit per hari tercatat |
| Penjualan tertinggi | 101 unit per hari |
| Karakteristik produk | Knalpot mendominasi 96,4% penjualan bersih |

## Metodologi

1. Identifikasi permasalahan dan kebutuhan bisnis.
2. Ekstraksi laporan PDF dan pemahaman data.
3. Inspeksi struktur dan kualitas data.
4. Penanganan missing value, cleaning, dan standardisasi.
5. Eksplorasi statistik deskriptif dan distribusi data.
6. Transformasi signed log1p, scaling, dan encoding.
7. Analisis visualisasi dan korelasi antarvariabel.
8. Deteksi pencilan menggunakan IQR dan Z-score.
9. Evaluasi baseline dan penyusunan rekomendasi.

**Target Prediksi:**

`Total_Qty_Aktual = Total_Qty - Total_Return`

Penelitian menggunakan pendekatan regresi berbasis waktu untuk memprediksi volume penjualan bersih harian.

## Visualisasi Data

### 1. Pola Missing Value

![Heatmap Missing Value](images/03%20Heatmap%20Pola%20Missing%20Value.webp)

Kolom platform memiliki tingkat kekosongan tertinggi sebesar 29,35%. Pemulihan informasi menggunakan sumber PDF, pola nomor resi, dan aturan bisnis.

### 2. Korelasi Pearson dan Spearman

![Heatmap Korelasi](images/22%20Heatmap%20Korelasi%20Pearson%20dan%20Spearman.webp)

Korelasi Pearson antara pembelian dan penjualan bersih mencapai 0,994. Hubungan aritmetika tersebut menjadi dasar pengecualian pembelian aktual hari target dari fitur prediksi untuk mencegah data leakage.

### 3. Deteksi Outlier

![Deteksi Outlier](images/23%20Boxplot%20dan%20Scatter%20Plot%20Deteksi%20Outlier%20IQR.webp)

Metode IQR mendeteksi 10 hari pencilan, sedangkan Z-score mendeteksi 3 hari. Analisis mempertahankan nilai ekstrem berdasarkan karakteristik transaksi bisnis dan kebutuhan verifikasi.

### 4. Tren Penjualan dan Baseline

![Tren Penjualan dan Baseline](images/24%20Line%20Chart%20Tren%20Penjualan%20Harian%20dan%20Baseline%20Oktober.webp)

Penjualan harian menunjukkan fluktuasi yang cukup tinggi. Kondisi tersebut menjadi dasar pengembangan model prediksi yang mampu menangkap perubahan pola penjualan.

**[Lihat Seluruh Visualisasi EDA](images/)**

Folder images memuat 25 file gambar dengan 15 visualisasi unik yang mencakup histogram, boxplot, scatter plot, bar chart, heatmap, line chart, dan dashboard.

## Evaluasi Baseline

Pembagian data menggunakan urutan waktu untuk mencegah kebocoran informasi.

| Komponen | Hasil |
| :--- | ---: |
| Data latih (Juli–September) | 79 hari |
| Data uji (Oktober) | 27 hari |
| Baseline rata-rata | 19,80 unit |
| **MAE** | **13,95 unit** |
| **RMSE** | **20,16 unit** |

Hasil MAE menunjukkan bahwa prediksi baseline memiliki rata-rata kesalahan absolut sekitar 14 unit per hari tercatat.

Evaluasi ini menjadi tolok ukur pengembangan model prediksi berikutnya, bukan hasil model machine learning final.

## Struktur Repository

| Folder / File | Keterangan | Akses |
| :--- | :--- | :--- |
| `data/` | Dataset penelitian | [Buka](data/) |
| `images/` | Visualisasi hasil EDA | [Buka](images/) |
| `notebooks/` | Notebook pendukung | [Buka](notebooks/) |
| `results/` | Hasil pengolahan dan evaluasi data | [Buka](results/) |
| `reports/` | Laporan lengkap UTS dalam format PDF | [Buka](reports/) |
| `EDA_NDR_SALES_FINAL.ipynb` | Notebook utama penelitian | [Buka](EDA_NDR_SALES_FINAL.ipynb) |
| `README.md` | Dokumentasi proyek | Halaman ini |

## Kesimpulan

Hasil EDA menunjukkan pertumbuhan penjualan, perbedaan karakteristik antarkanal, dominasi produk knalpot, serta fluktuasi volume penjualan harian.

Analisis ini menghasilkan dasar pengembangan model prediksi yang mempertimbangkan kualitas data, karakteristik bisnis, dan urutan waktu. Dataset masih berstatus kandidat hasil cleaning dan memerlukan rekonsiliasi sebelum pemodelan final.

---

## Identitas Penulis

**Sabita Salsabila**  
**NIM:** 26MA41D023  
**Program Studi:** Magister Ilmu Komputer  
**Universitas:** Universitas Amikom Purwokerto  
**Mata Kuliah:** Sains Data  
**Dosen Pengampu:** Giat Karyono, M.Kom., Ph.D.  
**Tahun:** 2026

---

Dokumentasi Pemenuhan Tugas Ujian Tengah Semester (UTS) Sains Data.
