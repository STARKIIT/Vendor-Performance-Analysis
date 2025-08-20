# Vendor Performance Analysis

## Project Domain

**Retail Analytics / Supply Chain Optimization**

This project focuses on analyzing vendor performance in the retail sector, leveraging inventory, purchase, and sales data to optimize procurement, pricing, and inventory management decisions.

This project analyzes vendor performance using purchase and sales data from a retail inventory database. It provides insights into vendor profitability, inventory turnover, pricing strategies, and sales optimization.

## Project Structure

- **ingestion_db.py**: Loads raw CSV files from the `data/` directory into the SQLite database (`inventory.db`). Each CSV is ingested as a table named after its filename.
- **get_vendor_summary.py**: Merges and cleans data from multiple tables to create a comprehensive vendor sales summary. The summary is saved as the `vendor_sales_summary` table in the database.
- **Exploratory Data Analysis.ipynb**: Jupyter notebook for exploring the database tables, understanding relationships, and building the aggregated summary table.
- **Vendor Performance Analysis.ipynb**: Jupyter notebook for advanced analysis, visualization, and business insights based on the vendor summary.
- **vendor_sales_summary.csv**: Example output of the aggregated vendor summary table.
- **logs/**: Contains log files for data ingestion and processing.

## Usage

1. **Data Ingestion**
   - Place your raw CSV files in the `data/` directory.
   - Run `ingestion_db.py` to load all CSVs into the database.

   ```bash
   python ingestion_db.py
   ```

2. **Vendor Summary Creation**
   - Run `get_vendor_summary.py` to create and clean the vendor summary table.

   ```bash
   python get_vendor_summary.py
   ```

3. **Analysis**
   - Open the notebooks (`Exploratory Data Analysis.ipynb` and `Vendor Performance Analysis.ipynb`) in Jupyter to explore and visualize vendor performance.

## Key Features

- Automated data ingestion from CSVs to SQLite.
- Aggregation and cleaning of vendor sales and purchase data.
- Calculation of profitability, margins, inventory turnover, and other metrics.
- Visualizations and statistical analysis for business decision-making.

## Requirements

- Python 3.x
- pandas
- sqlalchemy
- sqlite3
- seaborn, matplotlib (for notebooks)
- Jupyter Notebook

## Getting Started

1. Install dependencies:

   ```bash
   pip install pandas sqlalchemy seaborn matplotlib notebook
   ```

2. Follow the usage steps above.

## License

MIT License

