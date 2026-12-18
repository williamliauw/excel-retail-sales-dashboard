# Retail Sales Performance Analysis & Interactive Dashboard (Excel 2021)
### Analisis Performa Penjualan Ritel & Dashboard Interaktif (Excel 2021)

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

![Retail Sales Dashboard](dashboard-preview.png)

---

## English

### Overview
End-to-end retail sales analysis and interactive dashboard built in **Microsoft Excel 2021** covering **5,000 transactions** from **September 2023 to September 2025**. The workbook consolidates multi-table retail data through a dedicated merge layer (`Merger` / `tblMerge`), quality logs, synchronized PivotTables, dynamic KPI cards, and interactive Slicers for executive reporting.

### Repository Contents
- `retail_sales_analysis.xlsx` — Relational workbook containing `tblTransactions`, `Merger` (`tblMerge` with enriched lookup and chronological fields: `Category`, `SubCategory`, `UnitPrice`, `CostPrice`, `Region`, `StoreName`, `Revenue`, `Profit`, `Year`, `MonthNumber`, `MonthName`, `DiscountTier`, `YearMonth`, `YearMonthSort`, and `ProductName`), `tblProducts`, `tblCustomers`, `tblStores`, `Cleaning Log`, `PivotTables`, and `Dashboard`.
- `dashboard_preview.png` — Full-screen capture of the completed `Dashboard` sheet.
- `README.md` — Bilingual project documentation.

### Workflow & Technical Implementation
1. **Data Cleaning & Audit (`Cleaning Log`):** Verified completeness, duplicates, margins, and date consistency across all tables prior to modeling.
2. **Data Integration & Merge Layer (`Merger` / `tblMerge`):** Enriched `tblTransactions` with lookup attributes (`Category`, `SubCategory`, `UnitPrice`, `CostPrice`, `Region`, `StoreName`, `ProductName`), financial metrics (`Revenue`, `Profit`), discount tiers (`DiscountTier`), and chronological helper columns (`Year`, `MonthNumber`, `MonthName`, `YearMonth`, `YearMonthSort`) using `INDEX-MATCH`.
3. **Pivot Analysis & Charts (`PivotTables`):** Built 4 analytical PivotTables and PivotCharts (*Monthly Revenue & Profit Trend*, *Revenue & Profit by Category*, *Revenue & Profit by Region*, and *Top 5 Products by Revenue* with Top-5 filtering) plus 1 KPI PivotTable (`Sum of Revenue`, `Sum of Profit`, `Count of TransactionID`, and `Average of Revenue`).
4. **Interactive Dashboard (`Dashboard`):** Configured a card-based layout with 4 dynamic KPI cards linked to the KPI PivotTable, 4 titled PivotCharts with hidden field buttons, and 4 Slicers (`Year`, `Category`, `PaymentMethod`, `Region`) connected via `Report Connections` across all PivotTables.

### Key Metrics & Findings
- **Total Revenue:** 14,301,903.15
- **Total Profit:** 3,826,314.67 (26.75% average profit margin)
- **Total Transactions:** 5,000
- **Average Order Value (AOV):** 2,860.38
- **Category Performance:** *Electronics* (6,316,917.32 revenue; 1,632,228.96 profit) and *Fashion* (6,232,279.75 revenue; 1,660,525.19 profit) account for 87.7% of total revenue, with *Fashion* leading net profit and *Groceries* (1,752,706.09 revenue; 533,560.53 profit) delivering the highest margin rate (30.44%).
- **Regional Performance:** *East* leads with 5,600,680.41 in revenue (1,498,458.92 profit), outperforming *West* (2,920,406.93), *North* (2,900,701.08), and *South* (2,880,114.73) by roughly 92%.
- **Top 5 Products:** *Book Television* (605,028.60), *And Footwear* (585,613.02), *Set Dairy* (573,777.08), *Traditional Laptop* (521,031.01), and *Beat Accessories* (498,224.74) contribute 2,783,674.45 (19.46% of total revenue).
- **Trend Note:** Monthly revenue stays mostly between ~516k and ~708k, peaking in April 2025 (708,233.48), while September 2025 (145,960.41) reflects partial-month records.

### Recommendations
- **Replicate East Region Playbook:** Benchmark store operations, stock availability, and local promotions from *East* to narrow the gap in *North*, *South*, and *West*.
- **Cross-Category Bundling:** Pair high-volume *Electronics* and *Fashion* SKUs with *Groceries* items to lift AOV above 3,000.00.
- **Margin-Focused Campaigns:** Prioritize *Fashion* and *Groceries* promotions during Q2 demand peaks while accounting for partial-month cutoffs in trend comparisons.

---

## Bahasa Indonesia

