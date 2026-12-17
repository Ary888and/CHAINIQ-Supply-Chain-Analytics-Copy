# CHAINIQ — Supply Chain & Inventory Optimization

An end-to-end portfolio project exploring inventory, replenishment, supplier performance and demand trends using Python, SQL/MySQL, Power BI and Excel.

## Dashboard previews

### Executive Overview
![CHAINIQ Executive Overview](<dashboard/images/Screenshot 2026-12-16 230238.png>)

### Inventory & Replenishment
![CHAINIQ Inventory and Replenishment](<dashboard/images/Screenshot 2026-12-16 230252.png>)

### Supplier & Demand Analytics
![CHAINIQ Supplier and Demand Analytics](<dashboard/images/Screenshot 2026-12-16 230315.png>)

## Project contents
- `dashboard/CHAINIQ_Three_Page_Dashboard.html` — interactive three-page dashboard (Plotly; internet required to load charts).
- `dashboard/images/` — dashboard preview screenshots.
- `analysis/` — exported business analysis tables.
- `powerbi/CHAINIQ_theme.json` — Power BI theme.
- `powerbi/CHAINIQ_measures.dax` — suggested DAX measures.
- `powerbi/supply_chain_data.csv` — source dataset used for the Power BI report (not yet uploaded; see note below).

## Dataset
The simulated dataset contains 91,250 daily records across 50 SKUs, 5 warehouses, 10 suppliers and 4 regions, covering 2024-01-01 to 2024-12-30.

Key results: 1,829,979 units sold; average supplier lead time 7.98 days; 4,787 daily records below reorder point (5.25%).

## Important interpretation notes
- This is simulated portfolio data, not real company data.
- `Stockout_Flag` is zero throughout the dataset; no observed stockout rate should be inferred.
- Below-reorder counts are daily records, not distinct SKU-warehouse pairs.
- Summed daily inventory value is not a point-in-time inventory balance.
- Promotion comparisons are observational, not causal.
- The native Power BI .pbix file is not included; it must be saved from Power BI Desktop.

## Open the dashboard
Open `dashboard/CHAINIQ_Three_Page_Dashboard.html` in Chrome or Edge. Internet access is required for Plotly charts.

## Power BI
Import the source CSV via Home → Get data → Text/CSV, then import the theme from View → Themes → Browse for themes. The DAX file contains measures to create in the model.
