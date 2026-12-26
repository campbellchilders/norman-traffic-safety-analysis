# Norman Traffic Safety Analysis

**Which roads in Norman, Oklahoma are a problem every year, not just once?**

Team project for the University of Oklahoma MIS Data Analytics Case Competition (Fall 2026), working with the City of Norman to support transportation bond planning. This repository contains my part of the analysis (Question 4), built in Python (pandas) on Google Colab.

![Share of segments vs. share of collisions](images/share_of_segments_vs_collisions.png)

## The question

The City asked for the top 20 road locations in each of the past five count years by **traffic volume**, by **collisions**, and by **an aggregate of the two**, so it could separate roads that are a problem every year from roads that show up on a top 20 list only once.

## Key findings

- **17 persistent problem roads** (combined top 20 in at least 3 of 5 count years) are just **11% of road segments but account for 45% of collisions**.
- **Flood Ave (Robinson to Rock Creek)** was the only segment in the top 20 for V/C, collisions *and* combined in all 5 years. **Boyd St (12th Ave W to Porter)** also made the combined top 20 every year.
- **At the same congestion level, persistent roads have more crashes** than other roads: about 21 vs. 4 collisions a year at a V/C of 0.2–0.4, 18 vs. 10 at 0.4–0.6, and 29 vs. 19 at 0.6–0.8.
- **Going over capacity is rare**: only 2 of 385 segment-years exceeded a V/C of 1.0. Most persistent roads are crash problems, not capacity problems.

![Collisions at the same congestion level](images/collisions_by_congestion_level.png)

## Data

| Source | Description |
|---|---|
| ACOG traffic counts | Five count files (FY19, FY21, FY23, FY25, FY26), 204 count locations |
| City of Norman collisions | 23,595 collision records, 2016–2026 |
| ACOG capacity table | Daily capacity by lane configuration (Table 1, LOS E) |
| Team lane lookup | Lane configuration for each one-mile segment, checked on satellite imagery |

**The data files are not included in this repository**, because they were provided for the competition. The notebook expects them in a Google Drive folder; see [`data/README.md`](data/README.md).

## Method

1. **Load and inspect** all files: shapes, columns, missing values and data problems.
2. **Clean and combine the traffic counts.** Counts were stored as text (e.g. `EB 2,913vpd - 37mph / WB 2,651vpd`), so a regular expression pulls out every number followed by "vpd" and adds the two directions. Column names were standardized across years, a FY26 replacement count was reassigned to its location, and the higher of `Latest` and the parsed count was kept where both existed.
3. **Build road segments.** The 204 count locations were grouped into **148 one-mile segments** on Norman's arterial grid, using each location's coordinates.
4. **Place collisions on segments.** Collisions coded "From" an intersection were moved by their reported distance and direction and assigned to the road they occurred on. 13,424 collisions landed on counted segments.
5. **Compute metrics.** For each segment and count year: highest traffic volume, number of collisions, and **V/C ratio** (volume ÷ capacity from the lane lookup and ACOG table).
6. **Rank each year** by V/C, by collisions, and by the City's combined method (V/C rank + collision rank; lowest total = highest priority), then count how many years each segment made each top 20.
7. **Export** the yearly top 20 lists and summary to Excel (`Q4_Top20_Lists.xlsx`) and build visualizations.

## Visualizations

| | |
|---|---|
| ![Persistent segments](images/persistent_segments_years_in_top20.png) | ![Combined rank by year](images/combined_rank_by_year_top5.png) |
| ![Congestion of persistent segments](images/congestion_top10_persistent.png) | ![V/C vs. collisions](images/vc_vs_collisions_scatter.png) |

## Tools

Python · pandas · matplotlib · Google Colab · Excel

## How to run

1. Open `norman_traffic_q4_analysis.ipynb` in Google Colab.
2. Put the data files in a Google Drive folder and set `folder` in the first cell to that path.
3. Run **Runtime → Run all**. The yearly top 20 lists are saved to `Q4_Top20_Lists.xlsx` in the same folder.

To rerun with new data, add the new count file to the `files` dictionary in the count-parsing cell; segments, collision placement and rankings rebuild automatically.

## Limitations

- Lane configurations come from satellite imagery; 13 segments not in the lane lookup default to 2 lanes.
- Not every segment was counted every year, so persistence is best read as years in the top 20 out of years counted.
- 2026 collision data covers only part of the year.
- About 43% of collisions occurred on roads without traffic counts and could not be ranked.

## Credits

Group 505, University of Oklahoma MIS Data Analytics Case Competition. Analysis for Question 4 by Campbell Childers ([@campbellchilders](https://github.com/campbellchilders)). Lane lookup compiled by the team.
