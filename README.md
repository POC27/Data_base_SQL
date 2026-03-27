Libraries: `import pandas as pd`, `import sqlite3`.

### Exercise 01. Subquery

1. Create a connection to the database using the `sqlite3` library.
2. Get the schema of the `checker` table.
3. Get only the first ten rows of the table to see what the table looks like.
4. Count how many rows satisfy the following conditions using one query with any number of subqueries.
   - Count the rows from the `pageviews` table, but only those from the `checker` table with:
     - `status = 'ready'`, we do not want to analyze logs that are
    status checking;
     - `numTrials = 1`, we only want to analyze the first commits because they tell us when a student started working on a lab;
     - "labnames" should be from the list: `laba04`, `laba04s`, `laba05`, `laba06`, `laba06s`, and `project1`. Only these were active during the experiment.
   - Store the checkers in the dataframe with the column "cnt".
5. Close the connection.

### Exercise 02. Join

1. Create a connection to the database using the `sqlite3` library.
2. Create a new table called `datamart` in the database by joining the tables `pageviews` and `checker` using only one query.
   - The table should have the following columns: "uid", "labname", "first_commit_ts", and "first_view_ts".
   - "first_commit_ts" is a new name for the "timestamp" column in the checker table. It shows the first commit from a particular lab and user.
   - "first_view_ts" shows the first time a user visited the pageviews table. It is the timestamp of when a user visited the newsfeed.
   - `status = 'ready'` should still be a filter.
   - `numTrials = 1` should still be a filter.
   - "labnames" should be from the list: `laba04`, `laba04s`, `laba05`, `laba06`, `laba06s`, and `project1`.
   - The table should contain only users (uids with user_*), not admins.
   - "first_commit_ts" and "first_view_ts" should be parsed as `datetime64[ns]`.
3. Using Pandas methods, create two dataframes: `test` and `control`.
   - `test` should contain users with values in "first_view_ts".
   - `control` should contain users with missing values in "first_view_ts".
   - Replace the missing values in the control table with the average "first_view_ts" value of the test users. We will use this value for future analyses.
   - Save both tables in the database. You will use them in the next exercises.
4. Close the connection.

### Exercise 03. Aggregations

1. Create a connection to the database using the `sqlite3` library.
2. Get the schema of the `test` table.
3. Get only the first ten rows of the `test` table to see what it looks like.
4. Find the minimum value of the delta between the first commit and the deadline of the corresponding lab for all users using only one query.
   - Do this by joining the table with the `deadlines` table.
   - The difference should be displayed in hours.
   - Do not take lab `project1` into account; it has longer deadlines and will be an outlier.
   - The value should be stored in the dataframe `df_min` with the corresponding uid.
5. Do the same thing for the maximum, but use only one query. The dataframe name is `df_max`.
6. Do the same thing, but for the average. Use only one query. This time, your dataframe should not include the uid column. The dataframe name is `df_avg`.
7. We want to test the hypothesis that users who visited the newsfeed just a few times have a lower delta between the first commit and the deadline. To do this, calculate the correlation coefficient between the number of pageviews and the difference.
   - Using only one query, create a table with the following columns: "uid", "avg_diff", and "pageviews".
   - "uid" is the uids that exist in the `test`.
   - "avg_diff" is the average delta between the first commit and the lab deadline per user.
   - "pageviews" is the number of Newsfeed visits per user.
   - Do not take the lab `project1` into account.
   - Store it in the dataframe `views_diff`.
   - Use the Pandas `corr()` method to calculate the correlation coefficient between the number of pageviews and the difference.
8. Close the connection.

### Exercise 04. A/B testing
1. Use the `sqlite3` library to create a connection to the database.
2. Using one query per group, create two dataframes, `test_results` and `control_results`, with the columns "time" and "avg_diff" and two rows.
   - The "time" column should contain the values "after" and "before".
   - The "avg_diff" should contain the average delta for all users for the time period before and after their first visit to the page.
   - Only take into account users with observations before and after.
3. We are still not using the lab `project1`.
4. Close the connection.
5. Have the answer ready: "Did the hypothesis turn out to be true, and does the page affect students' behavior?"
