# Athlete Availability Risk

Coursework case study; see [decision memo](decision-memo.pdf) and [original technical documentation](original-readme.pdf).

## Reproduction
Open [analysis.ipynb](analysis.ipynb) in Google Colab and upload the original authorized course inputs: `subject_pitcher_history - subject_pitcher_history(1).csv`, `pitcher_comparable_seasons - pitcher_comparable_seasons(1).csv`. Run all cells in order. Raw data is not distributed here; contact the course provider for authorized access. 

## Documentation
The following is the existing project documentation, extracted from the original PDF.

```text
README Case 11: Injury and Risk Brief
Author: David Camargo​
Course: DATA 6560 – Sports Analytics​
Institution: Fairfield University


1. Analytical Objective
The objective of this analysis was to evaluate Marcus Steele's future availability using historical MLB
starting pitcher comparisons and provide a risk-informed recommendation regarding his potential contract
extension.


2. Data Sources
The analysis used two instructor-provided datasets:

    ●​ Subject pitcher data containing Steele's historical workload information.
    ●​ Historical comparable pitcher data containing 3,460 pitcher-season observations from 1990–2019.

The analysis was conducted in Python using Google Colab, Pandas, NumPy and Matplotlib.


3. Data Cleaning and Preparation
The datasets were inspected for duplicate observations, missing values and workload consistency.

    ●​   Original observations: 3,460
    ●​   Duplicate pitcher-seasons: 0
    ●​   Excluded observations: 390
    ●​   Final eligible observations: 3,070

Seasons affected by shortened schedules in the current or following year were excluded. The exclusion
list was 1993, 1994, 1995, 2019 and 2020, where present.

Pitchers who experienced a gap year or did not return to MLB were assigned zero next-season innings and
starts and retained in the analysis.

4. Availability Outcome Definition
Availability was defined as completing both:

    ●​ At least 150 innings pitched in the following season.
    ●​ At least 25 games started in the following season.

This definition represents sustained starting rotation participation rather than simply returning to MLB
competition.

The overall eligible population demonstrated an availability rate of 55.60%.


5. Comparison Cohorts
Cohort A – Established Starters

    ●​   Age: 29–33 years
    ●​   Current-season innings: At least 180
    ●​   Sample size: 536 pitcher-seasons
    ●​   Unique pitchers: 258
    ●​   Availability rate: 70.34%

Cohort B – Sustained High Workload

    ●​   Age: 29–33 years
    ●​   Current-season innings: 198–238
    ●​   Prior-season innings: At least 190
    ●​   Sample size: 211 pitcher-seasons
    ●​   Unique pitchers: 122
    ●​   Availability rate: 73.93%

The cohorts were designed to approximate Steele's age, career phase and recent workload. Cohort B
captures two consecutive heavy-workload seasons rather than his complete three-year workload history.
Observations without sufficient prior-season workload information were not eligible for Cohort B.


6. Sensitivity Analysis
Two availability criteria were independently adjusted:

    ●​ Innings pitched: 120, 150, 180 and 200, holding games started constant at 25.
    ●​ Games started: 20, 25, 28 and 30, holding innings pitched constant at 150.

Innings pitched produced the greatest variation across the selected ranges, averaging 28.93 percentage
points compared with 14.81 percentage points for games started.

At the 200-inning threshold, availability declined to 39.37% for Cohort A and 50.71% for Cohort B.

This demonstrates the importance of distinguishing sustained rotation participation from repeated high-
volume pitching.


7. Survivorship Bias and Limitations
Pitchers who did not participate in the following MLB season were retained to reduce survivorship bias.

However, established high-workload pitchers represent a selected population that has already
demonstrated previous durability. Higher historical availability does not establish a protective effect of
greater workload.

Additional limitations include:

    ●​   Overlapping comparison cohorts.
    ●​   Repeated observations of individual pitchers.
    ●​   Historical differences in pitching usage and workload management.
    ●​   Missing prior-season workload information.
    ●​   No direct assessment of diagnosed injuries or individual medical risk.

The historical availability range is descriptive and should not be interpreted as an individualized
probability or confidence interval.


8. Risk Interpretation
The proposed classification is ordinary comparative risk, with meaningful uncertainty surrounding
Steele's ability to sustain another 200-inning season.

This classification is an analytical judgment rather than a medically validated risk category. Contract
negotiations should remain subject to independent medical evaluation and appropriate contractual
protections.


9. Reproducibility
To reproduce the analysis:

    1.​ Open the submitted Google Colab notebook.
    2.​ Upload both original instructor-provided CSV files.
    3.​ Execute all code cells sequentially.
    4.​ Review the validation and preprocessing outputs.
    5.​ Confirm the comparison cohort sample sizes and availability rates.
    6.​ Review the sensitivity tables and visualizations.

The notebook contains the analytical code and generated outputs.


10. AI Assistance and Verification
ChatGPT was used to assist with Python code development, preprocessing decisions, cohort definitions,
sensitivity analysis, visualization design, interpretation and drafting of the decision memo and README.

The code was executed in Google Colab, and the generated outputs were reviewed against the reported
findings. The final interpretation remains the responsibility of the author.
```
