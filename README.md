# Sales & Shipment Performance Executive Dashboard

**Power BI · Power Query · DAX · PowerPoint UI Design**

An interactive Power BI dashboard built on the Awesome Chocolates dataset to monitor core sales and logistics KPIs, compare Current Year vs. Last Year (CY vs. LY) trends, and evaluate product, regional, and salesperson profitability.

## Dashboard Preview
![Sales and Shipment Performance Dashboard](Sales_Shipment_Dashboard.png%20%282%29.png)

## Key Business Insights

- **Overall Performance:** Generated **$139M** in total sales across **25K** shipments (**9M** boxes), delivering **$79.8M** in profit at a **57.41%** overall profit margin (`Jan 2023 – Mar 2025`).
- **Regional Concentration:** **India** leads geographic revenue at **28.52%**, followed by **New Zealand (21.26%)** and **Australia (21.11%)**—together accounting for **70.89%** of total company sales.
- **Product & Margin Drivers:** **Organic Choco Syrup** leads company-wide revenue (**$11.7M**), while within the top-six salespersons' portfolio, **Peanut Butter Cubes** achieves the highest profit margin (**90.25%**) and **Baker's Choco Chips** is flagged as a loss-making SKU (**-2.41%**).
- **Salesperson Leaderboard:** **Ponnan** leads top-performing reps with **$11.5M** in sales (**707.7K** boxes) and the highest profit margin (**58.78%**) among the top six.

## Business KPIs

The header banner tracks five core metrics with an interactive date-range slicer:

- **Total Amount:** Overall sales revenue (`$139M`)
- **Total Boxes:** Total unit volume shipped (`9M`)
- **Shipment Count:** Total completed shipments (`25K`)
- **Total Profit:** Net profit generated (`$79.8M`)
- **Profit %:** Overall profit margin (`57.41%`)

## Dashboard Breakdown

1. **Sales & Volume Trends (CY vs. LY):** Line charts tracking monthly sales amount and box volume against prior-year benchmarks.
2. **Shipment Volume Distribution:** Histogram illustrating order-size frequency across shipment tiers.
3. **Geographic Contribution:** Donut chart breaking down total revenue share across six international markets.
4. **Top 6 Products:** Horizontal bar chart ranking highest-grossing products across the full dataset.
5. **Top 6 Salespersons & Product Profitability:** Ranked rep leaderboard with KPI status indicators paired with a conditional-formatted product table (`Products — Top 6 Salespersons`) highlighting high-margin and negative-margin items.

## Tools & Technical Implementation

| Tool / Technology | Application |
|---|---|
| **Power BI Desktop** | Interactive dashboard development, slicers, and conditional formatting |
| **Power Query** | Data cleaning, shaping, and ETL transformations |
| **DAX** | Calculated measures for profit margin, CY vs. LY comparisons, and KPI tracking |
| **Data Modeling** | Star-schema table relationships across sales, products, geography, and reps |
| **Microsoft PowerPoint** | Custom layered header and container UI background design |

## Repository Structure

- `Sales_Shipment_Performance_Dashboard.pbix` — Complete Power BI report file
- `sales-shipment-dashboard.png` — High-resolution dashboard preview
- `README.md` — Project overview and key findings
