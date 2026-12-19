# 📊 Sales Data Analysis Dashboard

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Charts-3F4F75?logo=plotly&logoColor=white)

An interactive dashboard that turns a raw sales CSV into KPIs, trend charts and plain-English business insights, so a manager can see which regions, categories and products drive revenue and profit without writing any code.

---

## ✨ What it does

- **Upload any sales CSV** and validate it automatically (missing columns are flagged)
- **Filter** by region, category and date range from the sidebar
- **KPIs:** total sales, total profit, profit margin, orders, quantity, average order value
- **Charts:** sales by region and category, monthly sales trend, sales vs. profit by product, top 5 products
- **Automated insights:** best region, best category, top product and most profitable region, written out in plain language
- **Data quality report:** missing values, duplicate rows and dataset summary

## 💡 Example insights from the sample data

Running the dashboard on the included `data.csv` (22 orders, Jan–Mar 2026) shows:

- **₹10.4 lakh in sales and ₹2.0 lakh in profit**, an overall margin of **19.4%**
- **North** is the top region with **32%** of sales, with South close behind at 30%
- **Electronics brings in 90% of revenue but only a 17% margin**, while **Accessories earn a 37% margin** on 10% of revenue
- **Laptops** are the best-selling product (₹3.5 lakh); the **Mouse** has the highest margin (40%)

## 🛠️ Tech stack

| Purpose | Tool |
|---|---|
| Data processing | Python, Pandas |
| Visualization | Plotly Express |
| Web app | Streamlit |

## 📁 Project structure

```
Data-Analysis-Dashboard/
├── app.py              # Streamlit app (loading, filters, KPIs, charts, insights)
├── data.csv            # Sample sales dataset
├── requirements.txt    # Python dependencies
└── README.md
```

## 📄 Input data format

The CSV must contain these columns:

| Column | Example | Notes |
|---|---|---|
| Date | 02-01-2026 | Day-first (DD-MM-YYYY) |
| Product | Laptop | |
| Category | Electronics | |
| Region | West | |
| Sales | 75000 | Numeric |
| Quantity | 3 | Numeric |
| Profit | 12000 | Numeric |

A sample file (`data.csv`) is included.

## ▶️ Run it locally

```bash
# 1. Clone the repository
git clone https://github.com/parth0017/Data-Analysis-Dashboard.git
cd Data-Analysis-Dashboard

# 2. Create and activate a virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the app
streamlit run app.py
```

Then open http://localhost:8501 and upload `data.csv` (or your own file).

## 🔮 Future improvements

- Sales forecasting with a time-series model
- Download filtered data and charts as CSV / PDF
- Connect to a SQL database instead of CSV uploads

## 👤 Author

**Parth Lathiya**, Surat, India · [GitHub](https://github.com/parth0017)
