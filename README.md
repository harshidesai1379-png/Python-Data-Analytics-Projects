# Telecom Customer Churn Analysis (Python)

## Project overview
This project explores customer churn patterns in a sample telecom customer dataset using Python. The objective is to identify customer segments with comparatively higher churn and translate the observed patterns into practical retention actions.

## Business objective
- Measure the overall churn level.
- Compare churn across contract types, internet services, payment methods, support-ticket counts and cities.
- Compare tenure, monthly charges and support-ticket averages for churned and retained customers.
- Recommend areas for further investigation and customer-retention experiments.

## Tools and libraries
- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Files
- `Telecom_Customer_Churn_project.ipynb` — notebook containing data checks, cleaning, analysis, visualisations and conclusions.
- `telecom_customer_churn.csv` — source dataset.
- `requirements.txt` — Python dependencies.
- `Telecom_Customer_Churn_Executive_Report.pdf` — concise business-facing summary.

## Dataset
The dataset contains 100 customer records and 11 columns, including customer attributes, contract, internet service, payment method, monthly charges, support tickets and churn status.

## Methodology
1. Load the CSV and inspect the data structure and data types.
2. Check missing values, duplicate rows and unique customer IDs.
3. Create a cleaned copy of the dataset.
4. Impute missing city values with the mode and missing monthly charges with the median.
5. Calculate churn counts and rates across relevant customer segments.
6. Visualise segment-level patterns and summarise findings and recommendations.

## Key findings from this sample
- Overall churn: 28 of 100 customers (28.0%).
- Contract: month-to-month customers had the highest observed churn rate (38.3%); two-year customers had the lowest (13.3%).
- Internet service: fiber-optic customers had the highest observed churn rate (31.5%).
- Payment method: electronic-check users had the highest observed churn rate (33.3%); bank-transfer users had the lowest (20.7%).
- Support tickets: customers with three support tickets had an observed churn rate of 53.3%; those with four tickets had 38.1%.
- City: Bengaluru had the highest observed city churn rate (37.5%). Three missing city values were imputed with Pune, so city comparisons should be interpreted cautiously.
- Average support tickets were higher among churned customers (2.43) than retained customers (1.61). Average tenure was similar (37.32 vs 37.38 months).

## Recommendations
- Test renewal incentives or loyalty benefits for month-to-month customers.
- Investigate fiber-optic service quality, installation experience and technical complaints.
- Review billing friction and payment failures among electronic-check users.
- Prioritise follow-up for customers with repeated support tickets.
- Monitor churn by segment over time and evaluate retention initiatives.

## Limitations
This is a small sample of 100 records. The dataset does not include churn reasons, network-quality measures, competitor offers, acquisition channel, customer lifetime value or dates. The analysis identifies associations in this sample; it does not establish root causes or predict individual churn. City-level results are additionally affected by imputation of three missing city values.

## How to run
1. Keep the notebook and CSV in the same folder.
2. Ensure the CSV is named exactly `telecom_customer_churn.csv` because that is the filename referenced in the notebook.
3. Install dependencies: `pip install -r requirements.txt`
4. Open the notebook in Jupyter or VS Code and run the cells.

---
Created as a learning portfolio project. Findings should be treated as exploratory, not as causal conclusions.
