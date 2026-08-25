# 📊 Sales & Revenue Analysis Dashboard

An interactive data analysis dashboard built with **Python, Pandas, Matplotlib, and ipywidgets** to visualize sales performance, track KPIs, and generate business insights from raw sales data.

---

## 📝 Description

This project analyzes a year's worth of sales transaction data to answer key business questions: How is revenue trending over time? Which products and regions perform best? How does discounting affect revenue? The dashboard combines KPI summaries, visual charts, and interactive filters (region and date range) to make exploring the data fast and intuitive — all inside a Jupyter Notebook.

---

## ✨ Key Features

- 📥 **Data Import** — Loads and cleans sales data from a CSV file using Pandas
- 📈 **KPI Tracking** — Total Sales, Total Revenue, Total Orders, Average Order Value
- 🏆 **Top Products Analysis** — Identifies best-performing products by revenue
- 📅 **Revenue Trend Analysis** — Monthly revenue trend with seasonal pattern insights
- 🌍 **Region-wise Breakdown** — Revenue share across North, South, East, and West regions
- 🗂️ **Category Comparison** — Revenue comparison across Electronics, Furniture, Footwear, and Accessories
- 🎛️ **Interactive Filters (Slicers)** — Dropdown-based region filter and date-range filter using ipywidgets
- 💡 **Business Insights** — Summary of key findings and actionable recommendations

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data loading, cleaning, and analysis |
| Matplotlib | Data visualization (bar, line, pie charts) |
| ipywidgets | Interactive filters/slicers |
| Jupyter Notebook | Development environment |
| VS Code | Code editor |

---

## 📁 Project Structure

```
Sales-Revenue-Dashboard/
│
├── data/
│   └── sales_data.csv          # Sales dataset (2025, 1500 records)
│
├── sales_dashboard.ipynb       # Main notebook with analysis & visualizations
│
├── requirements.txt            # Python dependencies
│
└── README.md                   # Project documentation
```

---

## 📊 Dataset Overview

The dataset contains **1,500 sales records** spanning January–December 2025, with the following fields:

| Column | Description |
|--------|--------------|
| `OrderID` | Unique order identifier |
| `Date` | Date of the order |
| `Product` | Product name |
| `Category` | Product category (Electronics, Furniture, Footwear, Accessories) |
| `Region` | Sales region (North, South, East, West) |
| `Quantity` | Units sold |
| `UnitPrice` | Price per unit |
| `Discount%` | Discount applied |
| `Sales` | Sales amount before discount |
| `Revenue` | Final revenue after discount |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- VS Code with the Jupyter extension (or any Jupyter-compatible environment)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/Sales-Revenue-Dashboard.git
   cd Sales-Revenue-Dashboard
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Mac/Linux
   source venv/bin/activate
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

4. Open `sales_dashboard.ipynb` in VS Code and run all cells

---

## 💡 Key Insights

- **Seasonal trend:** Revenue increases significantly during Oct–Dec, reflecting a festive season boost.
- **Top products:** Electronics (Laptop, Smartphone) drive the largest share of revenue.
- **Regional performance:** Revenue is fairly distributed but varies noticeably by region.
- **Recommendation:** Increase inventory and marketing spend ahead of the peak season (Sep–Oct) to capitalize on demand.

---

## 📌 Future Improvements

- Add support for importing data directly from a database
- Convert notebook into a full web dashboard using Streamlit or Dash
- Add year-over-year comparison once multi-year data is available

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
