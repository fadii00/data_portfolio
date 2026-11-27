# How closely do Malaysian pump prices follow global crude?

**Project 1 · Oil & Gas** | Python, DuckDB (SQL), pandas, matplotlib, Tableau

📊 **[Interactive Tableau dashboard](https://public.tableau.com/app/profile/farhadi.firdaus/viz/MalaysianFuelPricesvsGlobalCrude/FuelvsCrude)**

Malaysia has set pump prices weekly under the Automatic Pricing Mechanism (APM) since April 2017. This project compares 9 years of weekly RON95, RON97 and diesel prices with the Brent crude price, after converting crude into the same unit (RM per litre), to see which fuels follow the world market and which are held flat by subsidies.

![Pump prices vs Brent crude](figures/02_pump_vs_brent.png)

## Key findings

*Data up to 26 Nov 2026.*

1. **RON97 follows crude closely, and fast.** Its monthly price changes have a correlation of 0.78 with Brent (in RM). Most of the effect shows up in the same month (0.56 one month later, close to zero after two months).
2. **Subsidies cut RON95 and diesel off from crude for years.** RON95 stayed at RM2.05/L from 2021 until September 2025, and Peninsular diesel stayed at RM2.15/L until June 2024. RON95's price didn't change in 70 of the 115 months studied. Since BUDI95, the unsubsidised RON95 price floats (RM3.47/L in the latest week), while eligible drivers pay RM1.99/L.
3. **The 2026 crude spike hit diesel hardest.** Brent rose from USD71/bbl in February 2026 to USD120 in April. In the same period, Peninsular diesel more than doubled, from RM2.99 to RM6.72/L in eight weeks. East Malaysia diesel stayed at RM2.15/L until the end of June 2026, and has had the same price as Peninsular since July 2026.

![Diesel: Peninsular vs East Malaysia](figures/05_diesel_split.png)

## Data

| Dataset | Source | Frequency |
|---|---|---|
| Retail fuel prices | Ministry of Finance, via [OpenDOSM](https://open.dosm.gov.my/data-catalogue/fuelprice) | Weekly |
| Brent crude (USD/bbl) | [World Bank Pink Sheet](https://www.worldbank.org/en/research/commodity-markets) | Monthly |
| USD/MYR exchange rate | Bank Negara Malaysia, via [data.gov.my](https://data.gov.my/data-catalogue/exchangerates) | Monthly average |

## Method

1. **Load and check** the weekly fuel prices with SQL in DuckDB: duplicate weeks, missing values, and gaps in the weekly schedule.
2. **Average** the weekly prices into monthly ones, to match the Brent and exchange-rate data.
3. **Convert Brent into RM per litre** (1 barrel = 158.987 litres):

$$
\text{Brent (RM/L)} = \frac{\text{Brent (USD/bbl)} \times \text{exchange rate (RM per USD)}}{158.987}
$$

4. **Compare** each fuel with crude in three ways: the spread between them (pump price minus crude cost), the correlation of monthly % changes, and how many months a crude change takes to reach the pump.

## Charts

| | |
|---|---|
| ![](figures/01_weekly_prices.png) | ![](figures/03_spread.png) |
| ![](figures/04_lag.png) | ![](figures/06_ron95_tiers.png) |

## Limitations

- **Brent is a proxy.** The APM actually prices fuel from Singapore product prices (MOPS), not crude, so refining margins aren't captured.
- **Monthly averages** smooth out short weekly spikes.
- **Policy changes** (the RON95 cap, the 2024 diesel float, BUDI95, the 2026 East Malaysia diesel change) split the data into periods with different pricing rules, so one correlation over the whole period mixes them.
- Prices are nominal, not adjusted for inflation.

## How to run

```bash
pip install duckdb pandas matplotlib openpyxl
jupyter lab 01_fuel_prices.ipynb
```

The raw data is included in `data/`. Set `REFRESH = True` in the notebook to download the latest data. Clean tables for Tableau are saved in `data/clean/` (`tableau_*.csv` feed the [dashboard](https://public.tableau.com/app/profile/farhadi.firdaus/viz/MalaysianFuelPricesvsGlobalCrude/FuelvsCrude)).
