validation update: 21 of 24 tables match their source fully on schema, row counts and values.

SharePoint: 9 of 9 match. The pipeline loaded everything correctly. A few things are in the source files themselves:

Repeated rows: 27,912 in PartnerDemo and 5 in the GoalFile SPC sheet
#N/A in the Match column: 38 rows in Sales Staff Dates and 12 in Territory Assignment

Could someone check with the file owners whether these are expected?

Snowflake: 12 of 15 match. The other 3 look like timing, since they changed after this morning's load:

Account and Opportunity: 10 new records each in Snowflake
User: same row count, but 10 columns differ, mostly login, last-modified and ETL stamps, plus manager and signature

Could you reload those 3 and let me know, so I can rerun the check straight away?
