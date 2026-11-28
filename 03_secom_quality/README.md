# Which process signals predict a failed chip?

**Project 3 · Manufacturing Quality** | Python (pandas, scikit-learn, matplotlib), SPC

A semiconductor line records 590 sensor signals for every wafer, and a final test says pass or fail. This project cleans the sensor data, finds the signals that separate failing wafers, tests whether a model can flag failures in advance, and uses a control chart to see how the process behaves over time. It's the same approach as QC in a chemical plant: find the critical measurements, set control limits, and watch for drift.

![Control chart](figures/06_spc_chart.png)

## Key findings

*UCI SECOM data: 1,567 wafers, 104 failures (6.6%), July–October 2008.*

1. **The process changed in late August 2008, and quality improved.** The failure rate fell from 12.9% before 25 August to 4.1% after. The control chart of the top signal (S059) shows the same change: its variation roughly halved (σ̂ from about 10 to under 5). Limits based on the early, unstable period would be too wide to catch anything, so the chart uses two stages.
2. **A few signals stand out, but only for the old process.** After cleaning (590 → 446 signals), 25 signals separated pass from fail (|AUC − 0.5| ≥ 0.10), led by S059 (AUC 0.75). In the later test period, S059's AUC dropped to 0.48 (coin-flip level), and only 6 of the top 20 signals still separated failures.
3. **A random split would have overstated the model.** Logistic regression on the top 20 signals scored ROC AUC 0.71 with a random 5-fold split, but only 0.57 when trained on earlier wafers and tested on later ones. Flagging the riskiest 13% of test wafers caught 7 of 24 failures (29% recall, 13% precision), about twice the hit rate of random checks (6%). The random forest did no better than chance.
4. **Accuracy is the wrong metric here.** Always predicting "pass" scores 94% accuracy but catches zero failures. Recall, precision and PR AUC show the real picture.

**What a factory would take from this:** monitor the few key signals with control charts, recalculate limits after process changes, and retrain any prediction model on recent data instead of trusting a one-off model.

## Method

1. **Cleaning:** drop signals missing for more than 50% of wafers (28) or with one constant value (116), and fill the remaining gaps with medians from the training wafers only.
2. **Time-based split:** train on the first 75% of wafers and test on the last 25%, like a real line that predicts *future* wafers.
3. **Signal screening:** rank each signal by how well it separates pass from fail on its own:

$$
\text{Separation} = \left|\,\text{AUC} - 0.5\,\right|
$$

4. **Models:** a baseline (always pass), logistic regression (top 20 signals) and a random forest (all signals), both with `class_weight="balanced"` because failures are rare. They're judged on:

$$
\text{Recall} = \frac{\text{failures caught}}{\text{all actual failures}}
\qquad
\text{Precision} = \frac{\text{failures caught}}{\text{all wafers flagged}}
$$

5. **Drift check:** failure rate before and after the change, signal AUC in the training vs test period, and random vs time split.
6. **SPC:** an individuals control chart in two stages, with limits from the average moving range:

$$
\hat{\sigma} = \frac{\overline{MR}}{1.128}
\qquad
\text{Limits} = \bar{x} \pm 3\hat{\sigma}\ \ (\text{warning: } \pm 2\hat{\sigma})
$$

## Charts

| | |
|---|---|
| ![](figures/02_weekly_fail_rate.png) | ![](figures/03_top_signals.png) |
| ![](figures/04_top4_boxplots.png) | ![](figures/05_model_results.png) |

## Limitations

- **Signal names are hidden**, so findings can't be linked to specific equipment.
- **Few failures** (24 in the test set): one more caught failure changes recall by about 4 points.
- **Correlation, not cause:** a signal that tracks failures may be a symptom rather than the root cause.
- **The cause of the August change is unknown.** The data has no maintenance or recipe logs.

## Data and files

[UCI SECOM dataset](https://archive.ics.uci.edu/dataset/179/secom) (McCann & Johnston, 2008).

```
03_secom_quality/
├── 03_secom_quality.ipynb   cleaning, screening, models, drift check, SPC
├── figures/                 charts used above
└── data/
    ├── secom.data, secom_labels.data   raw UCI files
    └── clean/               signal ranking, model results, weekly failure rate
```
