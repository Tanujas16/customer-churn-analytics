# 📊 Power BI Retention Dashboard Documentation

This directory contains the Power BI Desktop dashboard ([retention_dashboard.pbix](file:///d:/Customer_Churn_Project/powerbi/retention_dashboard.pbix)) and its data integration pipeline.

---

## 📁 Power BI Data Integration

The dashboard connects to processed CSV files generated at the end of **Notebook 4** in the `powerbi_data/` directory:

| Export File | Purpose | Key Measures / Columns |
| :--- | :--- | :--- |
| **`powerbi_data/customer_data.csv`** | Main Fact Table (10,000 customers) | Demographics, `Exited`, `churn_probability`, `churn_prediction`, `Segment_Name`, `Annual_Profit` |
| **`powerbi_data/geography_performance.csv`** | Geographic Summary Dimension | `Geography`, `ChurnRate`, `CustomerCount`, `AvgBalance` |
| **`powerbi_data/segment_summary.csv`** | Segment Persona Summary | `Segment_Name`, `Churn_Rate`, `Balance`, `Annual_Profit`, `Age` |

---

## 🎨 Dashboard Page Structure

### **Page 1: Executive Overview**
- **KPI Cards**:
  - `Total Customers`: **10,000**
  - `Overall Churn Rate`: **20.4%**
  - `Total Deposits at Risk`: **₹155.8M**
  - `Avg Annual CLV`: **₹2,600**
- **Visuals**:
  - **Donut Chart**: Churn Rate by Geography (*Germany: 32.4%, France: 16.2%, Spain: 16.7%*).
  - **Stacked Column Chart**: Churn Rate by Age Group (*Peaks at 40-50 and 50-60 age brackets*).
  - **Clustered Bar Chart**: Churn Rate by Product Count (*1 product: 27%, 2 products: 7%, 3+ products: >80%*).

---

### **Page 2: Customer Segmentation & Risk Matrix**
- **KPI Cards**:
  - `High-Balance Risk Count`: **3,253 customers**
  - `High-Balance Risk Churn Rate`: **28.7%**
  - `Out-of-Sample Model Recall`: **74.5%**
- **Visuals**:
  - **Scatter Plot**: Balance vs. Age colored by `Segment_Name`.
  - **Feature Importance Bar Chart**: Top drivers of churn (`Age`, `NumOfProducts`, `IsActiveMember`, `Balance`).
  - **Matrix Visual**: Detailed summary table by segment.

---

### **Page 3: ROI & Retention Campaign Simulator**
- **KPI Cards**:
  - `Total Campaign Spend`: **₹141,500**
  - `Customers Retained (at 30% success)`: **611 customers**
  - `Expected Gross Savings`: **₹329,400**
  - `Net Campaign ROI`: **133%**
- **Visuals**:
  - **Waterfall Chart**: Spend vs. Gross Savings vs. Net Profit by Segment.
  - **Line Chart**: Portfolio ROI Sensitivity across 10%–50% campaign success rates.

---

## 📐 Key DAX Measures

```dax
// 1. Total Customer Count
Total Customers = COUNTROWS('customer_data')

// 2. Churned Customer Count
Churned Customers = CALCULATE(COUNTROWS('customer_data'), 'customer_data'[Exited] = 1)

// 3. Overall Churn Rate
Churn Rate = DIVIDE([Churned Customers], [Total Customers], 0)

// 4. Deposits at Risk (₹)
Deposits at Risk = CALCULATE(SUM('customer_data'[Balance]), 'customer_data'[Exited] = 1)

// 5. Projected Retention Savings (₹ at 30% effectiveness)
Projected Savings = 
VAR RetainedCount = [Churned Customers] * 0.30
RETURN RetainedCount * AVERAGE('customer_data'[Annual_Profit])
```

---

## 🔄 How to Refresh Data in Power BI Desktop

1. Open `powerbi/retention_dashboard.pbix` in **Power BI Desktop**.
2. Click **Refresh** on the Home Ribbon.
3. Power BI will automatically pull updated records and predictions from `powerbi_data/customer_data.csv`.
