# Soccer Tracking Analytics

Coursework case study; see [decision memo](decision-memo.pdf) and [original technical documentation](original-readme.pdf).

## Reproduction
Open [analysis.ipynb](analysis.ipynb) in Google Colab and upload the original authorized course inputs: `tracking_sample - tracking_sample.csv`, `event_sample - event_sample.csv`. Run all cells in order. Raw data is not distributed here; contact the course provider for authorized access. 

## Documentation
The following is the existing project documentation, extracted from the original PDF.

```text
README Case 10: Tracking Data Investment
Author: David Camargo​
Course: DATA 6560 – Sports Analytics​
Institution: Fairfield University​
Environment: Python / Google Colab


1. Project Objective
The objective of this analysis is to demonstrate the additional value of soccer tracking data compared with
traditional event data and evaluate whether an annual tracking data subscription represents a worthwhile
investment for Fairfield Sports Group.

Research question: How many opposition players are bypassed by successful forward passes, and how
can tracking data provide additional insight into the tactical effectiveness of these passes?


2. Data Sources
The analysis uses two instructor-generated synthetic datasets provided for Case 10:

    ●​ tracking_sample.csv: Player and ball positioning data containing 8,888 records, 404 frames and
       22 players.
    ●​ event_sample.csv: Match event data containing 24 events across four possessions.

The financial assumptions are based on the fictional vendor scenario provided for this assignment. The
datasets do not represent an actual professional soccer match or commercial tracking provider.


3. Fields Used
Tracking data:

    ●​   match_id
    ●​   possession_id
    ●​   frame_id
    ●​   timestamp_sec
    ●​   team_id
    ●​   player_id
    ●​   shirt_number
    ●​   x and y
    ●​   ball_x and ball_y

Event data:

    ●​   event_id
    ●​   match_id
    ●​   possession_id
    ●​   frame_start
    ●​   event_type
    ●​   team_id
    ●​   player_id
    ●​   receiver_player_id
    ●​   outcome
    ●​   start_x and start_y
    ●​   end_x and end_y


4. Preprocessing and Data Validation
The CSV files contained introductory metadata that initially interfered with identifying the correct column
headers. These introductory rows were excluded during import.

The following validation checks were performed:

    ●​   Tracking records: 8,888
    ●​   Event records: 24
    ●​   Unique tracking frames: 404
    ●​   Players per frame: 22
    ●​   Duplicate tracking records: 0
    ●​   Duplicate event IDs: 0
    ●​   Missing coordinates: 0
    ●​   Sampling frequency: 10 Hz

The coordinate system was treated as a 105 × 68-meter soccer pitch with the origin at midfield. The
longitudinal boundaries were −52.5 to +52.5 meters, and the lateral boundaries were −34 to +34 meters.

Two player-position records were identified slightly outside the longitudinal pitch boundaries, exceeding
the boundary by 0.10 and 0.01 meters, respectively. These were documented as minor coordinate
exceptions rather than evidence of a different coordinate system.


5. Analytical Methodology
The analysis identified successful forward passes and synchronized each event with the corresponding
tracking frame at pass initiation.

Forward progression was evaluated relative to each team's attacking direction. Opposition players whose
longitudinal positions fell between the starting and ending locations of the pass were counted as bypassed
opponents.

This metric provides additional tactical context beyond traditional passing distance and completion
statistics.

The pass with the highest number of bypassed opponents was selected for visualization. The visualization
displays attacking players, opposition players, the pass trajectory and the longitudinal area covered by the
pass.


6. Results
                       Metric                         Result


Total attempted passes                                13


Successful passes                                     12


Successful forward passes                             8


Average opponents bypassed                            2.75


Maximum opponents bypassed                            7


Total opponent bypasses                               22


Forward passes bypassing at least one opponent        6


Percentage bypassing at least one opponent            75%


Event E0016, a successful forward pass from player A06 to player A11, produced 27 meters of forward
progression and bypassed seven opponents according to the defined metric.


7. Engineering and Scaling Assumptions

The operational cost estimate assumes:

    ●​   380 matches per season across the modeled competition.
    ●​   90 minutes per match.
    ●​   22 tracked players per frame.
    ●​   10 tracking frames per second.
    ●​   52 operational weeks per year.
    ●​   Analyst labor at $50 per hour.
    ●​   Engineering labor at $75 per hour.
    ●​   8–12 analyst hours per week.
    ●​   4–6 engineering maintenance hours per week.

Estimated annual tracking volume:

380 × 90 × 60 × 10 × 22 = 451,440,000 player-position records.

The estimated first-year investment is 282, 400–308,600, including the tracking subscription, engineering
integration, storage, software, analyst labor and ongoing maintenance.

These figures are planning estimates rather than confirmed market quotations. Additional GPS integration
costs have not been quantified.


8. Reproducibility Instructions
    1.​ Open the submitted Python notebook in Google Colab.
    2.​ Upload the original tracking_sample.csv and event_sample.csv files when prompted.
    3.​ Run the notebook cells sequentially.
    4.​ Review the data validation results.
    5.​ Review the opponents-bypassed calculations and summary statistics.
    6.​ Generate the soccer pitch visualization.
    7.​ Compare the results with those presented in the decision memo.

The analysis uses Python, pandas, NumPy and Matplotlib.


9. Limitations
The dataset is synthetic and contains only four possessions. Consequently, the results demonstrate the
potential analytical value of tracking data rather than establish conclusions about actual player
performance.

The opponents-bypassed metric is based on longitudinal positioning at pass initiation. It does not fully
account for defensive pressure, opponent movement during the pass, defensive recovery or the quality of
the receiving player's subsequent action.

The financial estimates depend on assumed match coverage, staffing requirements and infrastructure
costs.


10. AI Assistance and Verification
ChatGPT was used to assist with Python code development, troubleshooting CSV imports, data
validation, analytical methodology, visualization development and drafting the decision memo and
README.

The Python code was executed in Google Colab, and the resulting data dimensions, validation checks,
summary statistics and visualization were reviewed against the notebook outputs.

The conditional buy recommendation reflects my professional perspective on soccer performance, the
importance of qualified personnel, appropriate data infrastructure and the potential integration of tracking
data with existing GPS technology.


11. Final Recommendation
Conditional buy. The club should purchase tracking data only if it has the qualified personnel, financial
resources, technical infrastructure and departmental collaboration necessary to convert the information
into meaningful soccer decisions.
```
