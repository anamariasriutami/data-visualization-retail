# Data Visualization – Retail Sales Analysis  
Project ini merupakan hasil praktek mata kuliah **Data Mining** (Semester 5, ITN Malang) berdasarkan **modul “Data Visualization”** yang diberikan oleh **Bu Karina Cahaya**.  

Tujuan dari project ini adalah untuk **menerapkan dasar-dasar visualisasi data** menggunakan Python di Google Colab, dengan dataset transaksi retail yang telah disediakan dalam format CSV.

---

## Deskripsi Dataset  
Dataset yang digunakan bernama **`retail_raw_reduced.csv`**, berisi 5.000 data transaksi dari berbagai kota di Indonesia.  
Setiap baris merepresentasikan satu transaksi dengan beberapa atribut utama:

| Kolom | Keterangan |
|-------|-------------|
| `order_id` | ID pesanan |
| `order_date` | Tanggal transaksi |
| `customer_id` | ID pelanggan |
| `city` | Kota pelanggan |
| `province` | Provinsi pelanggan |
| `product_id` | ID produk |
| `brand` | Merek produk |
| `quantity` | Jumlah produk terjual |
| `item_price` | Harga per produk |

Dataset diambil dari:  
📎 [Google Drive Dataset – retail_raw_reduced.csv](https://drive.google.com/file/d/1Mf6FpDxoW_RSCV2vHki68cKyfBo1F1yB/view?usp=sharing)

---

## Langkah Pengerjaan  

1. **Import Library**
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   from google.colab import drive
2. **Mount Google Drive**
   ```python
   drive.mount('/content/drive')
3. **Load Dataset**
   ```python
   path = '/content/drive/MyDrive/DataMining2025/Visualisasi_Data_2318006/retail_raw_reduced.csv'
   retail = pd.read_csv(path)

4. **Menambah Kolom order_month**
   ```python
   retail['order_month'] = pd.to_datetime(retail['order_date']).dt.to_period('M').astype(str)

8. **Menambah Kolom GMV**
   ```python
   retail['GMV'] = retail['quantity'] * retail['item_price']

10. **Mengelompokkan GMV per Bulan**
    ```python
    monthly_gmv = retail.groupby('order_month')['GMV'].sum().reset_index()

12. **Membuat Line Chart Dasar**
    ```python
    plt.figure(figsize=(12,6))
    plt.plot(monthly_gmv['order_month'], monthly_gmv['GMV'])
    plt.show()

14. **Membuat Line Chart dengan Kustomisasi**
    ```python
    plt.figure(figsize=(12,6))
    plt.plot(monthly_gmv['order_month'], monthly_gmv['GMV'], color='blue', marker='o', linewidth=2, linestyle='-')
    plt.title('Total Gross Merchandise Value (GMV) per Bulan', fontsize=16)
    plt.xlabel('Bulan', fontsize=12)
    plt.ylabel('Total GMV (dalam miliar rupiah)', fontsize=12)
    plt.grid(color='gray', linestyle='--', linewidth=0.5)
    plt.legend(['Total GMV per Bulan'], loc='upper left')
    plt.text(8, monthly_gmv['GMV'].max()*0.8, 'Terjadi peningkatan signifikan di akhir tahun 2019', fontsize=11, color='red')
    plt.show()


