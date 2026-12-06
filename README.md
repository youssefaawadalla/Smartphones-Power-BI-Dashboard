[smartphones_power_bi_dashboard_readme.md](https://github.com/user-attachments/files/35949664/smartphones_power_bi_dashboard_readme.md)
# 📱 Smartphones Power BI Dashboard

An interactive, end-to-end Power BI analytics solution designed to explore smartphone market trends, hardware performance, display specifications, camera capabilities, and connectivity features across 1,020 devices.

---

## 📊 Data Source

The dataset used for this project is sourced from the [Smartphones Dataset on Kaggle](https://www.kaggle.com/datasets/nishantdeswal1810/smartphones). It contains 1,020 records detailing brand, model, pricing, user ratings, and raw specification strings.

---

## 🛠️ Step 1: Data Preparation & ETL (Power Query)

Raw smartphone specifications are stored as dense, semi-structured text strings. Extensive transformations were performed in **Power Query** to clean, parse, and standardize the dataset into an analytical model:

### 1. Price Standardization
* Extracted numeric pricing values from raw currency strings and converted them into standardized **USD** values (`Price (USD)`), formatted as Currency.

### 2. Feature Extraction & Text Parsing
Complex multi-attribute text columns were parsed into distinct, structured columns:
* **From `Sim`:** Extracted boolean flags for `Dual Sim Support`, `5G Support`, `VoLTE Support`, `Wi-Fi Support`, `NFC Support`, and `IR Blaster Support`.
* **From `Processor`:** Extracted `Processor Brand` (e.g., Qualcomm, MediaTek, Apple Bionic, Samsung Exynos, Google Tensor, Huawei Kirin, Unisoc) and `Processor Speed (GHz)`.
* **From `RAM`:** Separated raw text (`RAM Text`, `Internal Storage Text`) and parsed numeric values into `RAM (GB)` and `Internal Storage (GB)`.
* **From `Battery`:** Extracted `Battery Capacity (mAh)` and a boolean `Fast Charging Support` indicator.
* **From `Display`:** Parsed `Display Size (Inches)`, `Resolution Width Pixels`, `Resolution Height Pixels`, and `Refresh Rate (Hz)`.
* **From `Camera`:** Extracted `Main Rear Camera (MP)`, `Number of Rear Cameras`, and `Front Camera (MP)`.
* **From `Card`:** Created a boolean `Memory Card Support` column and extracted `Max Card Size (GB)`.
* **From `OS`:** Grouped raw operating system versions into clean categories under `OS Type` (`Android`, `iOS`, `Other/Unknown`).

### 3. Unit Conversion
* Standardized memory and storage capacities to **Gigabytes (GB)**, converting values originally listed in Megabytes (MB) or Terabytes (TB) (e.g., converting `1 TB` memory card support to `1000 GB` / `1024 GB` scale and standardizing RAM/Storage metrics).

### 4. Data Type Enforcement
* Assigned strict data types across all 30+ columns—including **Currency** (`Price (USD)`), **Decimal Number** (`Display Size (Inches)`, `Processor Speed (GHz)`), **Whole Number** (`Rating`, `RAM (GB)`, `Battery Capacity (mAh)`), **True/False Boolean** (connectivity and hardware flags), and **Text**—to ensure accurate aggregations and filtering.

---

## 📐 Step 2: Data Modeling, Hierarchies & DAX

### 1. Attribute Hierarchies
To enable intuitive drill-down exploration within visuals, four custom hierarchies were established in the Data model:
* **Product Hierarchy:** `Brand` $\rightarrow$ `Model`
* **Processor Hierarchy:** `Processor Brand` $\rightarrow$ `Processor Speed (GHz)`
* **Display Hierarchy:** `Display Size (Inches)` $\rightarrow$ `Resolution Width Pixels` $\rightarrow$ `Resolution Height Pixels` $\rightarrow$ `Refresh Rate (Hz)`
* **Camera Hierarchy:** `Number of Rear Cameras` $\rightarrow$ `Main Rear Camera (MP)`

### 2. Custom DAX Measures
Key performance indicators (KPIs) were created using DAX to dynamically evaluate feature adoption across filtered subsets:

```dax
% 5G Supported = 
DIVIDE(
    CALCULATE(COUNTROWS('Smartphones'), 'Smartphones'[5G Support] = TRUE()),
    COUNTROWS('Smartphones'),
    0
)
```

```dax
% Fast Charging Support = 
DIVIDE(
    CALCULATE(COUNTROWS('Smartphones'), 'Smartphones'[Fast Charging Support] = TRUE()),
    COUNTROWS('Smartphones'),
    0
)
```

---

## 📈 Step 3: Dashboard Pages & Visual Breakdown

The report is organized into three interactive pages, styled with custom rounded container cards, consistent typography, and global/page-level slicers.

### Page 1: Smartphone Market Analysis
Provides an executive overview of the smartphone landscape, pricing distribution, and OS market share.
* **Interactive Slicers:** Dropdowns for `Brand` and `OS Type`; checkbox toggles for `Dual Sim Support`, `Fast Charging Support`, and `5G Support`.
* **KPI Summary Banner:** Multi-row/Card display tracking **1,020** Total Smartphones, **78.26** Average Rating, **$237.78** Median Price (USD), **82%** Fast Charging Support, and **54%** 5G Supported.
* **Visuals:**
  * *Which brands are most/least expensive?* — Horizontal bar chart ranking brands by Median Price (USD).
  * *Which brands are rated highest?* — Column chart comparing Average Rating across brands.
  * *OS Market share* — Donut chart illustrating device distribution across Android (68.82%), Other/Unknown (27.94%), and iOS (3.24%).
  * *Prices across different operating systems* — Column chart comparing Median Price (USD) by `OS Type`.

### Page 2: Performance & Display Insights
Examines how internal silicon, memory configurations, and screen specifications drive device pricing and user satisfaction.
* **Interactive Slicers:** Dropdown filters for `Brand`, `RAM (GB)`, `Internal Storage (GB)`, `Display Size (Inches)`, and `Refresh Rate (Hz)`.
* **Visuals:**
  * *Price vs. Rating by Processor Brand* — Scatter plot mapping Median Price (USD) against Average Rating across chipset manufacturers (Qualcomm, Apple Bionic, Google Tensor, Samsung Exynos, MediaTek, etc.).
  * *How display size, resolution, and refresh rate influence pricing?* — Clustered column chart analyzing Average Price (USD) across `Display Size (Inches)` segmented by `Refresh Rate (Hz)` (90 Hz to 240 Hz).
  * **Detailed Specification Matrix/Table:** Granular model-level breakdown featuring conditional color-scale formatting on `Price (USD)` and `Rating`, alongside `Processor Brand`, `RAM (GB)`, `Internal Storage (GB)`, `Display Size (Inches)`, and `Refresh Rate (Hz)`.

### Page 3: Camera & Connectivity Analysis
Focuses on imaging hardware, 5G rollout by manufacturer, and utility connectivity features.
* **Interactive Slicers:** Dropdowns for `Main Rear Camera (MP)` and `Front Camera (MP)`; checkbox toggles for `Memory Card Support` and `NFC Support`.
* **Visuals:**
  * *Does a higher main camera megapixel count correlate with higher user ratings?* — Horizontal bar chart comparing Average Rating across `Main Rear Camera (MP)` tiers (up to 200 MP).
  * *Which brands are leading in offering 5G connectivity?* — Stacked column chart showing total device counts per brand split by `5G Support` (`TRUE` vs. `FALSE`).
  * **Connectivity Feature Table:** Detailed device catalog displaying `Brand`, `Model`, conditionally formatted `Price (USD)`, and boolean/numeric indicators for `5G Support`, `Dual Sim Support`, `NFC Support`, `IR Blaster Support`, `Memory Card Support`, and `Max Card Size (GB)`.

---

## 🚀 How to Use This Project

1. Download the `.pbix` report file and ensure you have **Microsoft Power BI Desktop** installed.
2. Open the file in Power BI Desktop.
3. *(Optional)* If refreshing from the raw Kaggle CSV, update the file path parameter in **Transform Data (Power Query)** $\rightarrow$ **Data Source Settings** to point to your local dataset copy.
4. Use the top slicer panels on each page to filter by brand, hardware specs, or connectivity features, and click on chart elements to cross-filter visuals dynamically.
