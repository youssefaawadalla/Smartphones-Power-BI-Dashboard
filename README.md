# 📱 Smartphones Power BI Dashboard

## Data Source

The data used for this dashboard is sourced from the [Smartphones Dataset on Kaggle](https://www.kaggle.com/datasets/nishantdeswal1810/smartphones).

## Dashboard Pages

The dashboard is structured into several interactive pages for easy navigation:

1.  **Smartphone Market Analysis:** Provide a high-level summary of the smartphone market and key pricing trends.
2.  **Performance & Display Insights:** Dive deeper into how processor, RAM, and display features impact price and rating.
3.  **Camera & Connectivity Analysis:** Focus on imaging capabilities and network/utility features.

## Data Preparation (Power Query)

Raw data was cleaned and prepared accordingly in Power Query for data quality and usability. The major steps are:

* Price Standardization: Extracted numerical price from text and standardized to USD.
* Feature Extraction: Pulled out structured, usable columns (e.g., `5G Support`, `RAM (GB)`, `Battery Capacity (mAh)`, `Main Rear Camera (MP)`, `OS Type`) from complex text fields (`SIM`, `Processor`, `RAM`, `Battery`, `Display`, `Camera`, `Card`, `OS`) that were parsed.
* Unit Conversion: Standardized RAM and Internal Storage values to Gigabytes (GB), converting both MB and TB units from the raw data.
* Data Type Conversion: Ensured that all columns are in the correct data types (e.g., Currency, Decimal Number, Whole Number, Boolean, Text).
* Hierarchy Creation: Established hierarchies for Product (Brand > Model), Display, Processor, and Camera specifications for improved drill-down functionality.
