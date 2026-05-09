# 📊 Customer Churn — Exploratory Data Analysis

> Deep-dive EDA on telecom customer churn data using Python — uncovering patterns that drive customer attrition.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat-square&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plotting-11557c?style=flat-square)

---

## 🎯 Objective

Analyse a telecom customer churn dataset to understand the key behavioural and demographic patterns that lead customers to leave the service. This EDA forms the foundation for predictive churn modelling.

---

## 📌 Key Analysis Performed

| Analysis | Description |
|---|---|
| 🔍 Data Inspection | Shape, info, null values, data types |
| 🎯 Target Analysis | Churn distribution — Yes vs No |
| 📊 Internet Service | Bar chart of service type distribution |
| 📈 Tenure Distribution | Histogram of customer tenure (30 bins) |
| 💰 Monthly Charges | Scatter plot vs tenure to spot pricing patterns |
| 🧓 Senior Citizens | Filtered analysis by age & payment method |
| 📋 Contract Types | Extracted customers with 2-year mailed contracts |
| 🔀 Random Sampling | 333 random records for quick analysis |

---

## 📁 Project Structure

```
customer-churn-eda/
├── customer_churn_eda.ipynb    # Main analysis notebook
└── README.md                   # Project documentation
```

---

## 🛠️ Tech Stack

- **Python 3.x**
- **Pandas** — data manipulation and filtering
- **NumPy** — numerical operations
- **Matplotlib** — bar charts, histograms, scatter plots
- **Seaborn** — statistical visualizations

---

## 📊 Key Insights

- Customers with **month-to-month contracts** have significantly higher churn rates
- **Senior citizens** paying via **electronic check** show elevated churn
- Customers with **shorter tenure + high monthly charges** are most at risk
- **Fiber optic** internet service users churn more than DSL users

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/sidducv0528/customer-churn-eda.git
cd customer-churn-eda
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the notebook
```bash
jupyter notebook customer_churn_eda.ipynb
```

> **Dataset:** IBM Telco Customer Churn Dataset — [View Dataset](https://drive.google.com/file/d/12EhuZeR3WOEAo2YHz7gjtbWGLqka-k5S/view)

---

## 👤 Author

**Siddu Varikuppala**
- 🎓 B.Sc (Honours) | Data Science Enthusiast | Hyderabad
- 💼 [LinkedIn](https://www.linkedin.com/in/siddu-data/)
- 💻 [GitHub](https://github.com/sidducv0528)

---

> *Part of my Data Science & ML portfolio — trained under IIT Roorkee Data Science Programme (Intellipaat)*

---


---

## 📂 Dataset Included

| File | Rows | Columns | Description |
|---|---|---|---|
| `telco_churn_sample.csv` | 500 | 18 | Sample Telco customer churn data |

**Full dataset:** [IBM Telco Customer Churn — Kaggle](https://www.kaggle.com/blastchar/telco-customer-churn)

## 📸 Output Screenshots

![EDA Analysis](outputs/churn_eda_analysis.png)

*Charts showing: Churn distribution, Internet service breakdown, Tenure histogram, Monthly charges vs tenure scatter plot*
