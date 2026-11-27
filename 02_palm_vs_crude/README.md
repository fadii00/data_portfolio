# Palm oil vs crude oil: are they linked?

**Project 2 · Commodity Market** | Python (pandas, matplotlib)

Palm oil is Malaysia's biggest agricultural export, and it's used for food, biodiesel and oleochemicals. This project uses 26 years of monthly World Bank prices to test how closely palm oil follows crude oil, whether the link has changed, and how palm oil moves with competing vegetable oils.

![Palm oil vs Brent](figures/01_palm_vs_brent.png)

## Key findings

*Monthly data, January 2000 to October 2026.*

1. **The link with crude is real but moderate, and it only appeared after 2008.** Monthly price changes in palm oil and Brent had a correlation of −0.11 in 2000–2007, rising to 0.44 in 2008–2019 and 0.43 since 2020. Most of the effect happens in the same month, with no clear leader.
2. **In 2026, palm oil didn't follow crude.** Brent peaked 81% above its 2025 average (USD125/bbl in October 2026), but palm oil rose only 17% (peak USD1,181/t in April). In 2022 both spiked together: palm oil +57% (peak March 2022) and Brent +70% (peak June 2022). Palm oil is also less volatile: 21% a year on average, against 30% for Brent.
3. **Palm oil moves more with other vegetable oils than with crude.** Its monthly changes correlate 0.56–0.69 with other vegetable oils, but only 0.29 with Brent. Palm kernel oil and coconut oil, the lauric oils used in oleochemicals, move closely together (0.82). Palm oil is currently USD426/t cheaper than soybean oil, about 3 times its average discount since 2000 (USD135/t).

![Rolling correlation](figures/02_rolling_corr.png)

## Data

| Dataset | Source | Frequency |
|---|---|---|
| Brent crude (USD/bbl); palm, palm kernel, coconut, soybean, rapeseed and sunflower oil (USD/t) | [World Bank Pink Sheet](https://www.worldbank.org/en/research/commodity-markets) | Monthly |

## Method

1. **Load** the Pink Sheet and check the data. Rapeseed and sunflower oil start in 2002, with a few missing months.
2. **Index** prices to their 2015 average = 100 to compare series with different units on one chart.
3. **Correlate monthly % changes**, not price levels, because trending series can look linked when they aren't:

$$
\text{Monthly change (\%)} = \frac{P_{t} - P_{t-1}}{P_{t-1}} \times 100
$$

4. **Test how the link changes over time** with a 36-month rolling correlation and correlations by period.
5. **Lag analysis:** correlate palm oil's change with Brent's change 6 months before to 6 months after.
6. **Volatility:** the standard deviation of monthly changes over 12 months, annualised:

$$
\text{Volatility (\%)} = \sigma_{12\ \text{months}} \times \sqrt{12}
$$

## Charts

| | |
|---|---|
| ![](figures/03_lag.png) | ![](figures/04_volatility.png) |
| ![](figures/05_oils_corr.png) | ![](figures/06_soy_palm_spread.png) |

## Limitations

- **Correlation isn't causation.** Shared drivers such as the US dollar, global demand and freight costs move both prices.
- **Monthly averages** hide short-term moves. Daily Bursa Malaysia crude palm oil futures would test lead-lag effects better.
- **Nominal US dollars**, not adjusted for inflation or converted to ringgit.
- **Policy events** (biodiesel mandates, export bans, export levies) aren't modelled.

## How to run

```bash
pip install pandas matplotlib openpyxl
jupyter lab 02_palm_vs_crude.ipynb
```

The World Bank file is included in `data/`. If it's missing, the notebook downloads it, or copies it from Project 1.
