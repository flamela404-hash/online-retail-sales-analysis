# online-retail-sales-analysis

# GOAL 
- find  which product and which country generate the most revenue for the company using 525k+ transactions from the UCI Online Retail II dataset

# Tools used in this project 
- **excel power pivot ( data model )** handling over 500k rows efficiently
- **pivot tables/charts** aggregation and visualization
- **Power Bi** - dashboards and trends

# Data Cleaning Process
- Filtered out canceled orders (`Quantity <= 0`)
- removed negative prices/zeros(`Price <= 0`)
- excluded non-product entries (`POST`, `M`, `D`, `BANK CHARGES`, `Manual`, `DOTCOM POSTAGE`, etc.)
- removed missing customer IDs(`CustomerID IS NULL`)
- added new column `'total_sales' = Quantity * Price`
# Results

| Metric | Result |
|---|---|
| **Top country** | **United Kingdom** - £8,496,532 (85% of revenue) |
| **Top Product** | **REGENCY CAKESTAND 3 TIER** — £170,078.51 |

![Top 5 countries by revenue](top5_countries.png)

![Top 5 products by revenue](top5_products.png)

# Dashboard: for Top5 Countries and Products By revenue

![Dashboard for top 5 countries and products by revenue](Online_retail_dashboard.png)


# # Status : completed .
