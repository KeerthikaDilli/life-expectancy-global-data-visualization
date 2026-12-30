# life-expectancy-global-data-visualization
Analysis and visualization of global life expectancy data using Power Query and Excel.
# Life Expectancy at Birth — Global Data Visualization

## Project Overview

This project explores historical and projected **life expectancy at birth across countries** using real-world data from [Gapminder](https://www.gapminder.org/data/). The Excel workbook demonstrates how raw data can be transformed, organized into helper tables, and visualized to make long-term global health trends easy to understand.

The analysis covers **194 countries and territories**, with observations from **1800 to 2100**. The workbook includes historical estimates and projected values, and compares country-level averages across 50-year period groups.

## Chart Preview

### Global Life Expectancy by Country

![Global Life Expectancy by Country](images/global-life-expectancy-map.png)

### Top 10 Countries by Mortality Rate

![Top 10 Countries by Mortality Rate](images/top-10-mortality-rate.png)

### Life Expectancy Comparison Across Countries

![Life Expectancy Comparison across Countries from 1950-2000 and 2000-2050](images/life-expectancy-comparison.png)

## Key Features

- Global life expectancy data for 194 countries and territories
- Annual observations covering 1800–2100
- Power Query-based data preparation and transformation
- Helper tables for period summaries and comparison views
- Country-level filtering and year-group selection
- Line, bar, and scatter visualizations
- Pivot tables and chart-ready summary tables
- Descriptions included on each analytical sheet

## Tools and Techniques

- Microsoft Excel
- Power Query
- Excel Tables
- PivotTables
- Pivot Charts
- Helper tables
- Grouped averages
- Calculated formulas
- Data filtering
- Data visualization

## Data Source

The source dataset is the **Life Expectancy** data published by **Gapminder**.

- Organization: Gapminder Foundation
- Data page: [Gapminder data](https://www.gapminder.org/data/)
- Original indicator: Life expectancy at birth
- Coverage: 194 countries and territories
- Time range: 1800–2100
- Format: Country-by-year table

Gapminder's life expectancy dataset combines historical estimates and projections. The workbook should be used for exploration and visualization rather than as a substitute for detailed demographic analysis.

## Data Preparation Process

### 1. Imported the Source Data

The country-level life expectancy table was loaded into Excel as the source for the visualization.

### 2. Preserved the Raw Data

The `lex` sheet retains the original wide-format structure:

- Each row represents a country or territory
- Each column represents a year
- Each value represents life expectancy at birth
- Country codes and country names are included as identifiers

### 3. Transformed the Data with Power Query

The Power Query workflow converts the source table into an analysis-ready structure. The transformation process included:

- Removing unnecessary formatting
- Handling missing or blank values
- Standardizing country and year fields
- Restructuring year columns into country-year observations
- Creating period groups
- Preparing helper fields for aggregation

### 4. Created Year-Group Helper Tables

Years were grouped into 50-year ranges to make long-term patterns easier to compare:

- 1800–1850
- 1850–1900
- 1900–1950
- 1950–2000
- 2000–2050
- 2050–2100
- 2100–2150

> The source includes annual values through 2100, while the final period group covers 2100 only.

### 5. Calculated Period Averages

Helper tables calculate the average life expectancy for each country within every year group. These summaries provide cleaner inputs for the bar chart, line chart, and comparison views.

### 6. Built Interactive and Analytical Views

Pivot tables and helper tables support country and year-group selection. The workbook uses formulas and chart-linked data ranges to display the selected measure dynamically.

### 7. Designed the Visualizations

The workbook uses multiple chart types to answer different questions:

- **Line chart:** visualizes life expectancy trends over time
- **Bar chart:** identifies countries with the highest averages in a selected period
- **Scatter chart:** compares life expectancy across periods or countries

## Workbook Structure

| Sheet | Purpose |
|---|---|
| `lex` | Raw wide-format Gapminder life expectancy dataset |
| `Data Transformation(PowerQuery ` | Power Query output and period-averaging helper table |
| `Expected Global Mortality Rate` | Country-level summary for a selected year group |
| `Top 10 countries(MortalityRate)` | Top-country ranking for a selected period |
| `Sheet6` | Pivot-table-style matrix of country averages by period |
| `Life Expectency Comaprision` | Country comparison across 1950–2000 and 2000–2050 |
| `Mortality Rate (2000-2050)` | Dynamic year-group selection and country summary view |

## Analytical Questions

This project helps answer questions such as:

- How has life expectancy changed over time across countries?
- Which countries have the highest average life expectancy in each period?
- How much did life expectancy improve between 1950–2000 and 2000–2050?
- How has the global range of life expectancy changed over centuries?
- Which countries experienced unusually low or high averages in a given period?

## 
## Insights

The visualizations highlight the broad long-term improvement in life expectancy, but also make differences between countries and time periods visible. Period averages make it easier to compare regions and individual countries without focusing on short-term fluctuations.

## Limitations

- The dataset includes both historical estimates and future projections.
- Values vary in certainty because demographic information is more complete for recent periods.
- A country-year average may be affected by missing observations.
- Period averages summarize the range and may hide short-term increases or decreases.
- This workbook is designed for visualization and portfolio demonstration, not statistical forecasting.

## Repository File Structure

```text
.
├── Data Visualization of Life Expectancy at childbirth over years.xlsx
├── README.md
└── images/
    ├── global-life-expectancy-map.png
    ├── life-expectancy-comparison.png
    └── top-10-mortality-rate.png
```

## Future Improvements

- Add an executive dashboard view
- Improve sheet and table naming consistency
- Add dynamic country search
- Add a KPI section with maximum, minimum, and average values
- Add a choropleth map
- Include data-quality checks
- Add explicit data refresh documentation
- Add screenshots for each analytical view

## Author

Created as a Microsoft Excel data visualization portfolio project using Gapminder life expectancy data.

                                                                                                                         -Keerthika Dilli

