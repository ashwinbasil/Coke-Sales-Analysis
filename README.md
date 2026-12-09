# Coca-Cola Retail Sales Analysis

An Excel-based sales and profitability analysis of Coca-Cola beverage sales across retail partners in the United States during 2021. The workbook uses calculated fields, PivotTables, charts, and an executive dashboard to examine sales performance, operating profit, margins, retailer contribution, monthly trends, and regional brand performance.

## Project overview

| Metric | Result |
|---|---:|
| Records | 3,888 |
| Reporting period | 2 January 2021 to 25 December 2021 |
| Retailers | 4 |
| Regions | 5 |
| States | 50 |
| Cities | 52 |
| Beverage brands | 6 |
| Total sales | $8,684,027.50 |
| Units sold | 17,148,250 |
| Operating profit | $3,173,631.88 |
| Weighted operating margin | 36.55% |

*The figures above are calculated from the workbook's Data sheet. Currency is presented in the dataset's dollar-denominated units.*

## Business questions

This analysis is designed to investigate:

1. How much revenue, volume, and operating profit did the retailer network generate?
2. Which retail partners contribute the most to total sales and operating profit?
3. How does sales performance change throughout the year?
4. Which beverage brands generate the highest sales and operating margins?
5. How does brand profitability vary across geographic regions?

## Workbook structure

| Worksheet | Description |
|---|---|
| `Data` | Source records and calculated fields used in the analysis. |
| `Pivot Engine` | Five PivotTables containing overall KPIs, retailer performance, monthly performance, brand performance, and regional brand margins. |
| `Dashboard` | Executive dashboard with KPI headings, three charts, and a regional margin heatmap. |

## Data fields and calculations

The source data includes retailer details, invoice dates, geography, beverage brand, unit price, units sold, sales, and operating margin.

Calculated fields in the workbook include:

- **Rounded PpU:** Unit price rounded to two decimal places.
- **Total Sales:** Rounded unit price multiplied by units sold.
- **Operating Profit:** Total sales multiplied by the operating margin.
- **Round OM:** Operating margin rounded to two decimal places.
- **Month:** Numeric month extracted from the invoice date.
- **Month Name:** Three-letter month label extracted from the invoice date.

The overall weighted operating margin is calculated as:

\[
\text{Weighted Operating Margin} =
\frac{\sum \text{Operating Profit}}{\sum \text{Total Sales}}
\]

This is preferable to taking a simple average of row-level margins when comparing aggregated business performance.

## Key findings

- **Sodapop** is the largest retailer by sales, generating approximately $4.40 million, or 50.71% of total sales.
- **FizzySip** is the second-largest retailer, contributing approximately $2.58 million, or 29.76% of total sales.
- **Coca-Cola** has the highest total sales among the six beverage brands, at approximately $2.02 million.
- **Coca-Cola** also has the highest weighted operating margin among the brands, at approximately 39.35%.
- **Diet Coke** has the lowest weighted operating margin among the six brands, at approximately 33.37%.
- December records the highest monthly sales, at approximately $1.05 million. July is close behind, at approximately $1.04 million.

These findings describe the supplied dataset and should not be interpreted as statements about Coca-Cola's actual corporate or market-wide performance.

## Tools and techniques

- Microsoft Excel
- Excel Tables
- Calculated columns and formulas
- PivotTables
- Pivot-based charts
- Dashboard design
- KPI analysis
- Sales and profitability analysis
- Weighted margin analysis
- Regional and product segmentation

## How to use

1. Download the Excel workbook from this repository.
2. Open it in Microsoft Excel for the intended workbook experience.
3. Review the `Data` worksheet to understand the source records and calculated fields.
4. Explore the `Pivot Engine` worksheet to inspect the summary calculations.
5. Open the `Dashboard` worksheet to review the visual summaries.

For the most reliable experience, use desktop Microsoft Excel. PivotTable refresh, slicer behaviour, and some workbook features may not be fully supported by other spreadsheet applications.

## Data quality and interpretation notes

- The dataset contains 3,888 records and no blank values in the inspected columns.
- Two records have zero units sold and zero total sales. These records should be checked before using the dataset for operational conclusions.
- The workbook's weighted margin summaries reconcile with total operating profit divided by total sales.
- The dashboard currently has three charts, but some chart titles imply metrics that are not all plotted. The retailer chart does not currently plot margin, and the monthly chart plots sales without a margin series.
- The dashboard contains KPI headings, but the four KPI values are not visibly populated in the worksheet cells. These should be added before presenting the dashboard as a finished executive report.
- The workbook uses Excel PivotTables and includes slicer-related workbook metadata. Validate interactive controls and refresh behaviour in desktop Excel before publishing.

## Limitations

- The analysis covers one calendar year, so it does not establish multi-year growth or seasonality.
- The workbook does not establish causal drivers of sales or profitability.
- The dataset's provenance and whether it represents real, synthetic, or educational sample data are not documented in the workbook. Treat the results as analysis of the supplied dataset, not verified company disclosures.
- No statistical tests, forecasting, or predictive models are included.

## Suggested repository contents

```text
coca-cola-retail-sales-analysis/
├── README.md
└── Coke-Sales-Analysis.xlsx
```

## Disclaimer

This is an independent portfolio analysis of a supplied dataset. It is not affiliated with, endorsed by, or an official report from The Coca-Cola Company.
