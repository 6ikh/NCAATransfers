# NCAATransfers - [https://ncaatransfers.streamlit.app/](https://ncaatransfers.streamlit.app/)

## Overview

The NCAA transfer portal allows college football players to change schools in pursuit of new opportunities. This project examines how the role, production, and efficiency of skill-position players change after transferring.

We developed an interactive web application that allows users to explore player performance before and after transferring. The application includes interactive visualizations, player and team rankings, individual player comparisons, and detailed player profiles.

The application is intended for college football fans, analysts, and coaching staff interested in understanding performance trends associated with transferring.

## Data Description

The data was collected from the [College Football Data API](https://collegefootballdata.com/) and covers the 2021–2025 seasons.

The analysis focuses on four skill positions:

- Quarterbacks (QB)
- Running Backs (RB)
- Wide Receivers (WR)
- Tight Ends (TE)

Player-season records are used to identify transfers and compare each player's final recorded season at their previous school with their first recorded season at their new school.

The analysis includes five performance categories:

| Category | Description |
| --- | --- |
| Role / Workload | Passing attempts, rushing attempts, or receptions |
| Production | Passing, rushing, or receiving yards |
| Efficiency | Yards per attempt, carry, or reception |
| Scoring | Touchdowns |
| Advanced Efficiency | Adjusted PPA |

The data is stored in Google Sheets and loaded directly into the application. Additional player information is used to support the Player Profiles page.

## Algorithm Description

The application uses descriptive statistical analysis to evaluate changes in player performance.

The primary analytical process includes:

1. Loading and cleaning player-season data.
2. Matching transfer seasons to previous seasons using player ID, previous season, and previous team.
3. Calculating performance changes by subtracting previous-season statistics from current-season statistics.
4. Calculating average performance before and after transferring and the percentage of players whose performance increased.
5. Filtering and aggregating results by position, conference, transfer direction, and season.
6. Ranking players and teams based on performance changes.

Position-specific minimum workload requirements are applied to player rankings to reduce the influence of limited playing time.

The results are displayed through interactive charts, tables, rankings, and player profiles.

## Application Features

- **Metrics:** Interactive before-and-after performance analysis with filters for position, conference, transfer year, player, and statistic.
- **Index:** Player and team rankings based on performance changes, along with individual player comparisons.
- **Player Profiles:** Individual player information, historical statistics, performance trends, and a geographic visualization of transfer activity by home state.
- **Glossary:** Definitions of performance metrics, position-specific statistics, dashboard terminology, and data limitations.

## Tools Used

| Tool | Purpose |
| --- | --- |
| Python | Application development and data analysis |
| Pandas | Data cleaning, merging, filtering, and aggregation |
| Streamlit | Interactive web application development |
| Plotly | Interactive charts and geographic visualizations |
| College Football Data API | College football statistics and player information |
| Google Sheets | Data storage and application connectivity |
| Jupyter Notebook | Exploratory data analysis and development |
| Git and GitHub | Version control and team collaboration |
| Visual Studio Code | Code development |

## Ethical Concerns and Limitations

Several ethical concerns and limitations should be considered when interpreting the results:

- **Data Completeness:** Missing statistics and limited playing time may affect player comparisons.
- **Selection Bias:** The analysis excludes certain players and transfers due to data availability and analytical requirements, including transfers involving FCS schools.
- **External Factors:** Coaching changes, injuries, offensive schemes, competition levels, and playing opportunities may influence performance.
- **Correlation vs. Causation:** Changes in performance after transferring do not necessarily mean that transferring caused those changes.
- **Player Evaluation:** Statistical rankings should not be treated as comprehensive evaluations of individual athletes.
- **Data Privacy:** Player information should be limited to relevant, publicly available information.

These risks can be mitigated by clearly communicating the analytical methodology, documenting limitations, providing appropriate context, and encouraging users to interpret results alongside other information.
