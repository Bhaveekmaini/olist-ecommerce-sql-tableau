# olist-ecommerce-sql-tableau
SQL and Tableau analysis of 99k Brazilian e-commerce orders
# Olist E-commerce: Sales and Delivery Analysis (SQL + Tableau)

**Live dashboard:** [https://public.tableau.com/app/profile/bhaveek.maini6958/viz/OlistE-commerceSalesandDeliveryAnalysis/OlistE-commerceSalesandDeliveryAnalysis](https://public.tableau.com/app/profile/bhaveek.maini6958/viz/OlistE-commerceSalesandDeliveryAnalysis/OlistE-commerceSalesandDeliveryAnalysis?publish=yes)

![Dashboard](dashboard.png)

## Business question
Where does the business make its money, and does late delivery hurt customer satisfaction?

## Data
Olist Brazilian e-commerce dataset (Kaggle, `olistbr/brazilian-ecommerce`): about 99,000 orders from 2016 to 2018. Revenue is in Brazilian reais (R$).
Seven tables were loaded into SQLite: orders, order items, customers, payments, reviews, products and the category translation table.

## Tools
- SQLite (DB Browser for SQLite): data cleaning and analysis
- SQL: joins, aggregations, CASE WHEN, CTEs, window functions (LAG, RANK, NTILE)
- Tableau Public: KPI tiles, six charts and the final dashboard

## Headline numbers
Canceled and unavailable orders are excluded.

| KPI | Value |
|---|---|
| Revenue | R$13,494,401 |
| Orders | 98,199 |
| Average order value | about R$137 |
| Average delivery time | 12.6 days |
| Average review score | 4.09 / 5 |
| Orders delivered late | 6.8% |

## Key findings
1. **Strong growth.** Revenue peaked in Nov 2017 (R$1.0M, Black Friday period). January to August 2018 (R$7.34M) already beat all of 2017 (R$6.11M).
2. **Concentrated geography.** Sao Paulo state brings in 38% of revenue. SP, RJ and MG together bring in about 63%.
3. **Late delivery hurts reviews.** Late orders average 2.27 stars, against 4.29 for on-time orders.
4. **Delivery performance differs by state.** Late rates are highest in AL (21.4%) and MA (17.4%). RJ has a 12.1% late rate, double RS (6.1%), at a similar delivery speed.
5. **Retention is weak.** 97% of customers bought only once. The top 25% of customers generate 62.6% of revenue.

## Recommendations
- Fix delivery reliability in the worst states before spending more on acquisition.
- Test repeat-purchase campaigns, since only 3% of customers come back.

## Limitations
- The first and last months of the data are partial, so growth at the edges is unreliable.
- Late delivery is associated with low scores. This analysis does not prove it causes them.
- Some states (RR, AP, AM, AC) have very few orders, so their rates are unstable.
- Revenue is item price only, in R$, and does not include freight.
- Sellers and geolocation tables were not used.

## Files
- `sql/`: all queries (revenue, delivery and reviews, customers)
- `dashboard.png`: screenshot of the final dashboard

## Author
Bhaveek Maini, MSc Business Analytics, University of Birmingham
