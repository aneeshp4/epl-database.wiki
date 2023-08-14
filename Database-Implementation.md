# Database Implementation

## Database Structure/Schema:
The SQL queries required to build the following schema can be found [here](https://github.com/aneeshp4/epl-database/blob/main/EPL_Project.sql).

<img width="600" alt="Screenshot 2023-08-14 at 1 04 04 AM" src="https://github.com/aneeshp4/epl-database/assets/69907361/2dde8e68-bd1b-482b-a150-1fd803359b12">


## Importing the Data
We used the table data wizard to import our [dataset (in its CSV form)](https://github.com/aneeshp4/epl-database/blob/main/2019-20.csv) into our database. This CSV has not been modified or decomposed at all since we downloaded it, so all of our manipulation with the data takes place in SQL queries. The wizard created a table for this data, that we called "RawData," which is not considered a part of our final database.

To take the raw data and insert it into the database, we follow the exact steps laid out in our [Database Build Plan page](https://github.com/aneeshp4/epl-database/wiki/ERD-Diagram-and-Database-Build-Plan#build-plan), which should function as the details of this implementation. The implementation in SQL of that plan can be found [here](https://github.com/aneeshp4/epl-database/blob/main/EPL_Database_Implementation.sql).

## Recreating our database
1. First run [EPL_project.sql](https://github.com/aneeshp4/epl-database/blob/main/EPL_Project.sql) to create the database and tables.
2. Then import the [dataset](https://github.com/aneeshp4/epl-database/blob/main/2019-20.csv) using the table data wizard. Be sure to name the resulting table "RawData".
3. Run [EPL_Database_Implementation.sql](https://github.com/aneeshp4/epl-database/blob/main/EPL_Database_Implementation.sql) to take the data from RawData and insert it into the database.