## English Premiere League (2019-2020) Database

For this project, we will be using a dataset from [kaggle](https://www.kaggle.com/datasets/saife245/english-premier-league?resource=download), specifically choosing to focus on the 2019-2020 season (using the 2019-2020.csv file).

### Example Questions this Database can Answer:
1. Which teams have the most discrepancy in win rate between home and away games?
2. How much more likely is it that a team winning at half-time wins the game?
3. Do certain referees tend to give more bookings than other referees?
4. Do more offsides mean more shots taken?

#### Which teams have the most discrepancy in win rate between home and away games?

Here's the query we'd use to answer this question:
``` SQL
SELECT
    Team.TeamName,
    SUM(CASE WHEN Matches.HomeTeam = Team.TeamID THEN FullTimeResults.FTHG - FullTimeResults.FTAG ELSE 0 END) AS TotalHomeGoalDifference,
    SUM(CASE WHEN Matches.AwayTeam = Team.TeamID THEN FullTimeResults.FTAG - FullTimeResults.FTHG ELSE 0 END) AS TotalAwayGoalDifference,
    SUM(CASE WHEN Matches.HomeTeam = Team.TeamID THEN FullTimeResults.FTHG - FullTimeResults.FTAG ELSE 0 END) -
    SUM(CASE WHEN Matches.AwayTeam = Team.TeamID THEN FullTimeResults.FTAG - FullTimeResults.FTHG ELSE 0 END) AS TotalDiscrepancy
FROM Team
JOIN Matches ON Team.TeamID = Matches.HomeTeam OR Team.TeamID = Matches.AwayTeam
JOIN FullTimeResults ON Matches.MatchID = FullTimeResults.MatchID
GROUP BY Team.TeamName
ORDER BY TotalDiscrepancy DESC;
```


Results of Query:

![PNG image](https://github.com/aneeshp4/epl-database/assets/69907361/bf1d66be-9231-4e83-8652-c91470d9aaeb)


Description of the findings:
This season, the premier league was a two-horse race between Manchester City and Liverpool. With that, the data shows that consistency in both home and away is crucial to be successful int he premier league. Liverpool have a discrepancy of 6 while Manchester City have a discrepancy of 4. 

A rather surprising finding is that four teams actually performed better away from home than their home field and two of these four teams finished in the top 5 in Chelsea and Leicester City. This may beg the question of the fans of these teams and how significant their home court advantage really is. On the other end of the spectrum, Tottenham had a 17 goal discrepancy which shows the potential talent of the players in the squad but may question the mental strength to play away from home. 
