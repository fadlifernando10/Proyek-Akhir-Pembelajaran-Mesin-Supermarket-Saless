# Proyek Akhir Pembelajaran Mesin: Prediksi Rating Pelanggan Supermarket Sales Menggunakan Regresi Linear

Repositori ini berisi rangkaian eksperimen pemodelan, perbandingan varian pra-pemrosesan data, serta aplikasi web prediksi berbasis **Streamlit** untuk memperkirakan tingkat kepuasan pelanggan (`Rating`) berdasarkan data transaksi penjualan supermarket.

---

## Anggota Kelompok & Pembagian Eksperimen

| Varian | Nama Varian | Anggota Kelompok | NIM | Fokus Eksperimen |
| :--- | :--- | :--- | :--- | :--- |
| **Varian 1** | Dasar (*Baseline*) | Fadli Fernando | `2488010043` | Seluruh fitur numerik apa adanya, imputasi median, tanpa penskalaan dan tanpa fitur kategorik. |
| **Varian 2** | Perlakuan Data | Ali Ma'sum Ajjawiyi | `2488010010` | Pembuangan pencilan (*outlier*) menggunakan metode IQR pada data latih, dilanjutkan penskalaan fitur numerik. |
| **Varian 3** | Pemilihan Fitur | Wahyu Ramdhani | `2488010037` | Penyaringan fitur numerik pada ambang korelasi `0.04` dan penambahan fitur kategorik melalui *One-Hot Encoding*. |

---

## Deskripsi Dataset

* **Sumber Dataset:** [Supermarket Sales — Kaggle](https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales)
* **Variabel Target:** `Rating` (Skor penilaian pelanggan terhadap pengalaman berbelanja, skala 4.0 – 10.0)
* **Pembagian Data:** 800 baris data latih (*training set*) dan data uji (*test set*) terkunci dengan sidik jari uji (`7c988e2e78ff351b`) untuk menjamin keadilan perbandingan antar-varian.
* **Fitur Numerik Utama (7 Fitur):**
  * `Unit price` — Harga satuan barang
  * `Quantity` — Jumlah barang yang dibeli
  * `Tax 5%` — Pajak 5% dari total pembelian
  * `Sales` — Total harga penjualan termasuk pajak
  * `cogs` — *Cost of Goods Sold* (harga pokok penjualan)
  * `gross margin percentage` — Persentase margin kotor
  * `gross income` — Pendapatan kotor

---

## 🧪 Perbandingan Hasil Eksperimen & Pemilihan Model

Seluruh varian diuji menggunakan himpunan data uji yang sama dan dibandingkan terhadap **Garis Dasar (*Baseline* Rata-rata)** sebelum memilih satu model terbaik untuk tahap produksi/aplikasi web.

| Model / Varian | Baris Latih | MAE (Data Uji) | RMSE (Data Uji) | $R^2$ (Data Uji) | $R^2$ (Data Latih) | CV Rata-rata |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| *Garis Dasar (Rata-rata)* | 800 | `1.5168` | `1.7546` | `-0.0035` | — | — |
| **Varian 1: Dasar** | 800 | **`1.5148`** | `1.7535` | `-0.0023` | `0.0043` | `-0.0038` |
| **Varian 2: Perlakuan Data (Terpilih)** | **791** | `1.5148` | **`1.7533`** | **`-0.0020`** | `0.0028` | `-0.0052` |
| **Varian 3: Pemilihan Fitur** | 800 | `1.7685` | `2.0966` | `-0.4328` | `1.0000` | `-0.2273` |

### Analisis & Alasan Pemilihan Model (Varian 2)
1. **Performa Uji Terbaik:** **Varian 2 (Perlakuan Data)** mencatat nilai **RMSE terendah (`1.7533`)** dan nilai **$R^2$ tertinggi (`-0.0020`)** dibandingkan seluruh varian maupun garis dasar rata-rata (`-0.0035`), dengan tingkat kesalahan rata-rata absolut (**MAE**) sebesar **`1.5148`**.
2. **Pembersihan Pencilan yang Efektif:** Pembuangan pencilan menggunakan metode *Interquartile Range* (IQR) hanya memangkas **9 baris (`1.12%`)** dari 800 data latih menjadi 791 baris, sehingga menjaga kelestarian informasi sekaligus menstabilkan parameter regresi.
3. **Menghindari *Overfitting*:** Pada **Varian 3 (Pemilihan Fitur)**, penambahan seluruh kolom kategorik—termasuk kolom ber-kardinalitas tinggi seperti `Invoice ID`, `Date`, dan `Time`—lewat *One-Hot Encoding* memicu *overfitting* ekstrem ($R^2$ latih mencapai `1.0000`, tetapi $R^2$ uji anjlok menjadi `-0.4328`).
4. **Karakteristik Data:** Nilai $R^2$ yang mendekati nol pada seluruh model linear menunjukkan bahwa variabel transaksi finansial (`Sales`, `Quantity`, `Unit price`, dll.) memiliki hubungan linear yang sangat lemah terhadap skor kepuasan pelanggan (`Rating`), sehingga model menghasilkan prediksi yang stabil di sekitar nilai rata-rata tanpa *overfitting*.

---

## 📁 Struktur Berkas Repositori

```text
├── Pertemuan_12_Penyiapan_dan_Data_Bersama/
│   ├── P12_Data_Bersama (2).ipynb
│   ├── data_mentah.csv
│   └── p12_data (1).joblib
│
├── Pertemuan_13_Varian_dan_Pemilihan_Model/
│   ├── P12A_Varian1_Dasar (1).ipynb
│   ├── P12B_Varian2_Perlakuan_Data (1).ipynb
│   ├── P12C_Varian3_Pemilihan_Fitur (1).ipynb
│   ├── P13_Perbandingan_dan_Pemilihan_Model.ipynb
│   ├── model_terpilih.joblib
│   ├── p13_metrik.json
│   ├── varian1.joblib
│   ├── varian1_hasil.json
│   ├── varian2.joblib
│   ├── varian2_hasil.json
│   ├── varian3.joblib
│   └── varian3_hasil.json
│
├── Pertemuan_14_Ekspor_Model_dan_Aplikasi_Web/
│   └── P14_Ekspor_Model_dan_Aplikasi_Web.ipynb
│
├── Proyek_regresi/
│   ├── P14_Ekspor_Model_dan_Aplikasi_Web.ipynb
│   ├── app.py                   # Kode sumber aplikasi web prediksi (Streamlit)
│   ├── metadata.json            # Konfigurasi fitur, rentang nilai, dan metrik evaluasi
│   ├── model_regresi.joblib     # Model Regresi Linear terpilih (Varian 2)
│   └── requirements.txt         # Daftar pustaka Python beserta versi yang dibutuhkan
│
├── Kelompok2_Supermarket_Sales_...   # Dokumen laporan / presentasi Kelompok 2
├── P12_Data_Bersama.ipynb
└── README.md                          # Dokumentasi proyek
```

---
