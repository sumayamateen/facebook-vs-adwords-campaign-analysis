# Facebook vs AdWords Campaign Analysis: Where Should the Ad Budget Go?

**Excel · Tableau · Statistics** | 365 days of daily campaign data, 2023

![Clicks vs conversions](Campagin_Conversion_Comparsion.png)

## Business problem
A marketing team runs ads on Facebook and AdWords and needs to decide which platform deserves more of the budget.

## Key findings
| 2023 total | Facebook | AdWords |
|---|---:|---:|
| Ad spend | $32,040 | $49,306 |
| Clicks | 16,078 | 22,040 |
| Conversions | 4,286 | 2,183 |
| Conversion rate (conversions ÷ clicks) | 26.7% | 9.9% |
| Cost per conversion | $7.48 | $22.59 |

- **Facebook cost about one third as much per conversion**, with 35% less total spend.
- **Daily conversions averaged 11.74 vs 5.98**, 96% more. The difference is statistically significant (two-sample t-test, p < 0.001).
- **Clicks track conversions more closely on Facebook** (r = 0.87) than on AdWords (r = 0.45).

## Recommendations
1. Move part of the AdWords budget to Facebook in steps, and keep going only while cost per conversion holds.
2. Test AdWords targeting, ad copy and landing pages.
3. Track spend, conversion rate and cost per conversion for both platforms each week.

## Data
One row is one day, with views, clicks, conversions and cost for each platform.

## Method
Totals and rates are calculated from the daily values. The analysis uses descriptive statistics, correlation, a two-sample t-test and simple linear regression.

## Limitations
- This is observed data, not a controlled experiment.
- Past cost per conversion may not hold at a higher budget.
- Revenue per conversion is not given, so return on ad spend cannot be calculated.

## Tableau

## Tableau Regression Analysis

<img width="1161" height="469" alt="Facebook Regression Analysis" src="https://github.com/user-attachments/assets/b190d3bf-e415-4e8d-be5d-33ed02cfcacc" />

### Tableau Public Visualization

https://public.tableau.com/app/profile/sumaya.mateen/viz/Book1_17622622567270/RegressionModelFB

![Summary statistics](2_Digital_Marketing_Campaign_Report.pdf)


## Tableau

### **Tableau Regression Analysis**

<h3 align="center"><b>Facebook Regression Analysis</b></h3>

<img width="1161" height="469" alt="Facebook Regression Analysis" src="https://github.com/user-attachments/assets/b190d3bf-e415-4e8d-be5d-33ed02cfcacc" />

### Tableau Public Visualization

https://public.tableau.com/app/profile/sumaya.mateen/viz/Book1_17622622567270/RegressionModelFB

[Summary statistics](2_Digital_Marketing_Campaign_Report.pdf)
