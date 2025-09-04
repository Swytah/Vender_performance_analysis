# 📊 Vendor Performance Analysis  

This project builds a pipeline to ingest raw vendor data, generate a consolidated **Vendor Sales Summary**, and perform **exploratory data analysis (EDA)** to produce valuable business insights.  

---

## 📂 Project Structure  

├── data/ # Input CSV files (purchases, sales, prices, etc.)
├── ingestion_db.py # Script to load raw CSVs into SQLite DB
├── get_vendor_summary.py # Script to create & clean vendor_sales_summary table
├── Exploratory Data Analysis.ipynb # Notebooks for analysis & visualization
├── Vendor performance analysis.ipynb
├── logs/
│ └── ingestion_db.log # Pipeline execution logs
├── inventory.db # SQLite database (created automatically)
└── README.md # Project documentation

yaml
Copy code

---

## 🚀 Workflow  

### **1️⃣ Data Ingestion** (`ingestion_db.py`)  
- Reads all CSV files from the `data/` directory  
- Creates tables in the **SQLite** database (`inventory.db`)  
- Logs ingestion times in `logs/ingestion_db.log`  

**Run:**  
```bash
python ingestion_db.py
2️⃣ Vendor Summary Creation (get_vendor_summary.py)
Joins purchases, sales, freight, and pricing tables

Adds calculated columns:

GrossProfit

ProfitMargin

StockTurnOver

SalesPurchaseRation

Creates a clean table: vendor_sales_summary

Run:

bash
Copy code
python get_vendor_summary.py
Logs are saved in logs/get_vendor_summary.log.

3️⃣ Exploratory Data Analysis (Jupyter Notebooks)
Open the notebooks:

Exploratory Data Analysis.ipynb

Vendor performance analysis.ipynb

Includes:

Brand performance summaries

Low turnover vendor analysis

Purchase contribution by vendor

Top brands/vendors by sales

⚙️ Requirements
Python 3.8+

Required packages:

bash
Copy code
pip install pandas sqlalchemy openpyxl jupyter
📝 Logs
logs/ingestion_db.log → Tracks ingestion times, errors, and summary creation steps.

Useful for debugging ETL performance and data quality issues.

🏁 Quick Start
bash
Copy code
# 1. Ingest raw CSVs
python ingestion_db.py

# 2. Create vendor summary
python get_vendor_summary.py

# 3. Open notebooks for analysis
jupyter notebook
