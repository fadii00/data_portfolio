# What's driving Malaysian inflation, and where?

**Project 4 · Consumer Market / Economy** | Excel (PivotTables), Python (pandas), Tableau

📊 **[Interactive Tableau dashboard](https://public.tableau.com/app/profile/farhadi.firdaus/viz/WhatsDrivingMalaysianInflation/Inflation)**

Uses DOSM's official monthly CPI data for Malaysia and all 16 states to find which spending categories push inflation up, whether the 2026 fuel price shock (see [Project 1](../01_fuel_prices/)) reached consumer prices, and how inflation differs by state.

![Inflation overview](figures/inflation_overview.png)

## Key findings

*Data up to October 2026.*

1. **Transport is now the main driver.** In October 2026, Transport inflation was 4.2%, more than double the overall rate of 1.9%. That's small compared with fuel prices nearly doubling in 2026, probably because most households pay the subsidised BUDI95 price (RM1.99/L), which hasn't changed.
2. **The fuel shock hasn't spread to other prices yet.** Food inflation stayed around 1.5–2% through 2026, unlike 2022 when it reached about 7%. The big Transport swings in 2020–21 (−21% to +27%) were mostly a base effect: fuel prices crashed during COVID, so the following year looked much higher by comparison.
3. **Sarawak has the lowest inflation in Malaysia.** Its overall rate was 0.6%, against 2.1% in Selangor and 1.8% in KL. After the East Malaysia diesel subsidy ended in July 2026, Sabah had the highest Transport inflation (6.7%), but Sarawak's was only 3.7%, so the diesel change explains only part of the picture.

## Data

| Dataset | Source |
|---|---|
| Monthly CPI inflation by division, Malaysia | [DOSM via OpenDOSM](https://open.dosm.gov.my/data-catalogue/cpi_headline_inflation) |
| Monthly CPI inflation by state & division | [DOSM via OpenDOSM](https://open.dosm.gov.my/data-catalogue/cpi_state_inflation) |
| MCOICOP category names | [DOSM via OpenDOSM](https://open.dosm.gov.my/data-catalogue/mcoicop) |

## Method

1. **Python** (`04_cpi_inflation.ipynb`): download the data, combine national and state tables, add category names, run quality checks (duplicates, missing values), and save a tidy table from January 2019 onwards (22,372 rows).
2. **Excel** (`cpi_analysis.xlsx`): three PivotTables with charts:
   - `1 Categories`: inflation by category in the latest month
   - `2 Trend`: Transport, Food, Housing and Overall since 2019
   - `3 States`: Overall and Transport inflation by state
3. **Tableau:** a dashboard with a state map (choose any category), a category ranking and a trend chart.

Inflation (YoY) is the % change in prices compared with the same month a year earlier:

$$
\text{Inflation YoY (\%)} = \frac{\text{CPI}_{\text{this month}} - \text{CPI}_{\text{same month last year}}}{\text{CPI}_{\text{same month last year}}} \times 100
$$

## Limitations

- **Unweighted averages are not CPI.** Averaging categories gives a different number from the official Overall rate, because each category has a different weight in household spending. This project uses DOSM's Overall figure where a total is needed.
- **The BUDI95 explanation is an interpretation**, not tested here. It would need a breakdown of fuel prices within the Transport category.
- **State results depend on local spending patterns**, which this data doesn't show.

## Files

```
04_cpi_inflation/
├── 04_cpi_inflation.ipynb      data download, cleaning and checks
├── cpi_analysis.xlsx           PivotTables and charts
├── figures/                    chart for this README
└── data/
    ├── *.csv                   raw DOSM files
    └── clean/                  tidy tables for Excel and Tableau
```
