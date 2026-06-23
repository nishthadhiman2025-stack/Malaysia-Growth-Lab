# Malaysia Growth Lab

## Overview

Malaysia Growth Lab is a quantitative economics and data science project that investigates the key drivers of Malaysia's economic growth between 1990 and 2024.

The project combines econometric techniques and machine learning methods to evaluate the relationship between GDP per capita growth and major macroeconomic indicators.

---

## Research Question

What factors have been most important in explaining Malaysia's GDP per capita growth over the last three decades?

---

## Data

Source: World Bank World Development Indicators (WDI)

Time Period: 1990–2024

Variables:

* GDP per Capita Growth
* GDP per Capita
* Gross Capital Formation (% GDP)
* Trade (% GDP)
* Foreign Direct Investment (% GDP)
* Inflation (GDP Deflator)
* Secondary School Enrollment (% Gross)
* Research & Development Expenditure (% GDP)
* Manufacturing Value Added (% GDP)

---

## Methodology

### Data Preparation

* Data collection from World Bank WDI
* Missing value audit
* Variable cleaning and transformation

### Exploratory Data Analysis

* Time-series visualization
* Distribution analysis
* Correlation analysis
* Structural break identification

### Econometric Analysis

* Ordinary Least Squares (OLS) Regression
* Variance Inflation Factor (VIF) Diagnostics
* Alternative Model Specifications

### Machine Learning Analysis

* Random Forest Regression
* Feature Importance Ranking

---

## Key Findings

### Econometric Results

* Foreign Direct Investment (FDI) was the only statistically significant predictor of GDP per capita growth.
* Trade and Manufacturing exhibited high multicollinearity and required model refinement.
* Final model explained approximately 43% of annual growth variation.

### Machine Learning Results

Feature Importance Ranking:

1. FDI
2. Investment
3. Inflation
4. Education
5. Manufacturing

### Main Insight

FDI consistently emerged as the strongest driver of Malaysia's economic growth across correlation analysis, econometric models, and machine learning models.

---

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels
* Scikit-learn
* VS Code

---

## Project Structure

Malaysia Growth Lab

* Data/
* Notebooks/
* Outputs/
* Dashboard/
* Report/
* README.md

---

## Author

Nishtha Dhiman
MA Economics
South Asian University
