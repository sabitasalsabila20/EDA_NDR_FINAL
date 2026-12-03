# EDA NDR Racing Premium Indonesia

Analisis eksploratif data penjualan untuk prediksi volume penjualan bersih harian melalui Shopee, TikTok, dan WhatsApp.

**Periode:** Juli hingga Oktober 2026  
**Tools:** Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

[Notebook](EDA_NDR_SALES_FINAL.ipynb) · [Dataset](data/) · [Visualisasi](images/) · [Hasil analisis](results/) · [Laporan PDF](reports/)

## Hasil Utama

| Indikator | Hasil |
| :--- | ---: |
| Data mentah | 2.324 baris |
| Kandidat data bersih | 2.250 baris |
| Total pembelian | 2.463 unit |
| Total retur | 151 unit |
| **Penjualan bersih** | **2.312 unit** |
| Pertumbuhan Juli hingga Oktober | 62,3% |

Shopee menyumbang 50,26% penjualan bersih, diikuti WhatsApp (26,99%) dan TikTok (22,75%). Penjualan bersih meningkat dari 461 unit pada Juli menjadi 748 unit pada Oktober.

![Dashboard hasil EDA NDR Racing](images/15_dashboard_ringkasan_hasil_eda_ndr.png)

## Metodologi

1. Ekstraksi laporan PDF dan pemeriksaan kualitas data.
2. Pembersihan data, standardisasi kanal dan atribut produk.
3. Analisis distribusi, tren penjualan, korelasi, dan pencilan.
4. Transformasi signed log1p serta pembentukan fitur kalender dan lag.
5. Evaluasi baseline regresi dengan pembagian data kronologis.

Target prediksi: `Total_Qty_Aktual = Total_Qty - Total_Return`.

## Evaluasi Baseline

Baseline rata-rata menggunakan 79 hari latih (Juli hingga September) dan 27 hari uji (Oktober).

| MAE | RMSE |
| ---: | ---: |
| 13,95 unit | 20,16 unit |

Hasil ini menjadi pembanding untuk pengembangan model prediksi berikutnya, bukan hasil model machine learning final.

## Struktur Repository

| Folder / File | Isi |
| :--- | :--- |
| `data/` | Dataset |
| `images/` | Grafik EDA |
| `notebooks/` | Notebook pendukung |
| `results/` | Hasil pengolahan data |
| `reports/` | Laporan PDF |
| `EDA_NDR_SALES_FINAL.ipynb` | Notebook utama |


**Sabita Salsabila**  
Magister Ilmu Komputer · Universitas Amikom Purwokerto · 2026
