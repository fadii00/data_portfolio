# How fast is ASEAN moving away from fossil fuels?

**Project 5 · Energy Transition** | SQL (DuckDB), Python, Tableau

📊 **[Interactive Tableau dashboard (2 pages)](https://public.tableau.com/app/profile/farhadi.firdaus/viz/ASEANEnergyTransition/Overview)**

Compares how the 11 ASEAN members generate electricity from 2000 to 2024: how much still comes from coal, gas and oil, how fast renewables are growing, and how carbon-intensive each country's power is.

## Key findings

*Electricity data, 2000–2024 (2024 is the latest year with all 11 countries).*

1. **Malaysia is ASEAN's biggest improver.** Renewables rose from 9.7% of electricity in 2014 to 20.4% in 2024 (+10.7 percentage points), the largest gain in ASEAN. Most of it is hydropower (17% of generation in 2024), much of it from large dams in Sarawak. Coal is still the biggest single source (43%).
2. **Falling shares hide rising fossil use.** ASEAN's fossil share of electricity fell from 80% to 74% between 2014 and 2024, but fossil generation still grew 45%, from 692 to 1,002 TWh, because demand grew faster than clean power.
3. **Some leaders went backwards.** Laos was almost 100% renewable until 2014 and is now 77%, after adding coal power. Cambodia (−25.5 pts) and Myanmar (−15.1 pts) also fell. Vietnam leads on new renewables: solar and wind are 12.7% of its electricity, about 3× the ASEAN average (4.4%).
4. **The gap between cleanest and dirtiest is almost 4×.** Brunei's electricity emits 892 g CO₂/kWh, against 232 g for Laos. Brunei and Timor-Leste still get almost all of their electricity from fossil fuels.

## Dashboard

**Page 1: Overview**
- **Country dropdown and Year slider** (Tableau parameters) control every chart
- **5 KPI cards** with change vs last year (▲/▼ coloured by whether the change is good or bad) and sparklines marking the selected year
- **Electricity mix** over time, switchable between TWh and % share
- **Renewables ranking** with the selected country highlighted against the ASEAN average
- **Fossil share map**
- **Key insights panel** written by calculated fields, e.g. *"Malaysia ranks 6 of 11 in ASEAN for renewables (20.4% vs ASEAN 25.9%)"*

**Page 2: Country Comparison:** a renewables heatmap (country × year), a transition status table (Leader / Improving / Lagging), carbon intensity vs ASEAN, and a scatter of electricity use vs renewables share.

## Data

| Dataset | Source |
|---|---|
| Electricity generation by source, carbon intensity, per-capita electricity | [Our World in Data energy dataset](https://github.com/owid/energy-data) (compiled from Ember and the Energy Institute) |

## Method (SQL in DuckDB)

1. **Filter** the 11 ASEAN members plus Ember's ASEAN total, 2000–2024, and rename "East Timor" to Timor-Leste.
2. **Window functions** (`LAG`, `RANK`) add last year's value, the value 10 years earlier, and each country's yearly rank, so the dashboard can show changes without complex Tableau formulas.
3. **`UNPIVOT`** turns nine generation columns (coal, gas, hydro, solar…) into a long table for the stacked area chart, with a check that shares add up to 100%.
4. **Status rule** for the comparison table:
   - **Leader:** renewables ≥ 40% of electricity
   - **Improving:** renewables share up ≥ 5 pts in 10 years
   - **Lagging:** everything else

Share of each source:

$$
\text{Share (\%)} = \frac{\text{Generation from source (TWh)}}{\text{Total generation (TWh)}} \times 100
$$

## Limitations

- **Electricity only.** Transport and industrial fuels aren't included.
- **Small grids swing a lot.** In Brunei, Laos, Cambodia and Timor-Leste, one new plant changes the shares sharply.
- **Electricity trade isn't shown.** Laos exports much of its hydropower to Thailand, so generation shares don't show where the electricity is used.
- **Hydropower depends on rainfall**, so year-to-year changes in renewables share can reflect weather rather than policy.

## Files

```
05_asean_energy/
├── 05_asean_energy.ipynb     SQL cleaning, window functions, unpivot, checks
└── data/
    ├── owid-energy-data.csv  raw OWID dataset (+ codebook)
    └── clean/                country_year, mix_long, status_2024 (feed the dashboard)
```
