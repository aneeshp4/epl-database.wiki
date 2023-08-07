## ERD Diagram
We plan to structure the database after the following [Entity Relationship Diagram](https://github.com/aneeshp4/epl-database/blob/main/ERD_EPL_Project.mwb):

<img width="615" alt="Screenshot 2023-08-06 at 10 54 39 PM" src="https://github.com/aneeshp4/epl-database/assets/69907361/a4e08279-e6e0-4a14-aacf-968cd0493d94">



## Build Plan
1. First we will import the csv file into MySQL Workbench as a single table.
2. Then we will create each of the tables as defined by the ERD diagram above in the following order: Team, Matches, FullTimeResults, HalfTimeResults, Odds, Betting. We will create these tables in this order to ensure that proper foreign key constraints are established.
3. Next we will fill the Teams table by taking the UNION of the HomeTeam and AwayTeam columns as a subquery, and using the resulting column to populate the Teams table. The TeamID's should be automatically created by AUTO_INCREMENT.
4. To fill the Matches table, we will need to use the 'STR_TO_DATE' function to convert the Date and Time fields from text to their proper types, a JOIN with the Team table to get the right TeamID's, and the rest of the information should easily be selected from the csv's table. The MatchID's should be automatically created by AUTO_INCREMENT.
5. Creating both the FullTimeResults and HalfTimeResults tables should be fairly straightforward after creating the Matches table. The columns are named the same between the Matches table and each of the Results tables, so inserting is just a matter of selecting the right columns from the Matches table for the corresponding table. Both tables will keep track of their own ResultID's via AUTO_INCREMENT.
6. To create the Odds table, first we will need to perform a join between the Matches table and Teams table (via TeamID) to get the team names with each column. Then we will need a multi-column join between the Matches and Teams joined table and the csv table using the Date, Time, HomeTeam (the name), AwayTeam (the name) to ensure we are joining the two tables properly. This allows us to have the MatchID for each row, which we can then use to insert the correct columns into the Odds table. As stated previously, the OddsID's should be automatically created by AUTO_INCREMENT.
7. Finally, to create the Betting table, we need to perform all the joins performed when creating the Odds table, along with joining that table with both results tables (via MatchID's) to get the FullTimeResultID and the HalfTimeResultID. With both Result IDs, we can easily take the necessary columns from this large joining of many tables and insert into the Betting table accordingly. Once again, the BettingID's should be automatically created by AUTO_INCREMENT. 