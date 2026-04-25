# 🚗 Praktikum 5 — Big Data Analytics & Use Case
## Decision-Oriented System | Smart Transportation Pipeline

> **Nama:** Achmad Fauzil 'Adhim
> **NIM:** 230104040222
> **Mata Kuliah:** Big Data Technology  
> **Program Studi:** Teknologi Informasi — UIN Antasari  
> **Dosen:** Muhayat, M.IT  

---

## 📋 Deskripsi

Praktikum ini membangun **Real-Time Smart Transportation Analytics Platform** berbasis Big Data. Sistem tidak hanya menampilkan data, tetapi menghasilkan **insight**, **alert otomatis**, dan mendukung **pengambilan keputusan** secara real-time.

---

## 🎯 Tujuan Praktikum

1. Mengembangkan sistem Big Data Analytics berbasis **streaming**
2. Membangun **Decision-Oriented System** (Insight + Alert)
3. Mengelola **multi-domain data pipeline** (Transportation)
4. Mengintegrasikan data ingestion, streaming processing, analytics layer, dan dashboard
5. Menghasilkan **insight berbasis data real-time**

---

## 🏗️ Arsitektur Pipeline

```
Data Generator (JSON)
        ↓
Streaming Layer (Spark Structured Streaming)
        ↓
Data Lake (Parquet)
        ↓
Analytics Engine (Python)
        ↓
Alert System
        ↓
Dashboard (Streamlit)
```

---

## 📁 Struktur Project

```
bigdata-project/
│
├── scripts/
│   └── transportation/
│       ├── trip_generator.py           # Generate data trip (JSON)
│       └── streaming_trip_layer.py     # Spark Structured Streaming
│
├── analytics/
│   ├── __init__.py                     ✅ WAJIB ADA
│   └── transportation_analytics.py    # Analytics engine
│
├── alerts/
│   ├── __init__.py                     ✅ WAJIB ADA
│   └── transportation_alert.py        # Alert system
│
├── dashboard/
│   └── dashboard_transportation.py    # Streamlit dashboard
│
├── data/
│   ├── serving/
│   │   └── transportation/            # Output Parquet dari Spark
│   └── checkpoints/                   # Terbentuk otomatis saat pipeline berjalan
│
└── stream_data/
    └── transportation/                # Input JSON dari generator
```

> ⚠️ File `__init__.py` **WAJIB** ada di folder `analytics/` dan `alerts/` agar Python mengenali module.

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|---|---|
| Programming Language | Python |
| Development Environment | Linux Server (WSL) |
| Code Editor | VS Code (Remote WSL) |
| Streaming Engine | Apache Spark (PySpark) |
| Data Storage | Parquet (Data Lake) |
| Analytics | Pandas |
| Dashboard | Streamlit |
| CLI | Bash |

---

## 📦 Instalasi Dependencies

```bash
pip install pyspark pandas streamlit
```

---

## 🚀 Cara Menjalankan Pipeline

> ⚠️ **WAJIB dijalankan dari ROOT PROJECT:**
> ```bash
> cd bigdata-project
> ```

### TERMINAL 1 — Spark Streaming
```bash
spark-submit scripts/transportation/streaming_trip_layer.py
```
Fungsi: membaca JSON dari `stream_data/transportation` → menulis Parquet ke `data/serving/transportation`

### TERMINAL 2 — Trip Generator
```bash
python scripts/transportation/trip_generator.py
```
Fungsi: generate data trip setiap 3 detik → masuk ke folder `stream_data/transportation`

### TERMINAL 3 — Dashboard
```bash
streamlit run dashboard/dashboard_transportation.py
```
Akses di browser: **http://localhost:8501**

### ✅ Urutan yang BENAR
```
1️⃣  Spark Streaming  →  2️⃣  Generator  →  3️⃣  Dashboard
```

---

## 📊 Fitur Dashboard

| Fitur | Deskripsi |
|---|---|
| **Total Trips** | Jumlah perjalanan real-time |
| **Total Fare** | Total pendapatan |
| **Top Location** | Lokasi dengan aktivitas tertinggi |
| **Peak Hour** | Jam dengan volume perjalanan tertinggi |
| **Traffic Alerts** | Alert otomatis (high volume, high fare) |
| **Fare per Location** | Bar chart tarif per kota |
| **Vehicle Distribution** | Distribusi jenis kendaraan |
| **Mobility Trend** | Time series tren perjalanan |
| **Abnormal Trips** | Deteksi anomali tarif tinggi |
| **Live Trip Data** | Tabel data real-time |

---

## 🧠 Decision-Oriented System

Dashboard ini mengandung **3 layer Decision System**:

### 1. 🔴 Real-Time Decision (Streaming)
- Traffic Alerts, Live Trip Data
- Keputusan: routing, ETA, dispatch

### 2. 🟠 Tactical Decision (Near Real-Time)
- Vehicle Distribution, Fare per Location
- Keputusan: redistribusi armada, pricing

### 3. 🟢 Strategic Decision (Historical + Predictive)
- Mobility Trend, Abnormal Trips, Overview Metrics
- Keputusan: forecasting, fraud detection, ekspansi bisnis

---

## 💡 Contoh Insight

| Tipe | Insight |
|---|---|
| **Peak Hour** | Lonjakan perjalanan jam 17:00 → indikasi jam pulang kerja |
| **Spatial** | Jakarta memiliki aktivitas tertinggi → pusat mobilitas |
| **Behavioral** | Motor mendominasi → preferensi transportasi cepat |

## 🚨 Contoh Alert

- `🚨 High traffic volume` — jika total trip > 100
- `💰 High fare detected` — jika fare maksimum > 90.000

---

## 🐛 Debugging

Jika terjadi error, pastikan:

```bash
# 1. Cek __init__.py sudah ada
ls analytics/__init__.py
ls alerts/__init__.py

# 2. Buat jika belum ada
touch analytics/__init__.py
touch alerts/__init__.py

# 3. Pastikan menjalankan dari root project
pwd  # harus menampilkan path ke bigdata-project

# 4. Pastikan folder data tersedia
mkdir -p data/serving/transportation
mkdir -p stream_data/transportation
```

### Error Umum

| Error | Penyebab | Solusi |
|---|---|---|
| `ImportError: cannot import name 'transportation_alert'` | `__init__.py` tidak ada | `touch alerts/__init__.py` |
| `No such file or directory: data/serving/...` | Folder belum dibuat | `mkdir -p data/serving/transportation` |
| `Dashboard kosong / waiting...` | Spark belum jalan | Jalankan Terminal 1 & 2 terlebih dahulu |

---

## ✅ Checklist Validasi

- [ ] Generator menghasilkan data JSON
- [ ] Spark Streaming berjalan
- [ ] File Parquet terbentuk di `data/serving/transportation/`
- [ ] Analytics engine berjalan tanpa error
- [ ] Dashboard tampil di browser
- [ ] Insight (metrics, grafik) muncul
- [ ] Alert muncul saat kondisi terpenuhi

---

## 📚 Konsep yang Dipelajari

- **Streaming Processing** — Data real-time dengan Spark Structured Streaming
- **Data Lake (Parquet)** — Format kolumnar untuk analitik cepat
- **Analytics Layer** — KPI, agregasi, dan pola dari data
- **Decision-Oriented System** — Insight, alert, dan rekomendasi otomatis
- **Modular Architecture** — Pipeline terpisah per domain

> Praktikum ini merupakan fondasi menuju: **Machine Learning · Real-Time AI · Smart City Platform**