# Project Codebook

CISC7204 Data Science and Data Visualization, Class G, Team 02  
2025–26 men’s English Premier League

This codebook documents the fields used or checked by the [analysis Notebook](cisc7204-Class_G-Team_02-SemesterProject_analyse.ipynb). It follows the file structure in the [README](README.md).

## Dataset summary

| File | Rows × columns | Unit of one row | Use in the project |
| --- | --- | --- | --- |
| `Datasets/season-2526.csv` | 380 × 22 | One fixture | Main source for scores, shots, match results, and points. |
| `Datasets/players_data-2025_2026.csv` | 2,839 × 102 | One player-club record in the source | Filtered to 551 Premier League player-club records for player scoring and contribution measures. |
| `Datasets/team_analysis.csv` | 20 × 18 | One club | Prior Assignment 01 summary for checking the rebuilt match measures. |

The Notebook reads all three CSV files with `utf-8-sig` encoding. It builds a **team-match** table with two rows per fixture, one from each club’s perspective. League totals based on team-match rows should be read with that unit in mind. The two rows from one fixture describe the same match.

## Fixture data

[DataHub English Premier League football](https://datahub.io/football/english-premier-league), originally from [Football-Data](https://www.football-data.co.uk/).

| Field | Type or unit | Meaning and use |
| --- | --- | --- |
| `Date` | Date, `YYYY-MM-DD` | Fixture date. Used in the fixture key and to order each club’s season. |
| `HomeTeam`, `AwayTeam` | Text | Home and away clubs. Together with `Date`, they identify a fixture. |
| `FTHG`, `FTAG` | Goals | Home and away goals at full-time. Used to derive the result, points, and goal margin. |
| `FTR` | Category | Full-time result from the home perspective. `H` means home win, `D` means draw, and `A` means away win. Checked against the full-time score. |
| `HTHG`, `HTAG` | Goals | Home and away goals at half-time. Used to classify the half-time state for each club. |
| `HTR` | Category | Half-time result from the home perspective, using the same `H`, `D`, `A` codes. Checked against the half-time score. |
| `HS`, `AS` | Shots | Home and away shots. |
| `HST`, `AST` | Shots | Home and away shots on target. Each count must be at most the corresponding total shots. |
| `HF`, `AF` | Fouls | Fouls committed by the home and away clubs. Checked as nonnegative integers. |
| `HC`, `AC` | Corners | Home and away corner counts. Checked as nonnegative integers. |
| `HY`, `AY` | Cards | Home and away yellow cards. Checked as nonnegative integers. |
| `HR`, `AR` | Cards | Home and away red cards. Checked as nonnegative integers. |
| `Referee` | Text | Referee as recorded by the source. Retained in the CSV. |

The fixture checks also verify unique home–away pairings, 20 clubs, and 19 home and 19 away fixtures per club.

## Player data

[Football Players Stats 2025–2026, Hubert Sidorowicz](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2025-2026). The raw file contains more columns than the analysis uses.

| Field | Type or unit | Meaning and use |
| --- | --- | --- |
| `Comp` | Text | Competition label. The analysis selects rows with `eng Premier League`. |
| `Squad` | Text | Club name in the player source. Mapped to the fixture-file club name to create `Team`. |
| `Player` | Text | Player name from the source. The retained `Player` and `Team` pairs are checked for duplicates. A player can have records for multiple clubs. |
| `Pos` | Text | Position code or comma-separated codes. The first code becomes `PrimaryPosition` and is checked against `GK`, `DF`, `MF`, and `FW`. |
| `Min` | Minutes | Playing time for the source record. Checked as finite and nonnegative. No minimum playing-time filter is applied. |
| `90s` | 90-minute equivalents | Source playing time expressed in 90-minute units. Used to describe the leading scorer’s playing time. |
| `Gls` | Goals | Goals credited to the player, including penalties scored. |
| `PK` | Goals | Penalty goals scored. |
| `G-PK` | Goals | Goals excluding penalties scored. The Notebook checks `Gls = G-PK + PK` for each retained record. |
| `Ast` | Assists | Assists credited to the player. Used to identify the club’s assist leader. |
| `OG` | Own goals | Own goals committed by the player. Used in the league-wide reconciliation. |

The club-name changes are `Leeds United` → `Leeds`, `Manchester City` → `Man City`, `Manchester Utd` → `Man United`, `Newcastle United` → `Newcastle`, `Nottingham Forest` → `Nott'm Forest`, `Tottenham Hotspur` → `Tottenham`, and `West Ham United` → `West Ham`. All other club names are kept as recorded. The mapped clubs must match the 20 clubs in the fixture file.

## Prior club summary

`team_analysis.csv` is the team’s Assignment 01 output. In Step 5, the Notebook matches each row by `Team` and checks the 12 fields below with relative and absolute tolerances of `1e-10`. This gives 240 comparisons.

| Checked field | Unit | Definition |
| --- | --- | --- |
| `GF` | Goals | Total full-time goals scored by the club. |
| `GA` | Goals | Total full-time goals conceded by the club. |
| `Shots` | Shots | Total shots taken by the club. |
| `ShotsOnTarget` | Shots | Total shots on target taken by the club. |
| `ShotsOnTargetAgainst` | Shots | Total shots on target taken by the club’s opponents against it. |
| `Points` | Points | Sum of match points, using 3 for a win, 1 for a draw, and 0 for a loss. No administrative adjustments are applied. |
| `Played` | Matches | Number of team-matches for the club, which is 38. |
| `GoalsPerMatch` | Goals per match | `GF / Played`. |
| `ConcededPerMatch` | Goals per match | `GA / Played`. |
| `ShotsPerMatch` | Shots per match | `Shots / Played`. |
| `OppSOTPerMatch` | Shots per match | `ShotsOnTargetAgainst / Played`. |
| `ShotAccuracy` | Proportion | `ShotsOnTarget / Shots`. |

The remaining columns in the prior summary are goalkeeper-source diagnostics. The Notebook reports differences between sources using the two difference columns. Goalkeeper measures are excluded from the main comparisons.

| Diagnostic field | Definition |
| --- | --- |
| `KeeperSoTA` | Sum of the goalkeeper-source `SoTA` values for the club. |
| `KeeperGA` | Sum of the goalkeeper-source `GA` values for the club. |
| `SaveRate` | Sum of goalkeeper-source saves divided by `KeeperSoTA`. |
| `SOTSourceDifference` | `KeeperSoTA - ShotsOnTargetAgainst`. |
| `GASourceDifference` | `KeeperGA - GA`. |

## Derived match and club measures

| Measure | Unit | Definition |
| --- | --- | --- |
| `Team`, `Opponent`, `Venue` | Text or category | The club, its opponent, and `Home` or `Away` for that club’s team-match row. |
| `Result` | Category | `W`, `D`, or `L` from the club’s perspective, derived from its full-time score. |
| Goal margin / goal difference | Goals | A match’s goals scored minus goals conceded is the **goal margin**. The sum of the club’s margins over the season is its **goal difference**. |
| Home and away points | Points | Points summed within each venue. Every club plays 19 matches at each venue. Home plus away points equals season points. |
| Half-time state | Category | `Leading`, `Level`, or `Trailing` based on the club’s half-time goals compared with its opponent’s. |
| Points by half-time state | Points | Full-time points summed over matches in that state. |
| Points per game by half-time state | Points per match | Full-time points earned in a state divided by the number of matches in that state. A zero match count gives a missing rate. |
| Result after trailing | Count or proportion | Full-time wins, draws, and losses among matches in which that club was trailing at half-time. The proportion uses the club’s number of trailing matches. |
| One-goal match share | Proportion | Matches with an absolute goal margin of 1 divided by all 38 matches. Includes wins and losses by one goal. |
| Shots against per match | Shots per match | Opponents’ total shots against the club divided by 38. Opponents’ shots on target per match uses on-target shots only. |
| Goals per shot / per shot on target | Goals per shot | `GF / Shots` or `GF / ShotsOnTarget`, using fixture-file goals, which include penalties and own goals credited to the benefiting club. |
| Cumulative points | Points | Running sum of the club’s points over matches ordered by date. |
| Five-match rolling conversion | Goals per shot | Sum of fixture-file goals divided by sum of shots over the last five matches. There are 34 overlapping windows per club. |

## Derived scorer measures

| Measure | Unit | Definition |
| --- | --- | --- |
| Player-attributed goals | Goals | Club sum of `Gls` across retained player-club rows. |
| Penalty goals and non-penalty goals | Goals | Club sums of `PK` and `G-PK`, respectively. Non-penalty goals can include set pieces. |
| Goal scorers | Player-club records | Number of club records with `Gls > 0`. Scorer cumulative distributions also use only these records and include penalty goals. |
| Leading scorer | Player | First player after sorting by `Gls` descending and `Player` ascending within each club. The assist leader uses the same tie rule with `Ast`. |
| Leading-scorer share | Proportion | Leading scorer’s `Gls` divided by the club’s player-attributed goals. |
| Top-three share | Proportion | Goals from the three highest-ranked scorers divided by the club’s player-attributed goals. |
| Non-penalty scorer share | Proportion | The same leading scorer’s `G-PK` divided by the club’s total non-penalty goals. |
| Club penalty share | Proportion | Club penalty goals divided by club player-attributed goals. |
| HHI and Gini | Index | HHI sums the squared goal shares of the club’s scorers. Gini measures how unevenly goals are distributed among those scorers. Both use player-club records with at least one goal. |

The goal sources reconcile **at league level**. The fixture file has 1,045 goals, and the player file has 1,005 player-attributed goals. Their difference of 40 equals the sum of `OG` across the retained player rows. This check leaves individual own-goal attribution by club unverified.

## Grouping and figure conventions

- **Exact and near ties.** The points gap is the absolute difference in calculated season points. Of 190 unordered pairs, 3 have a zero gap, 25 have a gap of at most 3, and 44 have a gap of at most 5. The wider counts include the narrower comparisons. The main pair figures use the three exact ties.
- **Points bands.** The bands are 57 points or more (6 clubs), 45 to 56 points (9 clubs), and 44 points or fewer (5 clubs).
- **Radar charts.** The five axes use goals scored per match, goals conceded per match, shots per match, opponent shots on target per match, and leading-scorer share. Each measure is scaled as `100 × (value − league minimum) / (league maximum − league minimum)` across all 20 clubs. Defensive measures keep their original direction.
- **Opponent adjustment.** The Notebook subtracts the opponent’s average goals or shots conceded over its other 37 matches from the club’s count in the current match. It then averages those differences across the club’s season.
- **PCA and club-profile distances.** Step 27 standardises ten club-level features across the 20 clubs. The features are goals for and against per match, shots for and against per match, shot accuracy, goals per shot, penalty share, one-goal match share, HHI, and Gini. The distance between club profiles is Euclidean distance on those standardised features.
- **Geography.** Stadium coordinates and regional groups are defined in the Notebook. Latitude and longitude are in decimal degrees. [Natural Earth](https://www.naturalearthdata.com/) supplies the map layers at a scale of 1:10 million. The manually supplied stadium coordinates were not independently verified.
