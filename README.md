# NFL Big Data Bowl 2027 Submission: Go! Investigating the 40-Yard Dash

## Overview
Evaluating how traditional and tracking Combine statistics compare in NFL draft position, playing time, and WR and TE performance.

## Research Question
Does NFL Combine tracking data tell us something that stopwatch times do not in regards to the 40-yard dash?

## Link to Submission Writeup (Available after January 6)
https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/new-writeup-1795811508217

## Data
The data used in the competition contains high-frequency optical tracking, standardized physical testing results, and multi-season NFL game performance metrics for 510 rookie prospects drafted or signed between 2023 and 2025, partitioned into the 9 files below. Per NFL guidelines, the data cannot be publicly shared on this github. The descriptions of the 9 files used are below.
- players.csv: Contains demographic, collegiate, and draft metadata for all 510 rookie prospects.
- combine_results.csv: Contains official anthropometric measurements, standardized physical testing splits, and Next Gen Stats draft grades from the NFL Scouting Combine.
- combine_tracking.csv: Contains 10 Hz high-frequency optical sensor tracking across 6,310 Combine drill attempts, including 40-yard dash sprints and position-specific agility/route drills.
- player_career_successes.csv: Contains cumulative career volume statistics, snap counts, and accolades earned by the 510 prospects during their rookie and subsequent seasons.
- player_play.csv: Contains granular in-game Next Gen Stats and play-by-play metrics for every snap involving the rookie cohort across the 2023, 2024, and 2025 seasons (316,338 player-play records).
- games.csv: Contains schedule, season, and team matchup metadata for all 1,002 NFL regular-season and playoff games across 2023, 2024, and 2025.
- game_tracking_2023.csv, game_tracking_2024.csv, game_tracking_2025.csv: Contain 10 Hz high-frequency in-game optical tracking frames for all rookie cohort prospects across each respective NFL season.

## Tools Used
Python. Used the pandas, NumPy, matplotlib, seaborn, sciPy, statsmodels, pathlib, and dataframe_image libraries.
R. Used the tidyverse (dplyr, ggplot2) and ggalluvial packages.

## Methods
- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Statistical Modeling
- Statistical Inference
- Quantitative Reasoning

## Key Findings
- Faster-than-average 40-yard dash times and higher top speeds were associated with earlier draft selections, approximately 21 and 26 picks earlier, respectively.
- Found no statistically significant evidence that Combine speed or acceleration predicted NFL playing time after accounting for draft position.
- Found no statistically significant evidence that Combine speed or acceleration predicted WR/TE performance in the models examined.

## Folders
- code: code used to run my analysis, with each file being described below. File progression is listed. My final kaggle notebook is a slightly edited version of 02_cleaned_analysis.ipynb, which is publicly available as an attachment on my project submission
    - 01_initial_analysis.rmd: initial data exploration and analysis for my research question
    - 02_cleaned_analysis.ipynb: cleaned version of analysis that improves upon methods in the previous file and removes unnecessary code. 

## How to Run
- Download the competition datasets from Kaggle.
- Place the downloaded data files in the appropriate directory alongside the project notebooks.
- Install the required Python and R packages.
- Run the files in sequential order.
- As part of my writeup, my public code notebook attached to it is a slightly edited version of 02_cleaned_analysis.ipynb, and is publicly available and should run similarly to my other files

## Notes
This project is adapted from the NFL Big Data Bowl 2027. Claude AI was used to assist in writing code, mostly helping port my R code to Python code. The research questions, majority of the code, analytical approach, statistical interpretation, and conclusions represent my own work.
