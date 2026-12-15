# Amazon Sales Performance Dashboard (Power BI)

A Power BI project analysing 100,000 e-commerce orders (2020–2024): net revenue, lost revenue from cancellations and returns, year-over-year growth, and performance against a simulated target.

![Dashboard preview](docs/dashboard.png)

> Replace `docs/dashboard.png` with a screenshot of your report.

## Dataset

- **Source:** [Amazon Sales Data Set on Kaggle](PASTE_YOUR_KAGGLE_LINK_HERE)
- **License:** [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/)
- **Size:** 100,000 orders, 20 columns, from 2020-01-01 to 2024-12-29
- **Note:** the data is synthetic. Products are linked to every category and states to several countries, so category and geography insights are illustrative only.

The raw file is **not included** in this repository. Download it from the Kaggle link above and place it in the `data/` folder (see [How to open](#how-to-open-the-project)).

## Data model

Star schema built in Power Query:

| Table | Role | Key |
|---|---|---|
| `sales` | Fact table, one row per order | `OrderID` |
| `calendar` | Date dimension (marked as date table) | `date` |
| `products` | Product, brand and category | `ProductID` |
| `clients` | Customer, city, state and country | `CustomerID` |
| `sellers` | Seller dimension | `SellerID` |

All relationships are one-to-many, from each dimension to `sales`.

## Key measures (DAX)

| Measure | Definition |
|---|---|
| Gross Revenue | Sum of `TotalAmount` for all orders |
| Net Revenue | Gross revenue of Delivered and Shipped orders |
| Lost Revenue | Revenue of Cancelled and Returned orders |
| Loss Rate % | Lost Revenue / Gross Revenue |
| Net Revenue PY | Net Revenue for the same period last year |
| YoY Growth % | Growth of Net Revenue versus last year |
| Target | Net Revenue PY × 1.08 (simulated target) |
| Variance vs Target | Net Revenue − Target |
| Net Revenue YTD | Year-to-date Net Revenue |

The target is **simulated** (previous year + 8%) because the dataset contains no budget. Targets are only meaningful for 2021–2024.

## How to open the project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone this repository:
   ```
   git clone https://github.com/ahmerrami/amazone.git
   ```
3. Download the dataset from Kaggle and save it as `data/Amazon Sales Data Set.xlsx`.
4. Open `sales.pbip` in Power BI Desktop.
5. If prompted, update the `DataFolder` parameter in Power Query to your local `data/` path, then refresh.

## Repository structure

```
├── sales.pbip              # Power BI project file
├── sales.Report/           # Report definition
├── sales.SemanticModel/    # Data model and measures
├── dates.xlsx              # Date reference table
├── data/                   # Place the Kaggle file here (not tracked)
└── docs/                   # Screenshots
```

## Skills demonstrated

- Data modelling (star schema, date table)
- Power Query transformations
- DAX: time intelligence, variance analysis, conditional aggregation
- Dashboard design for financial reporting

## Author

**Ahmed Errami**: Power BI developer
[GitHub](https://github.com/ahmerrami)
