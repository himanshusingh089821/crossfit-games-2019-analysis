 # CrossFit Games 2019: Athlete Performance Analysis

This project analyses the 2019 CrossFit Games using Excel, Power Query, the Data Model, and DAX. It looks at athlete countries, age, BMI, women's results by country, gyms, and workout wins. Data: athlete profiles and workout scores for 2019, including height, weight, gym, nationality, overall rank, and per-workout results.


<img width="1280" height="720" alt="summary png" src="https://github.com/user-attachments/assets/2dcea4fb-c8a4-4d25-9e86-d801575fd1b7" />


The dashboard shows four of the six analyses; all six findings are in the table below.


## Questions answered

| # | Question | Finding |
|---|----------|---------|
| 1 | Which country sends the most athletes, and is it the most successful? | The United States has the most Elite athletes (47) and the most top-10 finishers (10 of 20), but only 21% of its athletes finish in the top 10. Iceland (3 of 6) and Australia (3 of 8) convert at higher rates; Canada (9 athletes) and Sweden (6) have none. |
| 2 | What is the age range, and when do athletes peak? | Elite athletes range from 17 to [OLDEST], and the largest age group is 28-31 (109 of 275 athletes). Winning rate peaks at 23-27 (9.6%, average rank 59), falls to 2.2% at 32-37, and none of the 9 athletes aged 38+ finished in the top 10. With only 20 winners, these differences are indicative. |
| 3 | Which BMI range performs best (by gender)? | Among Elite women, all 10 top-10 finishers have a BMI between 20 and 26 (20-23 slightly ahead on winning rate, 9.8%; 23-26 on average rank, 59). Among Elite men, results improve steadily with BMI, and 9 of 10 winners are at 26 or above. |
| 4 | How do women perform by country? | Among Elite women, the United States sends by far the most athletes (21) and the most top-10 finishers (4), but only 19% of its women finish in the top 10. Iceland converts at 40% (2 of 5), and Iceland and Canada have the best average ranks (17 and 16) from much smaller squads. |
| 5 | Is any gym more successful than the rest? | Gym squads are small: the largest (CrossFit Mayhem, Kreis 9, and Diablo CrossFit) each send only 3 Elite athletes. Size does not predict success: Mayhem placed all 3 in the top 10 (3 of the 19 winners with a gym recorded), Kreis 9 and Diablo had none, and 16 other gyms each produced one top-10 finisher. |
| 6 | How many workouts do overall winners typically win? | The two overall winners, Mathew Fraser and Tia-Clair Toomey, won 6 and 5 workouts, 11 of the 24 available (46%). Only 13 of 275 Elite athletes won any workout. With only two overall winners, the 5.5 average describes them, not a general pattern. |

## Definitions
- **Elite:** Men and Women divisions only, because each Masters division has its own top 10.
- **Winner:** overall rank 1-10. **Overall winner** (question 6): rank 1 in the men's or women's division.


## Approach

**Data cleaning (Power Query)**
- Merged the men's and women's files from a folder; removed duplicate and blank athlete IDs.
- Fixed score columns where automatic type detection turned mm:ss times into dates; separated times, reps, weights, and points into a `score_type` and a numeric score.
- Created age bands, BMI, and BMI bands, and flagged invalid BMI values.
- The workout rank column was text, so I created a 1/0 flag for workout wins.

**Data model (5 tables):** `Athletes_lookup`, `Country_Metadata`, `Scores`, `Ranks`, `2019_games_athletes_men`
- `Country_Metadata` (one) to `Athletes_lookup` (many)
- `Athletes_lookup` (one) to `Scores` (many)
- Note: the column `Country_of_Gym` holds the athlete's country, despite its name.

**Measures (DAX):** Total Athletes, Winners, Winning Rate, Average Rank, Won_Workout, Youngest, Oldest

**Checks:** 275 Elite athletes, 20 winners, 24 workout wins, 131 women, 241 athletes with a gym recorded, 19 winners with a gym recorded

## Limitations
- **BMI:** Eight Elite athletes (5 women, 3 men) have impossible BMI values (below 15 or above 45) and were excluded; none finished in the top 10.
- **Women by country:** only countries with 3 or more women are shown (37 of 131 Elite women). Iceland's 40% rests on 5 women and Canada's average on 3, so these are indicative.
- **Gyms:** 34 Elite athletes with no gym recorded (including one winner) are excluded.
- **General:** only Elite divisions are counted, and with only 20 winners many differences are indicative.

## Data and credits
- Data: CrossFit Games 2019 athletes and scores, via Maven Analytics (public domain).
- Questions adapted from the Maven Analytics page and the dashboard in IngRania/ProjetBI.
- Taken help of claude AI" is honest but vague. A clearer line: "I planned and built the analysis myself, using Claude 
    (an AI   assistant) as a tutor for explanations and review

## How to use
Open `CrossFit_Analysis.xlsx` in Excel (Power Pivot required).
