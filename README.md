# Data Analytics Externship with TruBridge Health

- **By:** Selena Chik
- **Program:** TruBridge Health Analytics Externship
- **Tools:** Python (pandas, NumPy, SciPy, statsmodels, Matplotlib, Seaborn), Google Colab, Google Docs, Claude

**[See the project on the live site](https://selenachik.github.io/Data-Analytics-Externship-TruBridge-Health/)**

## What this is

Air pollution is a known asthma trigger. In this project I asked whether US counties with worse air also have more adults with asthma, and what that means for the Los Angeles area. The findings are meant to help health organizations decide where to focus asthma prevention.

## What I did

1. **Cleaned the data.** I reshaped CDC health data from more than 153,000 records to one row per county, then fixed formats, missing values, and county names.
2. **Combined two sources.** I matched CDC asthma estimates with EPA air quality data by state and county. That left 769 counties with both measures.
3. **Tested the question.** I used correlation, group comparisons, and regression to see whether air quality and asthma move together.
4. **Shared the results.** I wrote a full report, built an interactive dashboard, and made a presentation.

## What I found

| Question | Result |
|---|---|
| Do counties with worse air have more adult asthma? | No clear link (r = -0.04) |
| Average asthma in counties with the best and worst air | 10.67% and 10.61% |
| How much does air quality explain on its own? | About 0.3% of the difference between counties |
| How much once county size and state are added? | About 67% |
| Los Angeles County | Worse air than most (AQI 62, median 41) but less asthma (9.1%, average 10.6%) |

**My recommendation:** Health organizations shouldn't choose where to run asthma programs from county air quality alone. They should also look at neighborhood, income, and other demographic data.

## What this doesn't show

This doesn't mean air pollution is harmless. County averages hide differences between neighborhoods, the asthma data covers adults only, and income, race, and smoking weren't included. The 2026 air quality data covers only part of the year.

## Files

| Folder | What's in it |
|---|---|
| `Dashboard` | Interactive dashboard ([open it](https://selenachik.github.io/Data-Analytics-Externship-TruBridge-Health/Dashboard/air_quality_asthma_dashboard.html)) |
| `Findings Presentation` | Final slides ([open them](https://selenachik.github.io/Data-Analytics-Externship-TruBridge-Health/Findings%20Presentation/Air%20Quality%20and%20Adult%20Asthma%20County-Level%20Analysis.pdf)) and my planning documents |
| `Reports` | Full report ([open it](https://selenachik.github.io/Data-Analytics-Externship-TruBridge-Health/Reports/Does%20Air%20Quality%20Explain%20Adult%20Asthma%20A%20County-Level%20Analysis%20of%20CDC%20and%20EPA%20Dat.pdf)), data quality report, and early planning |
| `Figures` | The six charts from the analysis |
| `Python` | Data cleaning notebook |
| `Data` | Original CDC and EPA files, plus the cleaned dataset |

## Data sources

- CDC PLACES, county data, 2025 release
- EPA AirData, Annual AQI by County, 2026

*Student work from an externship. Not an official TruBridge project.*
