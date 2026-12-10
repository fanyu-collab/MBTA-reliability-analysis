# Assessing MBTA Subway Reliability: Delays, Service Recovery, and Ridership in Boston

**BA777 · Cohort A · Team A09 · Boston University Questrom**

## Team

| Role | Name |
|---|---|
| **Project Manager** | **Sanjana Tanna** |
| Collaborator | Chenxi Wu |
| Collaborator | Xiaoquan Dai |
| Collaborator | Lujia Shao |
| Collaborator | Fan-Yu Chiu |

## Final deliverables

| | |
|---|---|
| 📊 **Tableau dashboard (2 pages)** | [View on Tableau Public](https://public.tableau.com/app/profile/fan.yu.chiu8158/viz/A09-MBTA-Dashboard-v7_17967820400150/1_Howreliabilitychanged) |
| 🌐 **Website (interactive data story)** | [mbta-subway-reliability-a09.vercel.app](https://mbta-subway-reliability-a09.vercel.app) |
| 📓 **Notebook in Google Colab** | [Open in Colab](https://colab.research.google.com/drive/1XIfLT5cCJ37RIz1EuX9dyR7LI9mFhAfh?usp=sharing) |

All links are public, and no sign-in is needed.

### Dashboard page 1: What changed, 2023 vs 2025
![Dashboard page 1](images/dashboard-page1.jpg)

### Dashboard page 2: Where riders lose time
![Dashboard page 2](images/dashboard-page2.jpg)

## Overview

In 2024 the MBTA closed sections of the subway to remove the speed restrictions that had slowed trips across the system in 2023. This project asks whether riders got faster, more regular and more predictable service afterwards, and where problems remain.

Using SQL in Google BigQuery on about 128 million cleaned travel-time, headway and fare-gate records, we compare **January–June 2023 (before)** with **January–June 2025 (after)** on the Red, Orange, Blue and Green (B/C/D/E) lines.

## Key findings

- **Red, Orange and Blue improved.** Red trips are 34% faster. Measured the same way in both years, Red's mean wait fell 39%, not the 13% the published files suggest. Red's bad-day (95th percentile) trip times fell 31%.
- **The Green Line got worse.** Trips slowed 4–9% on every branch, by a similar amount in the central subway and on the branches. Waits grew and trips became less predictable.
- **More trains, but not more even.** Uneven train spacing became a larger share of riders' wait on every line. On the Green Line it causes about 21.8% of waiting time.
- **Downtown Green Line stations lose the most rider time.** North Station loses about 240 rider-hours a day to uneven spacing, more than double its 2023 level, followed by Copley, Park Street and Haymarket.

## Visuals by question

### Team Assignment questions (Q1–Q9)

**Q1. Which line has the longest and least predictable waits between trains?**
![Q1](images/q1.png)

**Q2. Did trips get faster on the same segments?**
![Q2](images/q2.png)

**Q3. Which segments improved the most, and which got worse?**
![Q3](images/q3.png)

**Q4. Are waits longer at rush hour or off-peak?**
![Q4](images/q4.png)

**Q5. How much worse is weekend service than weekday service?**
![Q5](images/q5.png)

**Q6. How did waits trend month by month?**
![Q6](images/q6.png)

**Q7. How often do riders face a service gap (a wait 1.5× longer than usual)?**
![Q7](images/q7.png)

**Q9. Is ridership correlated with service quality across stations?**
![Q9](images/q9.png)

### New analysis (Q10–Q15)

**Q10. Once both years use the same headway definition, how much did waits really change?**
![Q10](images/q10.png)

**Q11. Hour by hour, when did waits improve?**
![Q11](images/q11.png)

**Q12. How much of a rider's wait is caused by uneven train spacing?**
![Q12](images/q12.png)

**Q13. At which stations does uneven spacing cost riders the most time?**
![Q13](images/q13.png)
![Q13b](images/q13b.png)

**Q14. Where along the Green Line was the time lost?**
![Q14](images/q14.png)

**Q15. Did trips become more predictable, not just faster?**
![Q15](images/q15.png)

## Recommendations

1. **A line-wide Green Line reliability program:** review speed limits, signal timing and dwell times, starting with Green-C.
2. **Headway-based dispatching for Green Line trains downtown:** hold trains to even gaps at North Station, Copley, Park Street and Haymarket.
3. **Even out Orange Line service, especially at weekends:** weekend waits are 44% longer than weekday waits.
4. **A monthly reliability scorecard:** track trip time, waits, uneven spacing and the buffer index with one consistent definition.

## Data

All data comes from the [MBTA / MassDOT Open Data Portal](https://mbta-massdot.opendata.arcgis.com) under a CC0 license.

| Dataset | Years | Link |
|---|---|---|
| Rapid Transit Travel Times | 2023 | [Link](https://mbta-massdot.opendata.arcgis.com/datasets/b08854b18ad942e4bc471c8c20e80792) |
| Rapid Transit Travel Times | 2025 | [Link](https://mbta-massdot.opendata.arcgis.com/datasets/5f71a5c035fc4a4dad1b7fa73ba27ef8) |
| Rapid Transit Headways | 2023 | [Link](https://mbta-massdot.opendata.arcgis.com/datasets/896d043f33ae4915b530df12141c772c) |
| Rapid Transit Headways | 2025 | [Link](https://mbta-massdot.opendata.arcgis.com/datasets/84c9d171d32945f594fbb4d889153c44) |
| Gated Station Entries – Historical | 2023, 2025 | [Link](https://www.arcgis.com/home/item.html?id=7859894afb5641ce91a2bb03599fdf5b) |

The raw files were loaded into BigQuery (`a09-b77.mbta`, 6 raw tables, about 138.7M rows). Cleaning kept 128.2M rows (92.4%).

### Entity relationship diagram
Six raw tables are combined into three clean tables. Two lookup tables supply the station ID that links service to ridership, and the analysis tables hold the summaries each question uses.

![ER diagram](images/er-diagram.png)

## Notebook contents

1. Introduction and motivation
2. Problem definition and questions
3. Data sources, overview and data dictionary
4. Data preparation (cleaning, before/after, cleaning log)
5. Team Assignment questions: Q1–Q9
6. New analysis: Q10–Q15
7. Dashboard and conclusion
8. Challenges
9. References and Generative AI disclosure

## How to run

1. Open the notebook in Google Colab with access to the BigQuery project `a09-b77`.
2. Sign in when prompted, so the `%%bigquery` cells can run.
3. Select **Runtime → Run all**. Cleaning is the slowest step (about 10–20 minutes).

All analysis is written in SQL and run in BigQuery. Python is used only to sign in and draw charts from SQL results.

## Tools

Google BigQuery (SQL) · Google Colab · Python (pandas, matplotlib) · Tableau · Next.js

## Limitations

This is a before/after comparison, not a causal study. Ridership, staffing, schedules, weather and events also changed between the two periods. Wait times are estimated by assuming riders arrive at random, and gate data misses Green Line surface stops.

## Generative AI disclosure

We used Claude (Anthropic) to help understand the requirements, work through technical challenges and improve the presentation of our work. Full details are in the last section of the notebook.
