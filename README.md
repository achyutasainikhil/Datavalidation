Hi team,

Here's an update on the YoY B2B source-to-target validation. I'm checking that the data loaded into the Fabric Bronze layer matches its sources before the PROD push.

Please check PBI 3617936 to see the full validation results. It has the requirements, acceptance criteria and links to the SharePoint and Snowflake reports: [PBI link]

Scope
- 24 tables: 9 from SharePoint files and 15 from Snowflake
- Checks: schema, row counts, nulls, duplicates, full value comparison and primary keys

Approach
I built two reusable Fabric notebooks, one for SharePoint and one for Snowflake. The Snowflake one compares checksums calculated on both sides, so no data rows leave Snowflake and the results contain only counts. Both produce an Excel report with a summary, column-level detail and a list of failures.

Results (as of 12/18)
- 21 of 24 tables match fully on schema, row counts and values
- SharePoint: all 9 match, including the two tables updated today (Sales Staff Dates and Terr. Assign & Comp Dates)
- Snowflake: 12 of 15 match. Account, Opportunity and User were updated in Snowflake after the load, so this looks like timing rather than a pipeline defect. Account and Opportunity each have exactly 10 newer records in Snowflake, and User differs only in login, last-modified and load timestamp columns, plus manager and signature

Thanks,
Sai Nikhil Achyuta
