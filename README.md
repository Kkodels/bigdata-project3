# 📊 Praktikum 3 — Batch Data Analytics + Visualization Layer

## Big Data Dashboard (E-Commerce Sales)

Proyek ini merupakan implementasi **Modul Praktikum 3 Big Data Technology** yang mencakup pipeline end-to-end dari data mentah hingga dashboard visualisasi.

---

## 🏗️ Arsitektur Pipeline

```
Raw Dataset (CSV)
        ↓
Spark Processing (Batch Processing Layer)
        ↓
Clean Data (Parquet)
        ↓
Analytics Layer (KPI Aggregation)
        ↓
Serving Layer (CSV)
        ↓
Visualization / Power BI Dashboard
```

---

## 📁 Struktur Proyek

```
bigdata-project3/
├── ecommerce_raw.csv                  # Dataset mentah (122.400 transaksi)
├── README.md
│
├── scripts/
│   ├── batch_processing.py            # Layer 1: CSV → Clean Parquet
│   ├── analytics_layer.py             # Layer 2: Parquet → KPI (Serving CSV)
│   └── visualization_layer.py         # Layer 3: Visualisasi Matplotlib
│
├── data/
│   ├── clean/
│   │   └── parquet/                   # Data bersih (format Parquet)
│   └── serving/
│       ├── total_revenue/             # KPI 1: Total Revenue
│       ├── top_products/              # KPI 2: Top 10 Products
│       ├── category_revenue/          # KPI 3: Revenue per Category
│       └── avg_transaction/           # KPI 4: Avg Transaction Value
│
├── reports/
│   └── category_revenue.png           # Grafik Revenue per Category
│
└── hadoop/
    └── bin/                           # winutils.exe (Windows support)
```

---

## 🔧 Teknologi yang Digunakan

| Komponen | Teknologi |
|----------|-----------|
| Bahasa Pemrograman | Python |
| Distributed Processing | PySpark 4.1.1 |
| Data Format | CSV, Parquet |
| Visualisasi | Matplotlib, Pandas |
| BI Platform | Power BI Desktop |
| Java Runtime | JDK 17 |

---

## ⚙️ Cara Menjalankan

### Prasyarat

- Python 3.10+
- Java JDK 17 (`C:\Program Files\Java\jdk-17`)
- PySpark: `pip install pyspark`
- Pandas & Matplotlib: `pip install pandas matplotlib`

### Langkah-Langkah

```powershell
# 1. Set JAVA_HOME ke JDK 17
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"

# 2. Jalankan Batch Processing (CSV → Clean Parquet)
python scripts/batch_processing.py

# 3. Jalankan Analytics Layer (Parquet → KPI CSV)
python scripts/analytics_layer.py

# 4. Jalankan Visualization Layer (Parquet → Chart PNG)
python scripts/visualization_layer.py
```

---

## 📋 Penjelasan Setiap Script

### 1. `batch_processing.py` — Batch Processing Layer

Memproses data mentah CSV menjadi data bersih format Parquet.

**Proses:**
- Membaca `ecommerce_raw.csv` (122.400 records)
- Casting tipe data (price → Double, quantity → Integer, date → Date)
- Menangani format tanggal campuran (`yyyy-MM-dd` dan `dd-MM-yyyy`)
- Menghapus baris null dan duplikat
- Menghitung `total_amount = price × quantity`
- Menyimpan sebagai Parquet ke `data/clean/parquet/`

**Output:** 116.807 clean records

---

### 2. `analytics_layer.py` — Analytics + Serving Layer

Menghitung 4 KPI bisnis dari data bersih dan menyimpannya sebagai CSV.

| KPI | Deskripsi | Hasil |
|-----|-----------|-------|
| **Total Revenue** | Total pendapatan seluruh transaksi | Rp 284.038.013,32 |
| **Top Products** | 10 produk terlaris berdasarkan quantity | Tablet (41.745), Laptop (41.579), Monitor (41.528) |
| **Revenue per Category** | Pendapatan per kategori | Electronics (Rp94,9M), Computing (Rp94,6M), Accessories (Rp94,4M) |
| **Avg Transaction** | Rata-rata nilai transaksi per customer | ~Rp 2.200 per customer |

---

### 3. `visualization_layer.py` — Visualization Layer

Membuat grafik bar chart **Revenue per Category** menggunakan Pandas + Matplotlib.

**Output:** `reports/category_revenue.png`

![Revenue per Category](reports/category_revenue.png)

---

## ✅ Checklist Validasi

| No | Validasi | Status |
|----|----------|--------|
| 1 | Analytics layer berhasil dijalankan | ✔ |
| 2 | Folder `data/serving` terbentuk | ✔ |
| 3 | KPI Total Revenue tampil | ✔ |
| 4 | Top Product chart muncul | ✔ |
| 5 | Revenue per Category chart muncul | ✔ |
| 6 | Visualisasi tersimpan di `reports/` | ✔ |

---

## 📊 Hasil KPI Detail

### Total Revenue
```
284038013.32
```

### Top Products (by Quantity)
| Product | Total Quantity |
|---------|---------------|
| Tablet | 41.745 |
| Laptop | 41.579 |
| Monitor | 41.528 |
| Headphones | 41.262 |
| Phone | 41.077 |
| Keyboard | 40.946 |
| Mouse | 40.944 |

### Revenue per Category
| Category | Revenue |
|----------|---------|
| Electronics | 94.982.343,29 |
| Computing | 94.653.981,59 |
| Accessories | 94.401.688,44 |

---

## 💡 Insight

- **Power BI tidak memproses Big Data** — Power BI hanya menampilkan hasil analisis
- **Proses utama** terjadi pada **Spark Processing Layer**
- **Visualization Layer** hanya menyajikan KPI, Ranking, dan Revenue per Kategori untuk membantu pengambilan keputusan bisnis
- Ketiga kategori (Electronics, Computing, Accessories) memiliki revenue yang **relatif merata**, menunjukkan diversifikasi penjualan yang baik
- **Tablet** menjadi produk terlaris berdasarkan jumlah unit terjual

---

## 📦 Output yang Dikumpulkan

1. ✅ Screenshot terminal saat menjalankan `analytics_layer.py`
2. ✅ Screenshot folder `data/serving`
3. ✅ Grafik visualisasi (`reports/category_revenue.png`)
4. ✅ File Power BI `bigdata_dashboard.pbix` (jika menggunakan Opsi 2)
