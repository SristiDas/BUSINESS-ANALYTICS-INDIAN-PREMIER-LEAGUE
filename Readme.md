# IPL Analytics Dashboard \| Power BI

An interactive Power BI project exploring IPL match results, team
performance, batting and bowling statistics, and the impact of toss
decisions and venues.

## Project Overview

This project uses a classroom IPL dataset to build a multi-page
analytical dashboard in Microsoft Power BI. It combines match-level
information with ball-by-ball delivery data to examine performance from
team, player, match, and venue perspectives.

The dashboard is designed to demonstrate practical skills in data
modelling, DAX measure development, interactive reporting, and
communicating cricket insights through visual analytics.

## Dashboard Pages

The report is planned as five connected pages:

  -----------------------------------------------------------------------
  Page                    Focus                   What it explores
  ----------------------- ----------------------- -----------------------
  1\. IPL Executive       Overall tournament view High-level match, team,
  Summary                                         scoring, and wicket
                                                  KPIs

  2\. Team Performance    Team comparison         Matches played and won,
  Analysis                                        win percentage, and
                                                  comparative team
                                                  performance

  3\. Batting Performance Batting insights        Batter runs, strike
  Analysis                                        rate, boundaries, and
                                                  individual batting
                                                  performance

  4\. Bowling and         Bowling and dismissals  Bowler wickets,
  Fielding Analysis                               economy, bowling
                                                  average, and
                                                  wicket/dismissal
                                                  patterns

  5\. Venue and Toss      Match conditions        Venue-level patterns,
  Impact Analysis                                 toss decisions, toss
                                                  winners, and match
                                                  outcomes after the toss
  -----------------------------------------------------------------------

Each of the four analysis pages is designed around four KPI cards and
four charts. The Executive Summary is the overview page.

> The page descriptions explain the analytical scope. The exact chart
> titles and final visual arrangement should match the published Power
> BI report.

## Dataset

**Source workbook:** `IPL_Classroom_Dashboard_Dataset.xlsx`

The workbook contains six sheets:

  ------------------------------------------------------------------------
  Sheet                                         Rows Grain / purpose
  --------------------- ---------------------------- ---------------------
  `Matches`                                      120 One row per match;
                                                     season, date, teams,
                                                     venue, toss, winner,
                                                     result

  `Deliveries`                                28,800 One row per delivery;
                                                     innings, over,
                                                     batter, bowler, runs,
                                                     extras, wickets

  `Players`                                       48 Player, team, and
                                                     role lookup

  `Teams`                                          8 Team reference data
                                                     and home city

  `Venues`                                         8 Venue and city
                                                     reference data

  `Data_Dictionary`                               15 Definitions and
                                                     descriptions of
                                                     selected fields
  ------------------------------------------------------------------------

The workbook covers **3 seasons**, **8 teams**, and **8 venues**. The
`Data_Dictionary` sheet documents the intended grain and meaning of key
fields.

### Important fields

-   **Matches:** `Match_ID`, `Season`, `Date`, `City`, `Venue`, `Team1`,
    `Team2`, `Toss_Winner`, `Toss_Decision`, `Winner`, `Win_By_Runs`,
    `Win_By_Wickets`, `Player_of_Match`, `Result`
-   **Deliveries:** `Match_ID`, `Season`, `Innings`, `Over`, `Ball`,
    `Batting_Team`, `Bowling_Team`, `Batter`, `Bowler`, `Batter_Runs`,
    `Extra_Runs`, `Total_Runs`, `Extra_Type`, `Is_Wicket`,
    `Dismissal_Type`, `Player_Dismissed`

## Data Model and Preparation

The model uses match-level and delivery-level data together. `Match_ID`
is the common key connecting delivery records to their corresponding
match.

Reference tables (`Teams`, `Players`, and `Venues`) support filtering
and grouping in report visuals. Additional helper tables or calculated
columns may be required by specific measures---for example, a
team-participation table for team-level match counts and derived
delivery flags for legal balls, balls faced, or bowler-credited wickets.

**Note:** The supplied `Deliveries` sheet does not include fields named
`Ball_Faced`, `Legal_Ball`, `Bowler_Credited_Wicket`, or
`Bowler_Runs_Conceded`. If these are used in the Power BI model, they
must be created as calculated columns or otherwise derived and
validated; they are not original columns in the Excel source.

