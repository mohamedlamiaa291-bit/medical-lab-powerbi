# Medical Lab Performance Dashboard (Power BI)
> **Note:** This project uses a synthetic dataset (generated with Gemini) for portfolio practice. Turnaround (TAT) hours are pre-calculated in the source data, so there is no real start/end timestamp behind them. Findings are illustrative, not insights from a real lab.

An interactive Power BI dashboard for a medical laboratory network. It tracks **revenue and discounts by branch and month**, and monitors **turnaround-time (SLA) delays and their effect on patient ratings**.

![Cover](screenshots/cover.png)

## Key results

| KPI | Value |
|---|---|
| Net Revenue | 908.08K EGP |
| Total Orders | 3,000 |
| Discount Rate | 6.93% |
| Unique Patients | 1,292 |
| Delay Rate | 34.4% |
| Avg rating: on time vs delayed | 4.77 vs 2.90 |

**Insights (illustrative, from synthetic data)**
- Home visits are delayed **67.59%** of the time vs **28.77%** for walk-ins.
- Delayed orders are rated **2.90** on average vs **4.77** for on-time orders.
- El Sheikh Zayed is the largest branch (316.1K EGP, 34.8% of revenue).
- Ismailia Main has the highest discount rate (7.64%).

## Dashboard preview

**Executive Summary**

![Executive Summary](screenshots/executive_summary.png)

**Operations & SLA**

![Operations & SLA](screenshots/operations_sla.png)

**Reference & Notes**

![Reference & Notes](screenshots/reference_notes.png)

## Report pages

1. **Cover**
2. **Executive Summary** - KPI cards, branch table, branch slicer, revenue by month and by branch
3. **Operations & SLA** - delay rates (overall, home visit, walk-in), delay by branch and service type, rating on time vs delayed, dynamic insight card
4. **Reference & Notes** - KPI definitions, data scope, counting rules

## Data model

Star schema with one fact table, a custom date table and a measures table.

- `Orders` - fact table (3,000 rows)
- `Date` - calculated table (`CALENDAR` over the order dates), related to `Orders[Order_Date]` (Many-to-One)
- `_Measures` - 11 DAX measures

Auto date/time is turned off; `Date[Month]` is sorted by `Date[Month No]`.

## Repository structure

```
.
|-- powerbi/
|   `-- medical_lab_orders.pbix      # the dashboard (open in Power BI Desktop)
|-- dax/
|   |-- measures.dax                 # all measures
|   `-- date_table.dax               # calculated date table
|-- data/
|   |-- data_dictionary.md           # column descriptions
|   `-- orders_sample.csv            # first 50 rows (full data is inside the .pbix)
|-- docs/
|   `-- Project_Documentation.pdf    # full write-up: steps, model, DAX, findings
`-- screenshots/
    |-- cover.png
    |-- executive_summary.png
    |-- operations_sla.png
    `-- reference_notes.png
```

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `powerbi/medical_lab_orders.pbix`.

## Data

Synthetic training data generated with Gemini: 3,000 orders, 4 branches (Ismailia - El
