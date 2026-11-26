# NYC Housing Price Analysis

An Excel + Power BI project analyzing New York City residential home prices and sales from 2022 to Q3 2026, by quarter, borough, property type and neighborhood.

![Dashboard](images/dashboard.png)

## Business questions

1. How have NYC home prices changed since 2022, and are they still rising?
2. Is sales volume growing or shrinking?
3. Which boroughs are the most expensive, and which are growing fastest?
4. How do condos, co-ops and houses compare?
5. Which neighborhoods are the most expensive?

## Key insights

- **Prices are at a record high.** The citywide median sale price reached **$875K in Q3 2026**, up **4.2%** from a year earlier and about **12%** above Q3 2022 ($780K).
- **Fewer homes are selling.** Q3 2026 saw **10,111** sales, down **2.5%** year over year and about **28% below** the Q2 2022 peak of 14,056.
- **Cheaper boroughs are rising fastest.** The **Bronx (+10.7%)** and **Queens (+8.9%)** led price growth, while Brooklyn grew just 2.8%.
- **Manhattan is still the most expensive** at a **$1.2M** median and **$1,406 per sq ft**, more than three times the Bronx ($414).
- **Condos drove the gains.** The condo median rose **13.2%** to $1.2M, compared with +4.7% for co-ops and +3.8% for houses.
- **Prices are seasonal.** They usually peak in Q2–Q3 and dip in Q4.
- **Hudson Yards** is the city's most expensive neighborhood, at a $6.4M median (April 2026).

## Tools

| Tool | Used for |
|---|---|
| Excel | Data cleaning, formatting, structured tables |
| Power Query | Data types, sorting columns |
| Power BI | Data model, DAX measures, dashboard |
| DAX | KPIs, year-over-year change, fastest-growing borough, conditional formatting |

## Data

Source: [PropertyShark NYC market trends](https://www.propertyshark.com/mason/market-trends/NYC), read November 2026.

| Table | Description | Rows |
|---|---|---|
| `quarterly` | Citywide median price, price per sq ft and homes sold, 2022 Q1 – 2026 Q3 | 19 |
| `boroughs` | Each borough in 2026 Q3 with year-over-year changes | 5 |
| `property_types` | Condos, co-ops and houses in 2026 Q3 | 3 |
| `monthly_2026` | Citywide median by month, Jan – Oct 2026 | 10 |
| `neighborhoods` | Top 5 most expensive neighborhoods, April 2026 | 5 |

The cleaned workbook is in [`data/nyc_housing.xlsx`](data/nyc_housing.xlsx), and the original CSVs are in [`data/raw`](data/raw).

**Data notes**
- Median sale price covers all recorded residential sales (condos, co-ops, and 1–3 family houses).
- Borough figures come from separate borough reports, so their sales counts add up to less than the citywide total.
- The neighborhood ranking is a single-month snapshot (April 2026).

## Process

1. **Clean (Excel):** converted each CSV into a named Excel table, set the data types (dates, currency, percentages), and added `year` and `quarter` columns.
2. **Load (Power BI):** imported all five tables, checked types in Power Query, and sorted text columns by their date columns so that charts show in time order.
3. **Model (DAX):** wrote measures for the latest-quarter KPIs, year-over-year change, the fastest-growing borough and highlight colors. See [`dax/measures.dax`](dax/measures.dax).
4. **Visualize (Power BI):** built KPI cards, trend lines, bar charts, a borough scorecard and a borough slicer.

## Dashboard features

- KPI cards: median sale price, price per sq ft, homes sold, fastest-growing borough
- A dynamic summary sentence built with DAX
- Price trend by month and homes sold by quarter
- Median price by borough and by property type
- A borough scorecard with year-over-year changes
- The most expensive neighborhoods

## Repository structure

```
nyc-housing-price-analysis/
├── README.md
├── data/
│   ├── nyc_housing.xlsx      # cleaned workbook used by Power BI
│   └── raw/                  # original CSV files
├── dax/
│   └── measures.dax          # all DAX measures
├── images/
│   └── dashboard.png         # dashboard screenshot
└── powerbi/
    └── NYC_Housing_Price_Analysis.pbix
```

## How to open

1. Download or clone this repository.
2. Open `powerbi/NYC_Housing_Price_Analysis.pbix` in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free).
3. If prompted, point the data source to `data/nyc_housing.xlsx` (**Transform data → Data source settings → Change source**).