## DAX and KPI Areas

Measures are organised in a dedicated `_Measures` table where
applicable. The DAX work covers the following areas:

### Match and tournament KPIs

-   Total Matches
-   Total Seasons
-   Total Teams
-   Total Venues

### Runs and scoring

-   Total Runs
-   Total Batter Runs
-   Total Extra Runs
-   Total Deliveries
-   Total Fours
-   Total Sixes
-   Total Boundaries

### Wicket analysis

-   Total Wickets
-   Bowler Wickets
-   Total Run Outs

### Batting analysis

-   Batting Strike Rate
-   Highest Individual Score
-   Player Runs
-   Player Dismissals
-   Batting Average

### Bowling analysis

-   Runs Conceded
-   Bowling Economy
-   Bowling Average
-   Bowling Strike Rate

### Team analysis

-   Team Matches Played
-   Team Matches Won
-   Team Win Percentage

### Innings phase analysis

-   Powerplay Runs and Wickets
-   Middle Overs Runs and Wickets
-   Death Overs Runs and Wickets
-   Current Run Rate
-   Season-wise Runs
-   Average Runs Per Match

### Venue and toss analysis

-   Total Tosses Won
-   Matches Won After Winning Toss
-   Toss-to-Match Win Percentage

The toss measures compare the toss-winning team with the match-winning
team. The percentage is calculated as matches won after winning the toss
divided by total toss-winning records in the current filter context.

## Tools and Skills

-   **Microsoft Power BI** --- report design, visuals, slicers, filters,
    and data modelling
-   **DAX** --- calculated measures and filter-context analysis
-   **Power Query** --- data inspection and preparation where required
-   **Microsoft Excel** --- source workbook review and data structure
    validation

## How to Use

1.  Download or clone this repository.
2.  Open the `.pbix` report in Power BI Desktop.
3.  If the source workbook is not found, update the data source path to
    the location of `IPL_Classroom_Dashboard_Dataset.xlsx`.
4.  Refresh the data.
5.  Navigate through the report pages and use available slicers and
    filters to explore the analysis.

## Repository Structure

A suggested repository structure:

``` text
IPL-Analytics-Power-BI/
│
├── README.md
├── IPL_Analytics_Dashboard.pbix
├── Dataset/
│   └── IPL_Classroom_Dashboard_Dataset.xlsx
│
├── Dashboard_Screenshots/
│   ├── 01_Executive_Summary.png
│   ├── 02_Team_Performance.png
│   ├── 03_Batting_Performance.png
│   ├── 04_Bowling_Fielding.png
│   └── 05_Venue_Toss_Impact.png
│
└── Documentation/
    └── DAX_Measures_Reference.pdf
```

Adjust the filenames and folders to match the actual files committed to
the repository. Only include screenshots and documentation that are
present and ready to share.

## Notes and Limitations

-   This is a classroom/practice dataset, not a verified official IPL
    historical database.
-   The supplied workbook contains 120 match records and 28,800 delivery
    records across three seasons.
-   The player table is a classroom lookup table; its 48 rows represent
    player-team entries.
-   Bowling statistics depend on correctly deriving legal deliveries,
    runs conceded, and bowler-credited wickets. Validate these derived
    fields before interpreting the results as cricket-record statistics.
-   Batting average and dismissal calculations are instructional
    approximations based on the available dismissal information.
-   Dashboard totals and percentages should be checked against the
    underlying data and current filter context before publication.

## Learning Outcomes

This project demonstrates the ability to:

-   Work with related match-level and ball-by-ball datasets.
-   Build a Power BI data model using fact and reference tables.
-   Write DAX measures using aggregations, `CALCULATE`, `DIVIDE`,
    `FILTER`, `DISTINCTCOUNT`, and filter-context techniques.
-   Develop multi-page dashboards for different analytical questions.
-   Translate cricket data into clear KPIs and visual comparisons.
-   Document data assumptions and analytical limitations.

------------------------------------------------------------------------

**Project:** IPL Analytics Dashboard\
**Platform:** Microsoft Power BI\
**Dataset:** IPL Classroom Dashboard Dataset
