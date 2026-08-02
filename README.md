# 📊 Sales & Customer Analytics Dashboard (Tableau)

An enterprise-level, dual-page interactive Tableau dashboard designed to deliver executive insights into multi-year sales performance, profitability trends, product subcategory margins, and customer purchasing patterns.

---

## 📸 Dashboard Preview

### 1. Sales Dashboard Overview
![Sales Dashboard](docs/images/Sales_dashboard.png)

### 2. Customer Dashboard Overview
![Customer Dashboard](docs/images/Customer_dashboard.png)

---

## 📌 Executive Summary & Key Metrics (2023)

### 📈 Sales Performance Overview
* **Total Sales:** **$733K** (**+20.4%** YoY)
* **Total Profit:** **$93K** (**+12.5%** YoY)
* **Total Quantity:** **12K** (**+26.8%** YoY)
* **Subcategory Highlights:** High profitability across *Copiers*, *Phones*, and *Accessories*. *Tables* and *Machines* showed profit margin losses despite decent volume.
* **Weekly Performance:** Sales averaged **$14K/week** and Profit averaged **$2K/week**, with notable sales spikes in Q4.

### 👥 Customer Analytics Overview
* **Total Customers:** **693** (**+8.6%** YoY)
* **Average Sales Per Customer:** **$1,058** (**+10.8%** YoY)
* **Total Orders Placed:** **1,687** (**+28.3%** YoY)
* **Customer Purchasing Distribution:** The majority of active customers placed 1–3 orders in 2023 (peak segments at 1 and 2 orders with 200 customers each).
* **Top Performing Customer:** **Raymond Buch** led net profit contribution at **$6,781** generated across 3 orders ($14,203 total sales).

---

## 🛠️ Technical Implementation & Features

* **Advanced Tableau Calculations:**
  * **Level of Detail (`FIXED` LOD) Expressions:** Used to calculate customer order frequencies for the purchasing distribution histogram.
  * **Window Functions (`WINDOW_MAX`, `WINDOW_MIN`, `WINDOW_AVG`):** Applied to dynamically highlight highest/lowest monthly sparkline callouts and weekly average threshold lines.
  * **Dynamic Year Parameters:** Parameter-driven time intelligence allowing users to switch baseline comparison years dynamically across the entire workbook.
* **Enterprise UI/UX Design:**
  * Collapsible/floating filter panel for Product (Category, Subcategory) and Location (Region, State, City).
  * Seamless cross-dashboard navigation controls.
  * Precise container hierarchy (vertical/horizontal nesting) with standardized padding and border alignments.

---

## 📁 Repository Structure

```text
Tableau-Sales-Customer-Analytics/
│
├── README.md                          # Main project documentation
├── .gitignore                         # Git ignore file
│
├── datasets/                          # Project datasets
│   └── Sales_Dataset.csv              # Raw sales data
│
├── reports/                           # Tableau Packaged Workbook
│   └── Sales_Customer_Analytics.twbx  # Final Tableau file
│
└── docs/                              # Project documentation & visuals
    ├── Requirements-Notes.md          # Stakeholder user stories & visual mapping
    ├── Data-Dictionary.md             # Data fields & calculated formulas reference
    └── images/                        # High-res dashboard screenshots
        ├── sales_dashboard.png        
        └── customer_dashboard.png
