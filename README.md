Hi team, quick update on the YoY B2B Bronze validation. 21 of the 24 tables match their source on schema, row counts and values.

SharePoint: all 9 tables match.

Snowflake: 12 of 15 tables match. The other 3 are SALESFORCE_B2B_ACCOUNT, SALESFORCE_B2B_OPPORTUNITY and SALESFORCE_B2B_USER. They were updated in Snowflake around 9 AM ET today, after our 3:20 AM load, so Fabric still has the earlier version:

Account and Opportunity: 10 new records each in Snowflake
User: same row count, but 10 columns differ, mostly login, last-modified and load timestamps

This looks like a timing difference rather than a pipeline defect. To confirm it, could someone please reload those 3 tables and let me know when it's done? I'll rerun the check right after.

@Divyanshu, how often will this pipeline run in production? That will tell us how far behind Snowflake these tables can be.
