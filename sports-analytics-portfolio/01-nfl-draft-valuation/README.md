# Nfl Draft Valuation

Coursework case study; see [decision memo](decision-memo.pdf) and [original technical documentation](original-readme.pdf).

## Reproduction
Open [analysis.ipynb](analysis.ipynb) in Google Colab and upload the original authorized course inputs: `historical_draft_outcomes - historical_draft_outcomes.csv`. Run all cells in order. Raw data is not distributed here; contact the course provider for authorized access. Original upstream source: https://github.com/nflverse/nflverse-data (exact frozen course version not included).

## Documentation
The following is the existing project documentation, extracted from the original PDF.

```text
README Case 9: Draft Day
Author: David Camargo​
Course: DATA 6560 – Sports Analytics​
Institution: Fairfield University​
Environment: Python / Google Colab


1. Project Objective
Evaluate three NFL draft-day alternatives for the Fairfield Aviators and identify the option that maximizes
expected draft capital value while considering the franchise's competitive window and roster
requirements.


2. Data Source
The analysis uses the instructor-provided historical_draft_outcomes.csv dataset, sourced from the
nflverse/nflverse-data draft_picks release, which mirrors Pro-Football-Reference draft data.

The dataset was frozen on August 25, 2026, and contains 5,350 player records across 21 NFL draft
classes from 2000 to 2020.

The trade offers and roster information were obtained from the instructor-provided Draft Day Scenario.


3. Career-Value Metric
Weighted Career Approximate Value (AV) was selected as the primary performance metric because it
provides a standardized measure of career production across multiple NFL positions.

Only mature draft classes from 2000 to 2015 were included in the baseline analysis. This reduces the
downward bias associated with more recent players who have not completed their careers.

The resulting analytical dataset contains 4,079 players across 16 draft classes.


4. Data Preprocessing and Validation
The introductory metadata rows were excluded during CSV import.

Validation identified:

    ●​ Total original records: 5,350

    ●​   Duplicate draft picks within draft classes: 0
    ●​   Missing draft years: 0
    ●​   Missing pick numbers: 0
    ●​   Missing AV records in the original dataset: 514
    ●​   Mature career records: 4,079
    ●​   Missing AV records among mature careers: 431

All 431 mature players with missing AV also had missing career games. These records were concentrated
in later draft rounds.

Missing AV values were assigned zero under the assumption that these players likely did not register NFL
production. This assumption was tested through an alternative model excluding missing records.

Existing negative AV values were retained.

The average mature career AV decreased from 19.56 to 17.49 following missing-value treatment.


5. Pick-Value Curve
Historical mean Weighted Career AV was calculated for each overall draft position.

A three-parameter exponential decay model was fitted:

V(p) = a × exp[−b(p − 1)] + c

Where:

    ●​   p = overall draft pick
    ●​   a = initial value component
    ●​   b = rate of value decay
    ●​   c = long-run value component

Estimated parameters:

    ●​ a = 50.0958
    ●​ b = 0.0161846
    ●​ c = 5.4469

The model was fitted using nonlinear least squares, weighting historical pick averages according to their
sample sizes.

Exponential decay was selected because it represents declining expected draft value with diminishing
differences between later selections.


6. Draft Pick Valuations

 Overall Pick Expected Career AV
9             49.46
15            45.39
26            38.87
55            26.35
79            19.62
115           13.36


7. Future Pick Discounting
A 20% annual discount rate was selected to reflect the Aviators' 2–3-year contending window and the
greater strategic importance of acquiring talent immediately.

Future selections were discounted using:

Present Value = Expected AV / (1 + r)^t

Where r is the annual discount rate and t is the number of years until the selection becomes available.

The discount rate represents an analytical assumption rather than an empirically estimated market rate.


8. Expected-Value Comparison
The three alternatives were evaluated using the following calculations:

Hold: V(15)

Trade Down: V(26) + V(55) / 1.20

Trade Up: V(9) − V(79) − V(115) / 1.20

The additional selections surrendered in the trade-up scenario were deducted to ensure a consistent
comparison against holding pick #15. Assets retained across alternatives were excluded from the
comparison.

   Option   Net Expected AV Surplus vs. Hold Surplus %
Hold       45.39            0.00             0.00%
Trade Down 60.83            +15.45           +34.03%
Trade Up   18.70            −26.69           −58.80%

Calculations were performed using unrounded model estimates.


9. Break-Even Analysis

The break-even discount rate between holding and trading down was calculated as:

r = V(55) / [V(15) − V(26)] − 1

The resulting break-even discount rate was 304.58%.

At the baseline 20% discount rate, the future selection requires a minimum undiscounted expected value
of 7.82 AV for trading down to remain at least as valuable as holding.


10. Sensitivity Analysis
Discount Rate Sensitivity
 Discount Rate Hold AV Trade Down AV Trade Up AV
0%             45.39  65.22          16.47
10%            45.39  62.83          17.69
20%            45.39  60.83          18.70
30%            45.39  59.14          19.56
50%            45.39  56.44          20.93
100%           45.39  52.05          23.15
200%           45.39  47.66          25.38
304.58%        45.39  45.39          26.53

Future Pick Position Sensitivity
 Future Selection Trade Down AV Surplus vs. Hold
33                68.28         +22.90
40                65.62         +20.23
48                62.92         +17.54
55                60.83         +15.45
64                58.47         +13.08

Trading down remains the preferred option across all tested second-round pick positions.

Missing-Value Robustness Check

An alternative model was fitted after excluding missing Weighted Career AV records.

   Option  Baseline AV Alternative AV
Hold       45.39       45.43
Trade Down 60.83       60.84
Trade Up   18.70       17.62

The alternative model produced the same recommendation, indicating that the decision is robust to the
two tested missing-value treatments.


11. Limitations
Weighted Career AV measures long-term production rather than immediate contributions during a specific
competitive window. It also has limitations when comparing different positional groups.

The model estimates average historical outcomes and does not incorporate individual prospect
evaluations, injury risk, salary-cap costs or positional scarcity directly.

Future draft positions are estimates and may differ from their eventual selections.

The exponential decay model is a smoothing assumption, and the 20% discount rate reflects strategic
judgment rather than an empirically estimated rate.

The traditional Jimmy Johnson trade-value chart was not used as the evaluation standard.


12. Reproducibility Instructions
    1.​ Open the submitted Google Colab notebook.
    2.​ Upload the original historical_draft_outcomes.csv file.
    3.​ Execute all notebook cells sequentially.
    4.​ Review the data validation and preprocessing outputs.
    5.​ Generate the smoothed draft pick-value curve.
    6.​ Review individual pick valuations and trade comparisons.
    7.​ Execute the break-even, sensitivity and robustness analyses.
    8.​ Generate the final trade comparison visualization.

The analysis uses Python, pandas, NumPy, SciPy and Matplotlib.


13. AI Assistance and Verification
ChatGPT was used to assist with Python code development, data preprocessing, curve-fitting
methodology, discount-rate selection, break-even calculations, sensitivity analysis, visualization
development and drafting the written deliverables.

The code was executed in Google Colab, and the resulting tables, model parameters and visualizations
were reviewed against the reported findings.

The recommendation is based on the analytical results and the strategic context provided in the
assignment.

14. Final Recommendation
Accept Trade Offer 1 and trade down from pick #15 to pick #26 while acquiring the 2027 second-round
selection.
```