### Ringkasan Proyek
Proyek analisis penjualan ritel end-to-end dan dashboard interaktif di **Microsoft Excel 2021** atas **5.000 transaksi** periode **September 2023 – September 2025**. Workbook ini menyatukan data multi-tabel melalui lapisan penggabungan khusus (`Merger` / `tblMerge`), log kualitas data, PivotTable tersinkronisasi, kartu KPI dinamis, dan Slicer interaktif untuk kebutuhan pelaporan manajemen.

### Isi Repositori
- `retail_sales_analysis.xlsx` — File workbook berisi `tblTransactions`, `Merger` (`tblMerge` hasil pengayaan lookup dan kolom waktu: `Category`, `SubCategory`, `UnitPrice`, `CostPrice`, `Region`, `StoreName`, `Revenue`, `Profit`, `Year`, `MonthNumber`, `MonthName`, `DiscountTier`, `YearMonth`, `YearMonthSort`, dan `ProductName`), `tblProducts`, `tblCustomers`, `tblStores`, `Cleaning Log`, `PivotTables`, dan `Dashboard`.
- `dashboard_preview.png` — Tangkapan layar penuh sheet `Dashboard` yang sudah selesai.
- `README.md` — Dokumentasi proyek dwibahasa.

### Alur Kerja & Implementasi Teknis
1. **Pembersihan & Audit Data (`Cleaning Log`):** Memeriksa kelengkapan data, duplikasi, margin, dan konsistensi tanggal di seluruh tabel sebelum pemodelan.
2. **Integrasi & Lapisan Merge (`Merger` / `tblMerge`):** Memperkaya `tblTransactions` dengan atribut master (`Category`, `SubCategory`, `UnitPrice`, `CostPrice`, `Region`, `StoreName`, `ProductName`), metrik finansial (`Revenue`, `Profit`), tingkat diskon (`DiscountTier`), dan kolom bantu kronologis (`Year`, `MonthNumber`, `MonthName`, `YearMonth`, `YearMonthSort`) menggunakan `INDEX-MATCH`.
3. **Analisis Pivot & Grafik (`PivotTables`):** Membangun 4 PivotTable beserta PivotChart (*Monthly Revenue & Profit Trend*, *Revenue & Profit by Category*, *Revenue & Profit by Region*, dan *Top 5 Products by Revenue* dengan filter Top 5) serta 1 PivotTable KPI (`Sum of Revenue`, `Sum of Profit`, `Count of TransactionID`, dan `Average of Revenue`).
4. **Dashboard Interaktif (`Dashboard`):** Menyusun tata letak berbasis kartu dengan 4 KPI Card dinamis yang terhubung ke PivotTable KPI, 4 PivotChart berlabel judul dengan tombol field tersembunyi, serta 4 Slicer (`Year`, `Category`, `PaymentMethod`, `Region`) yang dihubungkan lewat `Report Connections` ke seluruh PivotTable.

### Metrik Utama & Temuan Bisnis
- **Total Revenue:** 14.301.903,15
- **Total Profit:** 3.826.314,67 (margin laba rata-rata 26,75%)
- **Total Transactions:** 5.000
- **Average Order Value (AOV):** 2.860,38
- **Performa Kategori:** *Electronics* (revenue 6.316.917,32; profit 1.632.228,96) dan *Fashion* (revenue 6.232.279,75; profit 1.660.525,19) menyumbang 87,7% total pendapatan, dengan *Fashion* mencatat laba bersih tertinggi dan *Groceries* (revenue 1.752.706,09; profit 533.560,53) memiliki rasio margin tertinggi (30,44%).
- **Performa Wilayah:** Wilayah *East* memimpin dengan revenue 5.600.680,41 (profit 1.498.458,92), unggul sekitar 92% dibanding *West* (2.920.406,93), *North* (2.900.701,08), dan *South* (2.880.114,73).
- **Top 5 Produk:** *Book Television* (605.028,60), *And Footwear* (585.613,02), *Set Dairy* (573.777,08), *Traditional Laptop* (521.031,01), dan *Beat Accessories* (498.224,74) menyumbang 2.783.674,45 (19,46% dari total pendapatan).
- **Catatan Tren:** Pendapatan bulanan umumnya berada di kisaran ~516 ribu hingga ~708 ribu dengan puncak pada April 2025 (708.233,48), sementara September 2025 (145.960,41) mencerminkan pencatatan sebagian bulan.

### Rekomendasi
- **Adopsi Praktik Wilayah East:** Jadikan ketersediaan stok, distribusi, dan promosi lokal di *East* sebagai acuan untuk mempersempit selisih penjualan di *North*, *South*, dan *West*.
- **Bundling Lintas Kategori:** Gabungkan produk unggulan *Electronics* dan *Fashion* dengan item *Groceries* untuk mendorong AOV melampaui 3.000,00.
- **Kampanye Berbasis Margin:** Fokuskan promosi *Fashion* dan *Groceries* pada puncak permintaan kuartal II sambil memperhatikan batas data parsial saat membaca tren akhir periode.
