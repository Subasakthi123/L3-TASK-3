# Data Pipeline to a Warehouse

## Project Overview
This project demonstrates a simple data pipeline that loads raw sales data into a SQLite data warehouse and performs SQL-based analysis.

## Pipeline Workflow
1. Generate raw sales data.
2. Calculate sales revenue using Python.
3. Store raw data in CSV format.
4. Load data into a SQLite database.
5. Perform category-wise sales analysis.

## Tools Used
- Python
- Pandas
- SQLite
- SQL
- Google Colab

## Key Results

| Category | Total Revenue |
|---|---:|
| Electronics | ₹180,000 |
| Accessories | ₹8,100 |
| **Total** | **₹188,100** |

## Project Files
- `raw_sales.csv` – Raw sales dataset.
- `sales_warehouse.db` – SQLite data warehouse.
- `Data_Pipeline_Warehouse.ipynb` – Python pipeline notebook.

## Future Improvements
- Schedule automatic data loading.
- Connect a Streamlit dashboard.
- Add more sales data sources.
- Implement automated data validation.

## Note
This project uses sample sales data for demonstration purposes.
