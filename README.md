# Jesse Coggins

I’m a data professional with an M.S. in Data Analytics. I work with data at every stage, from raw sources to databases, queries, and visualizations.

These ten projects grew out of my WGU coursework. The case studies pair results with the decisions they could inform, from planning a retention test to checking how many loans would need review.

**Gadsden, Alabama · Open to Remote**

[Explore the portfolio case studies](https://jessecoggins.github.io/)

## Featured projects

### Customer churn · Where should a retention team test an offer?

In a telecom dataset, 37.3% of month-to-month customers churned, compared with 12.7% of customers on two-year contracts. The Tableau workbook breaks down churn by state and contract. A retention team could test an offer with randomly selected monthly customers and compare churn with a holdout group. [Earlier Tableau Public view](https://public.tableau.com/app/profile/jesse.coggins6637/viz/ChurnRateDashboard_17756852469330/CustomerChurnDashboardKeyTrendsbyIncomeRegionContractPayment) · [Updated workbook and walkthrough](https://github.com/JesseCoggins/customer-churn-dashboard)

### Loan default · What does a risk flag mean for an underwriter?

At its default setting, the Random Forest flagged 1,380 of 18,218 test records. Of those, 787 carried the default label and 593 did not. Another 2,186 positive labels didn’t pass the model’s 50% cutoff, so it missed them. The workbook does not specify a repayment event or follow-up period, so the counts illustrate review volume. [Project](https://github.com/JesseCoggins/loan-default-risk-capstone) · [Stakeholder presentation](https://github.com/JesseCoggins/loan-default-risk-capstone/blob/main/docs/loan-default-presentation.pdf)

### Flight delays · How precise is an estimate for schedule planning?

The API estimates average departure delay from Atlanta by destination and scheduled times. Across 1,415 test groups, the model’s root mean squared error was 8.92 minutes. Simply predicting zero delay did better at 7.35 minutes because the test week ran slightly early, while the training weeks averaged about 4.7 minutes late. The analysis excludes delays of an hour or more. [Flight-delay pipeline](https://github.com/JesseCoggins/flight-delay-mlops)

### Hospital readmission · What can the records show for discharge planning?

The Random Forest classified 97.9% of the test records correctly, but it used the completed length of stay. That one measurement ranked patients about as well as the full model. Removing it dropped ROC-AUC from 0.999 to 0.492, about the same as guessing. The result has little use at admission. [Hospital readmission analysis](https://github.com/JesseCoggins/hospital-readmission-ml)

## More coursework

| Project | What the results show |
|---|---|
| [Cargo network optimization](https://github.com/JesseCoggins/cargo-network-optimization) | Across 65 destinations, the minimum monthly cost falls from 200,863.75 to 199,476.25 cost units if four additional direct routes are eligible. |
| [EcoMart database design](https://github.com/JesseCoggins/ecomart-relational-nosql-database-design) | Separate revenue and profit reports cover 100,000 sales records. Both the PostgreSQL and MongoDB loaders reject repeat imports. |
| [Hospital revenue forecasting](https://github.com/JesseCoggins/revenue-forecasting-arima) | ARIMA benefited from fresh observations for next-day forecasts. Holding the latest level flat gave lower overall error for 30-day totals across 117 overlapping windows. |
| [Statistical analysis and market basket](https://github.com/JesseCoggins/statistical-analysis-and-market-basket) | The featured bundle appeared in five baskets. The 182 rules tied for highest lift reflect just seven sets of orders. |
| [Seedling image classification](https://github.com/JesseCoggins/seedling-image-classifier) | The original model got 475 of 713 right, or 474 of 712 after excluding one photo also in training. After removing exact duplicates, two training settings gave 458 and 570 correct on the same 712 images. |
| [Movie-review sentiment](https://github.com/JesseCoggins/sentiment-analysis-bilstm) | The original model flagged 47 reviews as negative, including seven false alarms. The text cleaner treated “good” and “not good” alike. |

## Tools

Python · SQL · Tableau · pandas · scikit-learn · statsmodels · TensorFlow/Keras · PostgreSQL · MongoDB · PuLP · MLflow · DVC · FastAPI · Docker
