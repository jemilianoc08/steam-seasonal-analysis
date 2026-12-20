# steam-seasonal-analysis
Project For Data Science
# Do Steam Games Have More Concurrent Players in Winter Than Summer?

## Problem
This project tests whether Steam games have more concurrent players during Winter (Dec–Feb) than during Summer (Jun–Aug).

## Data Source & License
* **Source:** TidyTuesday Steam Games dataset (`2021-03-16/games.csv`), scraped from SteamCharts via Kaggle (`https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-03-16/games.csv`).
* **License:** Published in `rfordatascience/tidytuesday` under the MIT License.

## Cleaning Log
* Checked raw data (`83,631` rows): `0` duplicates, `1,258` missing values in `gain` (first tracked month of a game), and `0` missing values in `avg` or `peak`.
* Stripped extra spaces from `month` and converted `avg_peak_perc` from text (`%`) to numbers.
* Removed incomplete years (`2012` had 6 months; `2021` had 2 months) to keep only full 12-month years (**2013–2020**, `79,700` rows).
* Mapped months into Winter (Dec–Feb), Spring (Mar–May), Summer (Jun–Aug), and Fall (Sep–Nov), then summed monthly players across all tracked games.

## Findings
1. **Winter beats Summer overall:** Across 2013–2020, Winter averaged **2.38M** concurrent players per month vs. **2.28M** in Summer (+4.4%), and **4.74M** in summed monthly peaks vs. **4.28M** in Summer (+10.6%).
   ![Season Comparison](chart1_season_comparison.png)
2. **December drives the surge:** Monthly averages spike above **2.6M in December** (holidays and the Steam Winter Sale), while **September** is the lowest month of the year.
   ![Monthly Trend](chart2_monthly_trend.png)
3. **Consistent across years:** Winter beat Summer in **5 out of 8 years** (2013 and 2016–2019). In **2020**, both seasons jumped to ~3.67M and nearly tied due to pandemic lockdowns keeping summer gaming high.
   ![Winter vs Summer by Year](chart3_winter_vs_summer_by_year.png)

**So What:** Developers and publishers get the biggest player turnout in late November through December, making it the best window for major updates, DLC, and sales.

## Limitations
* Data stops in February 2021, so newer post-pandemic trends are not included.
* Seasons follow Northern Hemisphere months (reversed for Southern Hemisphere players).
* Summing individual game peaks overestimates simultaneous platform-wide peak players.

## How to Run
Open `steam_seasonal_analysisJEC.ipynb` in Jupyter with `pandas`, `numpy`, and `matplotlib` installed, then run all cells to fetch the CSV and regenerate all three charts.
