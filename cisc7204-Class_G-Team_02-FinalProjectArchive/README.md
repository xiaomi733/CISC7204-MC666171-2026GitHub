# Attacking and Defensive Profiles in the Premier League

CISC7204 Data Science and Data Visualization, Class G, Team 02  
University of Macau

This project compares all 20 clubs in the 2025–26 men’s English Premier League. It asks what the season points table misses about how clubs play. We use match results, shots, home and away points, half-time scores, and goals credited to individual players. Three pairs finished with the same calculated points.

| Points | Clubs |
| --- | --- |
| 53 | Brentford and Brighton |
| 52 | Chelsea and Fulham |
| 49 | Everton and Newcastle |

## Public GitHub repository

[FAFH1/cisc7204-class-g-team-02](https://github.com/FAFH1/cisc7204-class-g-team-02)

## Project files

Keep this structure when you extract the project archive.

```text
project-folder/
├── README.md
├── CODEBOOK.md
├── cisc7204-Class_G-Team_02-FinalReport.pdf
├── cisc7204-Class_G-Team_02-FinalPPT.pptx
├── cisc7204-Class_G-Team_02-SemesterProject_analyse.ipynb
└── Datasets/
    ├── season-2526.csv
    ├── players_data-2025_2026.csv
    └── team_analysis.csv
```

- The **Notebook** checks the inputs, runs the analysis, and displays the tables and figures.
- The **Final Report PDF** explains the research question, methods, findings, and team contributions. Its Project Manual and Appendices A–D provide further detail.
- The **Final PPTX** contains the presentation slides, main figures, and project demo.
- The [codebook](CODEBOOK.md) lists the fields used in the analysis, derived measures, and data checks.
- The **Datasets** folder contains the three CSV files required to run the Notebook. Keep the folder name and file names as shown.

## Data sources

| File | Contents | Source |
| --- | --- | --- |
| `season-2526.csv` | 380 Premier League fixtures from 15 August 2025 to 24 May 2026. Includes scores, shots, and shots on target. | [DataHub](https://datahub.io/football/english-premier-league), originally from [Football-Data](https://www.football-data.co.uk/) |
| `players_data-2025_2026.csv` | 2,839 player-club records from five leagues. The Notebook keeps 551 Premier League records. | [Football Players Stats 2025–2026, Hubert Sidorowicz](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2025-2026) |
| `team_analysis.csv` | 20 club rows from the team’s Assignment 01 summary. Used to check the match statistics rebuilt by the Notebook. | Team-generated comparison file |

The stadium coordinates and region groups are defined in the Notebook. The map uses [Natural Earth](https://www.naturalearthdata.com/) base layers at a scale of 1:10 million.

## Install and run

1. Extract the archive. Open a terminal in the folder containing the Notebook and `Datasets/`. The Notebook uses the working directory to find the CSVs.
2. Create and activate a Python 3 virtual environment. If you already have a dedicated Python environment, activate it and go to step 3.

   ```sh
   python -m venv .venv
   source .venv/bin/activate
   ```

   On Windows PowerShell, use `.\.venv\Scripts\Activate.ps1` for activation. If your system calls Python `python3`, use that command to create the environment.

3. Install the Notebook app and analysis packages in the active environment.

   ```sh
   python -m pip install notebook ipykernel numpy pandas matplotlib seaborn empiricaldist cartopy scipy scikit-learn
   ```

4. Register the active environment as a Jupyter kernel and open the Notebook.

   ```sh
   python -m ipykernel install --sys-prefix --name cisc7204-team02 --display-name "Python (CISC7204 Team 02)"
   python -m notebook "cisc7204-Class_G-Team_02-SemesterProject_analyse.ipynb"
   ```

5. Select **Python (CISC7204 Team 02)** as the kernel. Restart the kernel and run all cells from the top. The map in **Step 10.8** uses Cartopy. If the Natural Earth layers aren’t already cached, this step needs an internet connection to download them.

### If a run stops

- **Cannot find a CSV.** Check that the Notebook’s working directory is the folder containing `Datasets/`, and that all three file names match the file list above.
- **Cannot import a package.** Install it in the Python environment used by the Notebook kernel. For the map, check that `cartopy` is installed and that the first-run Natural Earth download can complete.

## Check the results

| Notebook step | Expected result |
| --- | --- |
| **Steps 1–3** | Load 380 fixtures, 2,839 player-club records, and 20 summary rows. Expand the fixtures to 760 team-match rows. Each club has 19 home and 19 away matches. |
| **Step 5** | `Field comparisons: 240` and `Mismatches: 0`. |
| **Steps 6–8** | Keep 551 Premier League player-club records across 20 clubs. The fixture file has 1,045 goals and the player file has 1,005 player-attributed goals. The gap of 40 matches the league-wide own-goal count. |
| **Step 9** | Check 190 unordered pairs. Exactly three pairs have a zero-point gap, as listed above. |
| **Steps 13.8 and 13.10** | Write `team_attack_defence_profiles.png` and `other_equal_point_radar_profiles.png` beside the Notebook. |

Most figures are displayed in the Notebook itself. In particular, **Step 18** shows goal difference for the equal-point clubs, **Step 24** charts the path to the final points totals, and **Step 27** covers additional comparisons and five-match rolling performance. The Notebook’s opening section lists where to find the figures used in the report.

The findings describe this league and season. The result that two clubs share a points total does not establish why their performances differed.
