#  Sales Prediction using Python
### CodeAlpha Data Science Internship — Task 4


##  Project Overview

This project predicts **product sales** based on advertising spend across three channels — **TV**, **Radio**, and **Newspaper**. It demonstrates regression modeling on a clean business dataset and delivers actionable marketing insights about which advertising channels drive the most revenue.


##  Dataset

- **Source:** [Kaggle — Advertising CSV by bumba5341](https://www.kaggle.com/datasets/bumba5341/advertisingcsv)
- **File:** `advertising.csv`
- **Rows:** 200
- **Features:** `TV`, `Radio`, `Newspaper` (advertising spend in thousands $)
- **Target:** `Sales` (product units sold in thousands)
- **Missing Values:** None — completely clean dataset

### Dataset Statistics

| Feature | Mean | Min | Max |
|---|---|---|---|
| TV | 147.04 | 0.70 | 296.40 |
| Radio | 23.26 | 0.00 | 49.60 |
| Newspaper | 30.55 | 0.30 | 114.00 |
| **Sales** | **14.02** | **1.60** | **27.00** |


##  Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Plotting |
| Seaborn | Statistical visualizations |
| Scikit-learn | Model training and evaluation |


##  Project Workflow

1. **Data Loading** — Loaded `advertising.csv`, confirmed 200 rows, 4 columns, zero missing values
2. **EDA** — Scatter plots (TV, Radio, Newspaper vs Sales), correlation heatmap, pairplot
3. **Model Training** — 80/20 train-test split, trained 2 regression models
4. **Channel Impact Analysis** — Linear Regression coefficients to quantify each channel's effect on sales
5. **Evaluation** — Actual vs Predicted Sales scatter plot


##  Models Used & Results

| Model | R² Score | MAE |
|---|---|---|
| Linear Regression | 0.8994 | 1.4608 |
| **Random Forest** | **0.9813** | **0.6201** |

> Random Forest achieved an R² of **0.9813**, meaning the model explains **98.13%** of the variance in sales.


##  Advertising Channel Impact (Linear Regression Coefficients)

| Channel | Coefficient | Impact |
|---|---|---|
| **Radio** | **0.1892** | Highest ROI per dollar |
| TV | 0.0447 | Strong overall impact |
| Newspaper | 0.0028 | Minimal impact |


##  Business Insights

- **Radio** has the highest coefficient (0.189) — the most cost-efficient channel per dollar spent
- **TV** has the largest absolute spend and strong overall impact on total sales volume
- **Newspaper** advertising has a near-zero coefficient (0.003) — budget spent here has minimal effect on sales
- **Recommendation:** Reallocate newspaper advertising budget toward Radio and TV for maximum sales ROI
- The Random Forest model achieves R² = **0.9813**, making it highly reliable for sales forecasting


##  Visualizations

- Scatter plots: TV vs Sales, Radio vs Sales, Newspaper vs Sales
- Correlation heatmap across all 4 variables
- Pairplot across all features
- Advertising channel impact bar chart (Linear Regression coefficients)
- Actual vs Predicted Sales scatter plot (Random Forest)


##  Repository Structure

```
CodeAlpha_SalesPrediction/
├── sales_prediction.ipynb      # Main notebook with all code and outputs
├── advertising.csv             # Dataset
└── README.md                   # Project documentation
```


##  How to Run

1. Clone this repository
   ```bash
   git clone https://github.com/Saher427/CodeAlpha_SalesPrediction.git
   cd CodeAlpha_SalesPrediction
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open the notebook
   ```bash
   jupyter notebook sales_prediction.ipynb
   ```
   Or open directly in [Google Colab](https://colab.research.google.com/)


##  Internship

This project was completed as part of the **CodeAlpha Data Science Internship**.

- 🌐 Website: [www.codealpha.tech](https://www.codealpha.tech)
- 📧 Email: services@codealpha.tech