# Tesla Stock Price Analysis & Prediction (2010-2020)

## Overview
This project analyzes Tesla's historical stock data (2010–2020) using exploratory data analysis and machine learning models to help investors make better trading decisions. The analysis is divided into three main sections: Exploratory Data Analysis (EDA), Linear Regression modeling, and Logistic Regression classification.

## Dataset
- **Source:** [Tesla Stock Data (2010–2020) - Kaggle](https://www.kaggle.com/datasets/timoboz/tesla-stock-data-from-2010-to-2020)
- **File:** `tesla.csv`
- **Time Period:** 2010–2020
- **Records:** Daily stock trading data

### Dataset Features
- **Date:** Trading day
- **Open:** Price at market opening
- **High:** Highest price during the day
- **Low:** Lowest price during the day
- **Close:** Price at market closing
- **Adj Close:** Adjusted closing price
- **Volume:** Total number of shares traded

## Project Sections

### Section A: Exploratory Data Analysis (EDA)
**Objective:** Understand the data and identify patterns

#### Tasks Completed:
1. **Closing Price Trend:** Visualized the trend of closing prices over the years to identify long-term patterns
2. **Correlation Analysis:** Examined the correlation between Open, High, Low, and Close prices using a heatmap
3. **Trading Volume Analysis:** Identified days with highest and lowest trading volumes and discussed their significance for investors
4. **Price Distribution:** Plotted the distribution of closing prices using a histogram with KDE
5. **Data Quality:** Checked for missing values and anomalies (Result: No missing values found)

#### Key Findings:
- Clear upward trend in Tesla stock price over the decade
- Strong positive correlation between Open, High, Low, and Close prices
- Trading volume fluctuates significantly with market events
- Closing price distribution shows growth in price range over time

---

### Section B: Linear Regression Model
**Objective:** Build a predictive model for closing prices

#### Model Specification:
- **Features:** Open, High, Low, Volume
- **Target:** Close
- **Test Size:** 20% of data
- **Random State:** 42

#### Model Performance:
| Metric | Value |
|--------|-------|
| Mean Absolute Error (MAE) | $1.34 |
| Root Mean Squared Error (RMSE) | $2.09 |
| R-squared (R²) | 1.00 |

#### Feature Importance (Based on Coefficients):
| Feature | Coefficient | Interpretation |
|---------|-------------|-----------------|
| High | 0.92 | Most influential; 1-unit increase → 0.92-unit increase in Close |
| Low | 0.72 | 1-unit increase → 0.72-unit increase in Close |
| Open | -0.65 | Negative relationship in presence of other price features |
| Volume | -3.53e-08 | Negligible linear impact on closing price |

#### Key Insights:
- The model achieves **perfect R² score of 1.00**, explaining 100% of variance in closing prices
- **High** and **Low** prices are the strongest predictors of closing price
- **Volume** has virtually no linear relationship with closing price
- The very low prediction errors (MAE: $1.34) indicate excellent model fit
- **Note:** This perfect fit suggests high multicollinearity among price features (Open, High, Low are naturally correlated)

---

### Section C: Logistic Regression Model
**Objective:** Predict whether Tesla stock price will go up the next day

#### Model Setup:
- **Target Variable:** `Price_Up`
  - 1: Next day's Close > Today's Close
  - 0: Otherwise
- **Features:** Open, High, Low, Volume
- **Test Size:** 20% of data
- **Random State:** 42

#### Model Performance:
| Metric | Value |
|--------|-------|
| Accuracy | ~50% |
| Precision (Class 1) | Moderate |
| Recall (Class 1) | High |
| F1-Score (Class 0) | 0.00 |

#### Confusion Matrix Interpretation:
- **True Positives:** Correctly predicted price would go up
- **False Positives:** Incorrectly predicted price would go up (higher false positive rate)
- **False Negatives:** Incorrectly predicted price would not go up (minimal)
- **True Negatives:** Correctly predicted price would not go down

#### Key Findings:
- Accuracy of ~50% is **not much better than random guessing** for binary classification
- Model exhibits **bias toward predicting "price goes up"** for most cases
- Very low precision and F1-score for the "price does not go up" class (0.00)
- High recall for class 1 but at the cost of many false positives
- Current features have **limited discriminative power** for daily price direction 

---

## Key Visualizations

### 1. Closing Price Trend
- Shows Tesla stock evolution from 2010-2020
- Reveals significant growth especially post-2013
![Line Graph](output.png)

### 2. Correlation Heatmap
- Demonstrates strong correlations among price features (Open, High, Low, Close)
- All show values above 0.99
![Heatmap](coerr matrix.png)

### 3. Price Distribution
- Unimodal distribution with right skew
- Concentration of prices at lower values with tail extending to higher prices
![Price Distribution](histplot.png)

---
## How to Run

**Clone the Repository**  

   ```bash
   git clone https://github.com/emadadnan000/Tesla-Stock.git
   cd Tesla-Stock
   ```

--- 
## 👤 Author
- **Emad Adnan (SMIT Project)**
- 🌐 GitHub: [EmadAdnan](https://github.com/emadadnan000)
- 🔗LinkedIn:  [EmadAdnan](https://www.linkedin.com/in/emad-adnan/)
