# online-retail-sales-analysis
# GOAL: find  which product and which country generate the most revenue for the companie using + 525k transictions from the UCI online retail-2-dataset
# Tools used in this project : *excel power query* -data cleaning , filtering 
- **excel power pivot ( data model )** handling over 500k rows efficiently
- **pivot tables/charts** agregation and visualatation
- **tableau** - dashboards ( In progress )
# Data Cleaning Process
- Filtered out canceled orders (`Quantity <= 0`)
- removed negativite prices/zeros(`Price <= 0`)
- excluded non-product entries (`POST`, `M`, `D`, `BANK CHARGES`, `Manual`, `DOTCOM POSTAGE`, etc.)
- removed missing costumer IDs(`CustomerID IS NULL`)
- added new column `'total_sales' = Quantity * Price`
# Results
| Metric | Result |
|---|---|
| **Top country** | **United Kingdom** - £8,496,532 (85% of revenue) |
| **Top Product** | **REGENCY CAKESTAND 3 TIER** — £170,078.51 |
# Status : in progress.
