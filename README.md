# Mutual Fund Data Analysis & Fund Scoring

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

Cleaning, exploring and scoring **814 Indian mutual funds** to build a ranked **Top 30** list, with an interactive Power BI dashboard on top.

## Key findings
- **Equity funds dominate AUM** at ₹13.37 lakh Cr, about ₹1.64 lakh Cr ahead of Debt.
- **Debt funds are cheapest** (avg expense ratio 0.36%) while **Equity is the most expensive** (1.06%). Fixed Maturity Plans have the lowest expense ratio of any sub-category (0.06%).
- **Return follows risk:** Equity averages a 29.7% 3-year return at risk level 5.9/6, versus 5.8% for Debt at 2.5/6.
- **The Top 30 is equity- and small-cap-heavy:** 25 of 30 are Equity funds, 26 are rated "Very High" risk, and Quant (7) and Sundaram (6) lead by fund house.
- **Weights matter a lot:** a risk-averse weighting keeps only 2 of the same 30 funds, so the "best" fund depends on the investor.

## Data-quality issues found
- Risk ratios (`sortino`, `alpha`, `sd`, `beta`, `sharpe`) stored missing values as the text `"-"`; converted to proper nulls.
- `returns_5yr` was 20.5% missing, so scoring uses 3-year returns; 21 funds with no 3-year return were dropped.
- **Suspicious placeholder value:** a 3-year return of exactly 32.4% appeared for 10 unrelated funds, and some funds younger than 3 years had 3-year returns. These 11 rows were excluded.
- One extreme outlier (Bank of India Credit Risk Fund, +130.8% in 1 year) was clipped to the 1st–99th percentile before scaling so it would not distort the scores.
- 505 of the 782 scored funds have `fund_age_yr = 10` while only 6 are older, which suggests most ages of 10+ are recorded as 10 in the source.

## Method
1. **Clean** – fix data types, handle missing values, flag and remove suspect rows
2. **Explore** – summary statistics, skewness, histograms, IQR outlier detection
3. **Normalise** – MinMaxScaler on returns, expense ratio, fund age and risk
4. **Score** – weighted score out of 100:

| Factor | Weight | Direction |
|---|---|---|
| 3-year return | 40% | higher is better |
| Expense ratio | 20% | lower is better |
| 1-year consistency | 15% | positive & higher is better |
| Risk level | 15% | lower is better |
| Fund age | 10% | closest to 6 years is best |

5. **Rank & export** – Top 30 funds to a formatted Excel sheet, cleaned data to CSV for Power BI
6. **Sensitivity check** – re-score with a risk-averse weighting to test how stable the ranking is

## Charts
| 3-year returns | Expense ratio |
|---|---|
| ![3-year returns](charts/hist_returns_3yr.png) | ![Expense ratio](charts/hist_expense_ratio.png) |
| **Risk level** | **Fund age** |
| ![Risk level](charts/hist_risk_level.png) | ![Fund age](charts/hist_fund_age_yr.png) |

![1-year return outliers](charts/box_returns_1yr.png)

## Project structure
```
mutual-fund-data-analysis/
├── comprehensive_mutual_funds_data.csv   # raw source dataset (814 funds)
├── mutual_fund_project.py                # full cleaning → scoring pipeline
├── output.txt                            # console output from the last run
├── data/cleaned_funds.csv                # cleaned + scored data (Power BI source)
├── output/top30_funds.xlsx               # ranked Top 30 funds
├── charts/                               # distribution & outlier plots
├── powerbi/ , *.pbix                     # Power BI dashboard
├── requirements.txt
└── README.md
```

## How to run
```bash
pip install -r requirements.txt
python mutual_fund_project.py
```
The script reads `comprehensive_mutual_funds_data.csv` from the project folder and writes `data/cleaned_funds.csv`, `output/top30_funds.xlsx` and the `charts/` folder. It can be run from any directory. All key numbers are printed to the terminal (see `output.txt`).

To explore the dashboard, open the `.pbix` file in Microsoft Power BI Desktop.

## Tools
Python · Pandas · NumPy · Matplotlib · scikit-learn · openpyxl · Power BI · Excel

> This project is for learning and portfolio purposes and is not investment advice.
