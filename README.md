# 🌾 Climate & Agricultural Analysis: Clustering and Fitting

Analysing the impact of climate variables on global crop yield using **KMeans Clustering** and **Linear Regression** on a real-world climate and agriculture dataset.

---

## 📁 Repository Structure

```
├── data.csv                        # Climate and agriculture dataset
├── clustering_and_fitting.py       # Main Python script
├── requirements.txt                # Python dependencies
├── .gitignore
└── README.md
```

---

## 📌 Project Overview

This project investigates how climate and economic factors influence agricultural output across countries. The analysis covers the full data science pipeline — from cleaning and exploration, through clustering, to predictive modelling.

**Key questions explored:**
- How does temperature relate to crop yield?
- Can climate zones be identified through unsupervised learning?
- Can economic impact predict crop yield via linear regression?

---

## 🧹 Data Cleaning & Preprocessing

- Dropped rows with missing values for complete statistical processing
- Selected relevant numeric columns: temperature, precipitation, CO₂ emissions, crop yield, irrigation access, pesticide/fertiliser use, soil health index, economic impact, and year
- Printed summary statistics and a full correlation matrix before analysis

---

## 📊 Exploratory Data Analysis

### Plot 1 — Temperature vs Crop Yield (Relational)
A scatter plot of Average Temperature (°C) against Crop Yield (MT/HA) shows **weak linear correlation**. Yields range from 0.5 to 5 MT/HA with a mean of 2.24 MT/HA. Moderate temperatures (10–25°C) tend to produce better yields, but temperature alone is not a strong predictor.

### Plot 2 — Histogram of Crop Yield (Categorical)
The distribution is slightly right-skewed (skewness = 0.36) with most values between 1.5–3.0 MT/HA. Negative excess kurtosis (−0.57) indicates yields are spread out rather than tightly clustered — a platykurtic distribution.

**Statistical Moments for Crop Yield:**
| Metric | Value |
|---|---|
| Mean | 2.24 MT/HA |
| Standard Deviation | 1.00 |
| Skewness | 0.36 (right-skewed) |
| Excess Kurtosis | −0.57 (platykurtic) |

### Plot 3 — Correlation Heatmap (Statistical)
Most climate variables show minimal correlations with each other. The standout finding is a **strong positive correlation (≈0.73) between Economic Impact (Million USD) and Crop Yield** — higher production directly drives greater economic value.

---

## 🔵 Clustering Analysis (KMeans)

**Features used:** `Average_Temperature_C` and `Total_Precipitation_mm`

- Data was standardised using `StandardScaler` before clustering
- Optimal number of clusters determined by **silhouette scores**:

| k | Silhouette Score |
|---|---|
| 2 | 0.354 |
| 3 | 0.381 |
| **4** | **0.403** ✅ |
| 5 | 0.380 |

**Best k = 4**, identifying four distinct climate zones:

| Cluster | Description |
|---|---|
| 0 | High precipitation + Low temperature |
| 1 | Moderate precipitation + Moderate temperature |
| 2 | High temperature + Moderate precipitation |
| 3 | High temperature + Low precipitation |

---

## 📈 Linear Regression Fitting

**Feature:** `Economic_Impact_Million_USD` → **Target:** `Crop_Yield_MT_per_HA`

| Metric | Value |
|---|---|
| R² | 0.552 |
| MAE | 0.551 |
| RMSE | 0.688 |

The model explains ~55% of the variance in crop yield. The fitted line follows the positive trend in the data, confirming that higher economic impact is associated with higher agricultural output.

---

## 🛠️ Technologies Used

- **Python 3**
- **Pandas** — data cleaning and manipulation
- **NumPy / SciPy** — statistical computations
- **Matplotlib / Seaborn** — data visualisation
- **Scikit-learn** — KMeans clustering, Linear Regression, model evaluation

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/AjayiIsrael/Climate-Crop-Clustering-Fitting.git
   cd Climate-Crop-Clustering-Fitting
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the analysis**
   ```bash
   python clustering_and_fitting.py
   ```

This will generate the following output files:
- `relational_plot.png`
- `categorical_plot.png`
- `statistical_plot.png`
- `elbow_plot.png`
- `clustering.png`
- `fitting.png`

---

## 👤 Author

**Israel Ajayi**  

