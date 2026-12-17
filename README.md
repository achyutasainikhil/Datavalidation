Title: Validate YoY B2B Bronze ingestion from SharePoint and Snowflake (source to target)

Description

As a Data Quality Engineer, I want to validate the 24 YoY B2B Bronze tables against their SharePoint and Snowflake sources so that the team can deploy knowing the data was loaded completely and accurately.

Prerequisites:

Ingestion pipeline has loaded b2b_sharepoint and b2b_sales in ws_yoy_bronze_dev: [link ingestion PBI]
Read access to the COIAAS SharePoint site and lh_bronze
Snowflake roles R-BXU-SNOWFLAKE-B2B-ANALYST and R-BXU-SNOWFLAKE-LX-ANALYST
Primary keys confirmed for each table

Requirements:

Validate 9 SharePoint tables (8 source files) and 15 Snowflake tables
Compare schema, row counts, nulls, duplicates and values for each table
Check that confirmed primary keys have no nulls or duplicates
Investigate each difference and classify it as a pipeline defect, a source data issue or a timing difference
Document and share the results

Repo: DataProducts, feature branch de/sainikhil_achyuta/ws_yoy_bronze_dev_20261216. Validation notebooks only; no pipeline code changes.

Coordination needed with other teams:

Data Engineering (Divyanshu Taluja, Saumya Shukla): table reloads, load rules, workspace standards
Diwakar Kumar: primary key confirmation
Source file owners: confirm duplicates and #N/A values

Notes:

21 of 24 tables match fully as of 12/16/2026 (SharePoint 9 of 9, Snowflake 12 of 15).
SALESFORCE_B2B_ACCOUNT, SALESFORCE_B2B_OPPORTUNITY and SALESFORCE_B2B_USER differ, most likely because the source changed after the load. Recheck after a reload.
Source data issues found: 27,912 repeated rows in PartnerDemo, 5 in GoalFile SPC, and #N/A in the Match column (38 rows in Sales Staff Dates, 12 in Territory Assignment).
All Bronze columns are stored as string. Confirm this is intended.

Document links:

B2B YoY Sales Estimate.xlsx, Source to Target Mapping tab: [link]
SharePoint validation results: [link]
Snowflake validation results: [link]

Test Plan:

How are we testing? Two Fabric notebooks compare each source with its Bronze table. SharePoint files are compared row by row. Snowflake tables are compared using row counts, null counts and checksums calculated on both sides.
What are we testing? Schema, row counts, nulls, duplicates, values and primary keys for all 24 tables.
What is out of scope for testing? Silver and Gold layers, demo and prod environments, business accuracy of the source data, and FACT_TABLE and SN_HIERARCHY (not in b2b_sales).
What regression testing is required? Rerun the checks on any table that is reloaded or affected by a pipeline change.
What performance testing is required? N/A
What test automation work is required? Both notebooks are reusable. Snowflake queries are run manually; a direct connection would be a separate PBI.
Acceptance Criteria
Given that the pipeline has loaded the Bronze tables, when the schema check runs, then every source column exists in its target table and any extra column is explained.
Given that source and target are from the same point in time, when row counts are compared, then they match for all 24 tables.
Given that source and target are from the same point in time, when values are compared, then there are no unexplained differences.
Given that the primary keys are confirmed, when the key check runs, then no key is null and any duplicate key is documented.
Given that a difference is found, when it is investigated, then it is classified and raised with the right owner.
Given that validation is complete, when the results are shared, then Data Engineering has reviewed them before deployment.
