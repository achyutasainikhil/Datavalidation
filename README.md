Hi team,

The QE source-to-target validation for the YoY B2B Bronze layer in Fabric is complete.

Scope
- SharePoint: all 9 tables in b2b_sharepoint
- Snowflake: all 17 tables in b2b_sales, including the newly added FACT_TABLE and SN_HIERARCHY
- Checks: schema, row counts, nulls, duplicates and full value comparison between each source and its Fabric table

Result
All 26 tables passed the source-to-target validation.

Please check the attached Excel reports for the detailed QE validation results:
- SharePoint validation report
- Snowflake validation report

As per the timeline, UAT testing can start now.

Please let me know if you have any questions.

Thanks,
Sai
