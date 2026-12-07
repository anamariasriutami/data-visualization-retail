# Data Visualization: Retail Sales Analysis

Project ini merupakan hasil praktik mata kuliah **Data Mining** (Semester 5, Teknik Informatika ITN Malang), berdasarkan **modul "Data Visualization"** dari **Bu Karina Cahaya**. Tugas individu.

Tujuannya adalah **menerapkan dasar-dasar visualisasi data** dengan Python: mengolah data transaksi retail menjadi metrik bulanan, lalu menampilkannya dalam grafik yang jelas dan mudah dibaca.

![GMV per bulan](gmv_per_bulan.png)

---

## Deskripsi Dataset

Dataset **`retail_raw_reduced.csv`** berisi **5.000 transaksi** dari berbagai kota di Indonesia, periode **Juli sampai Desember 2019**.

| Kolom | Keterangan |
|---|---|
| `order_id` | ID pesanan |
| `order_date` | Tanggal transaksi |
| `customer_id` | ID pelanggan |
| `city` | Kota pelanggan |
| `province` | Provinsi pelanggan |
| `product_id` | ID produk |
| `brand` | Merek produk |
| `quantity` | Jumlah produk terjual |
| `item_price` | Harga per produk (rupiah) |

Sumber dataset: [Google Drive, retail_raw_reduced.csv](https://drive.google.com/file/d/1Mf6FpDxoW_RSCV2vHki68cKyfBo1F1yB/view?usp=sharing)

---

## Langkah Pengerjaan

1. **Import library** (`pandas`, `matplotlib`)
2. **Tentukan lokasi dataset**, bisa dari Google Drive (Colab) atau folder lokal
3. **Load dataset** dan cek struktur kolomnya
4. **Buat kolom `order_month`** dari `order_date`
   ```python
   retail['order_month'] = pd.to_datetime(retail['order_date']).dt.to_period('M').astype(str)
   ```
5. **Buat kolom `GMV`** (Gross Merchandise Value = jumlah barang × harga)
   ```python
   retail['GMV'] = retail['quantity'] * retail['item_price']
   ```
6. **Kelompokkan GMV per bulan**, lalu ubah ke satuan miliar rupiah agar mudah dibaca
   ```python
   monthly_gmv = retail.groupby('order_month')['GMV'].sum().reset_index()
   monthly_gmv['GMV_miliar'] = monthly_gmv['GMV'] / 1e9
   ```
7. **Line chart sederhana**
8. **Line chart dengan kustomisasi** warna, marker, dan ketebalan garis
9. **Line chart lengkap** dengan judul, label sumbu, grid, legend, dan anotasi yang menunjuk ke GMV tertinggi
   ```python
   plt.annotate(f'GMV tertinggi: Rp{y_max:.2f} miliar',
                xy=(x_max, y_max), xytext=(idx_max - 1.9, y_max - 1.2),
                arrowprops=dict(arrowstyle='->', color='red'))
   ```
10. **Ringkasan insight**

---

## Hasil

| Bulan | GMV (miliar rupiah) |
|---|---|
| Juli 2019 | 3,52 |
| Agustus 2019 | 4,45 |
| September 2019 | 3,95 |
| Oktober 2019 | 6,72 |
| November 2019 | 6,18 |
| Desember 2019 | **8,15** |

**Insight:** GMV naik **2,31 kali lipat** dari Juli ke Desember 2019. Lonjakan terbesar terjadi di **Oktober** (naik sekitar 70% dari September), dan puncaknya di **Desember**, kemungkinan karena musim belanja akhir tahun.

---

## Cara Menjalankan

**Google Colab**
1. Upload `retail_raw_reduced.csv` ke Google Drive.
2. Buka notebook di Colab, lalu sesuaikan `BASE_DIR` di cell 2 dengan lokasi folder kamu.
3. Jalankan semua cell.

**Komputer lokal**
1. Letakkan `retail_raw_reduced.csv` di folder yang sama dengan notebook.
2. Jalankan notebook (`pip install pandas matplotlib` kalau belum terpasang).

---

## Author

Ana Maria Sri Utami
