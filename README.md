# Task 03 - AirLoop Customer Churn Dashboard

Open index.html in a browser. Use the filters on the left (contract, tenure, payment method).
Data used: airloop_customers_clean.csv (from Task 02, 3,000 customers).

KPIs
- Churn rate = customers who left / total customers
- Retention rate = 1 - churn rate
- Revenue at risk = total monthly charges of customers who left (Rs per month)
- Tenure = average months as a customer (groups: 0-6, 7-12, 13-24, 25+)

Results (all customers)
- Churn 28.8% (864 of 3,000), retention 71.2%
- Revenue at risk Rs 7,21,383 per month
- Month-to-month contracts churn 37.4%, two year contracts 14.0%
- First 6 months churn 48.8%
- Cash payers 40.1%
- 3 or more outages: 43.3%
- Price and competitor offers are over half of the reasons for leaving

Notes
Blank payment method and tenure are shown as "Not recorded". 13 customers whose churn flag does not match the churn date were left as they are.
