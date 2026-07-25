# Customer Churn Analytics & Targeted Retention Strategy

An end-to-end Data Science and Business Analytics project for a European Bank with 10,000 customers (20.4% churn rate). 

This project combines **Exploratory Data Analysis (EDA)**, **Customer Behavioral Segmentation (K-Means)**, **Machine Learning Churn Prediction (Random Forest)**, and **Financial ROI Simulation** to convert churn predictions into actionable, high-ROI retention campaigns.

---

## 📌 Executive Summary

- **Problem Statement**: The bank loses 20.4% of its customer base annually (~2x industry average of 10%). Blanket retention discounts are wasteful and inefficient.
- **Machine Learning Performance**: Random Forest model achieved **0.85 ROC-AUC** and **50.5% Recall** evaluated on a strict **out-of-sample holdout test set**.
- **Business Impact & ROI**: Targeting top-tier risk customers (*High-Balance Risk Segment*) yields an estimated **152% ROI** with conservative 30% retention campaign success rates.

---

## 🛠️ Tech Stack & Key Libraries

| Component | Tools / Libraries | Purpose |
| :--- | :--- | :--- |
| **Data Manipulation** | `Pandas`, `NumPy` | Cleaning, feature engineering, and statistical aggregation |
| **Data Visualization** | `Matplotlib`, `Seaborn` | Exploratory data analysis, correlation matrices, ROC curves |
| **Machine Learning** | `Scikit-learn` (`StandardScaler`, `KMeans`, `RandomForestClassifier`) | Customer segmentation, predictive modeling, out-of-sample evaluation |
| **Model Persistence** | `Joblib` | Exporting trained models, scalers, and label encoders |
| **Business Dashboard** | `Power BI` | Executive summary, interactive segmentation, ROI simulator |

---

## 📁 Repository Structure

```text
Customer_Churn_Project/
├── data/
│   ├── raw/                 # Original Kaggle dataset (Churn_Modelling.csv)
│   └── processed/           # Processed datasets, segment profiles & model predictions
├── models/                  # Saved ML model (churn_model.pkl), scaler & encoders
├── notebooks/               # 4 sequential Jupyter Notebooks
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Segmentation.ipynb
│   ├── 03_Churn_Model.ipynb
│   └── 04_ROI_Recommendations.ipynb
├── powerbi/                 # Power BI Dashboard (.pbix file)
├── powerbi_data/            # Exported tables for Power BI integration
├── requirements.txt         # Dependencies
└── README.md                # Project documentation
```

---

## 🔍 Machine Learning & Business Methodology

### 1. Data Cleaning & Feature Engineering
- Identifier columns (`RowNumber`, `CustomerId`, `Surname`) removed to eliminate noise.
- Feature engineered `Balance_Salary_Ratio` (financial leverage), `Tenure_Product` (customer loyalty engagement), and binned `Age_Group`.

### 2. Behavioral Segmentation (K-Means)
Identified 4 distinct customer personas using feature scaling and the Elbow Method:
1. **At-Risk Traditional** (Segment 0): Middle-aged, moderate balances, elevated churn risk (35.4%).
2. **High-Value Loyal** (Segment 1): Younger, multi-product holders, low churn risk (8.1%).
3. **High-Balance Risk** (Segment 2): Older, high balance, severe churn risk (45.2%).
4. **Low-Value Starter** (Segment 3): Young, lower balances, single product holders.

### 3. Predictive Modeling (Random Forest)
- **Data Leakage Prevention**: Stratified train/test split (80/20) executed *before* model training.
- **Top Predictive Features**:
  - `Age` (~32% Gini Importance): Churn peaks between ages 40–55.
  - `NumOfProducts` (~18% Importance): Customers with 1 product churn at higher rates; 2 products is the sweet spot.
  - `IsActiveMember` (~12% Importance): Inactive members are 3x more likely to leave.

### 4. Financial ROI & Retention Strategy Simulation
Retention spend is allocated based on Customer Lifetime Value (CLV) and Segment Risk:

| Customer Segment | Churn Rate | Annual CLV | Retention Offer | Cost / Customer | Estimated ROI |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **High-Balance Risk** | 45.2% | ₹3,850 | Dedicated Relationship Manager | ₹1,000 | **152%** |
| **At-Risk Traditional** | 35.4% | ₹2,100 | Proactive Outreach + Fee Discount | ₹500 | **110%** |
| **Low-Value Starter** | 14.8% | ₹1,200 | Automated Digital Onboarding | ₹100 | **35%** |
| **High-Value Loyal** | 8.1% | ₹2,900 | Loyalty Email Perks (Minimal Spend) | ₹200 | **Maintain** |

---

## 📊 Power BI Dashboard Highlights

The interactive dashboard ([powerbi/retention_dashboard.pbix](file:///d:/Customer_Churn_Project/powerbi/retention_dashboard.pbix) — see full documentation in [powerbi/README.md](file:///d:/Customer_Churn_Project/powerbi/README.md)) includes:
- **Executive Overview**: High-level KPIs (Total Customers, Overall Churn Rate, At-Risk Capital).
- **Segment Deep Dive**: Demographic and behavioral distribution across segments.
- **ROI Simulator**: Interactive scenario testing for campaign budgets and effectiveness rates.

---

## 🚀 How to Run

### Prerequisites
- Python 3.8+
- Power BI Desktop (optional, for `.pbix` viewing)

### Execution Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/TanujaSonawane/Customer_Churn_Project.git
   cd Customer_Churn_Project
   ```
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter Notebooks sequentially:
   - `01_Data_Exploration.ipynb` $\rightarrow$ `02_Segmentation.ipynb` $\rightarrow$ `03_Churn_Model.ipynb` $\rightarrow$ `04_ROI_Recommendations.ipynb`

---

## 👤 Author & Contact

**Tanuja Sonawane**
- [LinkedIn Profile](https://www.linkedin.com/in/tanuja-sonawane-719964292)
- Email: tanuja.sonawane16@gmail.com
