# MLB Payroll and Competitive Success

### Does Money Buy Success in Major League Baseball?

![Tableau](https://img.shields.io/badge/Tableau-Data%20Visualization-blue)
![Analytics](https://img.shields.io/badge/Analytics-Statistical%20Modeling-orange)
![Dataset](https://img.shields.io/badge/Dataset-2012--2025-green)
![University](https://img.shields.io/badge/UW--Madison-ECON%20315-red)

## Project Overview

Does spending more money actually lead to more wins in Major League Baseball?

This project explores the relationship between team payroll, regular-season performance, spending efficiency, and postseason success across all 30 MLB franchises from 2012 to 2025.

Using interactive Tableau dashboards and statistical analysis, this project examines whether financial resources translate into competitive success and identifies organizations that consistently outperform their payroll-based expectations.

## Key Findings

| Metric | Result |
|---|---:|
| Team-season observations | 420 |
| MLB franchises analyzed | 30 |
| Seasons analyzed | 14 |
| Historical average annual payroll-win correlation | ~0.40 |
| 2025 payroll-win correlation | 0.509 |
| 2025 regression R² | 25.9% |
| Playoff qualification rate — top six payrolls | 61.9% |
| Playoff qualification rate — bottom six payrolls | 21.4% |
| World Series champions with top-half payrolls | 13 of 14 |

## Research Questions

- Does higher payroll spending translate into better regular-season performance?
- Which franchises consistently outperform their financial expectations?
- How has the relationship between payroll and winning changed over time?
- Are higher-spending teams more likely to achieve postseason success?

## Tools and Technologies

| Tool | Application |
|---|---|
| Tableau Desktop | Interactive dashboards and data visualization |
| Tableau Prep | Data cleaning, transformation, and integration |
| Linear Regression | Estimating expected winning percentages |
| Correlation Analysis | Measuring the relationship between payroll and performance |
| Residual Analysis | Identifying overperforming and underperforming franchises |
| GitHub | Project documentation and version control |

## Dataset and Methodology

The dataset includes historical team payrolls, regular-season standings, postseason results, and franchise identifiers.

**Data Source:** [Jason Horne — MLB Payroll Repository](https://github.com/jasonbhorne/mlb-payroll/tree/main/pipeline)

### Data Preparation

- Integrated payroll, regular-season, and postseason datasets by franchise and season.
- Standardized historical franchise names.
- Normalized payroll relative to the annual league average.
- Calculated winning percentages to account for variations in season length.
- Developed payroll rankings and competitive performance metrics.
- Applied season-specific linear regression models to estimate expected team performance.

### Calculated Metrics

- **Relative Payroll:** Team payroll divided by the league-average payroll for that season.
- **Winning Percentage:** Regular-season wins divided by total games played.
- **Payroll Rank Difference:** Payroll rank minus performance rank.
- **Performance Residual:** Actual winning percentage minus expected winning percentage.
- **Postseason Success Rate:** Frequency of achieving a selected postseason outcome within a payroll group.

## Dashboard 1 — Payroll vs. Regular-Season Performance

![Payroll vs. Wins](payroll_vs_wins.png)

This dashboard examines the relationship between team spending and regular-season success.

### Features

- Interactive season selection
- Scatterplot with linear regression trendline
- Payroll and performance quadrants
- Top five payroll overperformers and underperformers
- Historical correlation trends

### Insights

In 2025, payroll and winning percentage had a correlation of 0.509. However, payroll accounted for only 25.9% of the variation in winning percentage.

The Milwaukee Brewers won 97 games despite having the 22nd-highest payroll, demonstrating that competitive success is possible without a top-tier budget.

## Dashboard 2 — Payroll Spending Efficiency

![Spending Efficiency](spending_efficiency.png)

This dashboard evaluates how effectively MLB franchises translate their financial resources into competitive results.

Season-specific regression models estimate expected winning percentages based on relative payroll. Differences between actual and expected performance identify teams that outperform or underperform their financial expectations.

### Features

- Historical franchise performance heatmap
- Regression-based expected winning percentages
- Top and bottom franchise performance rankings
- Interactive franchise selection
- Actual versus expected performance trends

### Insights

Tampa Bay, Cleveland, and Milwaukee exceeded their expected winning percentages by an average of:

| Franchise | Average Performance Above Expectations |
|---|---:|
| Tampa Bay | +7.66 percentage points |
| Cleveland | +6.78 percentage points |
| Milwaukee | +4.47 percentage points |

Higher-spending organizations, including the Los Angeles Dodgers, also demonstrated that outperforming expectations is not exclusive to smaller-market teams.

## Dashboard 3 — Payroll and Postseason Success

![Postseason Success](postseason_success.png)

This dashboard investigates whether financial advantages extend beyond the regular season and into postseason competition.

### Features

- Payroll quintile comparisons
- Interactive postseason achievement parameter
- Playoff qualification rates
- World Series appearance and championship rates
- Payroll distribution box plots
- Historical World Series champion payroll rankings

### Insights

The six highest-spending teams qualified for the playoffs 61.9% of the time, compared with 21.4% for the six lowest-spending teams.

Additionally, 13 of the 14 World Series champions during the study period ranked in the top half of MLB payroll spending.

These findings suggest that financial resources provide a competitive advantage, although they do not guarantee postseason success.

## Business and Economic Implications

The findings extend beyond professional baseball and demonstrate broader economic and business concepts:

- Resource allocation
- Financial efficiency
- Competitive advantage
- Performance benchmarking
- Strategic decision-making
- Data-driven investment decisions

Organizations with greater financial resources generally have an advantage, but how effectively those resources are allocated remains an important factor in determining outcomes.

## Limitations

- Payroll does not capture player development, injuries, coaching, or roster construction.
- Changes in postseason formats may affect historical comparisons.
- The shortened 2020 season introduces differences in competitive conditions.
- Regression results demonstrate association rather than causation.

## Future Improvements

- Incorporate player-level performance metrics such as WAR.
- Examine player development and farm system effectiveness.
- Analyze individual roster construction and contract efficiency.
- Develop multivariate regression models incorporating additional performance factors.
- Explore predictive modeling for future competitive outcomes.

## Conclusion

Money matters in Major League Baseball, but it is not the only factor determining success.

Higher payrolls are generally associated with stronger regular-season performance and greater postseason opportunities. However, franchises such as Milwaukee, Tampa Bay, and Cleveland demonstrate that effective resource allocation can allow organizations to outperform their financial expectations.

This project highlights the value of combining statistical analysis, interactive visualization, and economic reasoning to better understand competitive performance.

## Repository Structure

```
mlb-payroll-analytics/
├── README.md
├── ECON 315 Final Project - MLB Payroll and Competitive Success.twbx
├── Semester Research Project Final.pdf
├── payroll_vs_wins.png
├── spending_efficiency.png
└── postseason_success.png
```

## Project Deliverables

- [Interactive Tableau Workbook](ECON%20315%20Final%20Project%20-%20MLB%20Payroll%20and%20Competitive%20Success.twbx)
- [Final Research Report](Semester%20Research%20Project%20Final.pdf)
- [Payroll vs. Wins Dashboard](payroll_vs_wins.png)
- [Spending Efficiency Dashboard](spending_efficiency.png)
- [Postseason Success Dashboard](postseason_success.png)

## Skills Demonstrated

`Data Analytics` `Business Intelligence` `Tableau` `Data Visualization` `Data Cleaning` `Data Transformation` `Statistical Modeling` `Linear Regression` `Economic Analysis` `Exploratory Data Analysis` `Data Storytelling`

## Author

**Anton Motiashov**

University of Wisconsin–Madison  
Data Science & Economics

Developed as part of ECON 315 — Data Visualization, Fall 2026.
