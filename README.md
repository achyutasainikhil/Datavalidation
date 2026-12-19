Hi [Manager name],

I wanted to give you a quick update on a new piece of work I picked up at TrustAge this week.

Context
YoY B2B is a TrustAge data migration project. Business data from 8 SharePoint Excel files and 15 Snowflake tables is being loaded into the Bronze layer of Microsoft Fabric, ahead of a production release planned for next week. I was asked to do the source-to-target validation: confirm that the data in Fabric matches its sources exactly before it goes to production.

What I did
- Built two reusable Fabric notebooks, one for SharePoint and one for Snowflake, that compare each source with its Fabric table on schema, row counts, nulls, duplicates and every value
- Validated all 24 tables, covering about 7.5 million rows, and produced reports listing any failures down to the column level

Results
- 21 of 24 tables match their source exactly
- The other 3 are Salesforce tables that were updated in Snowflake after the data was loaded into Fabric, so the differences look like timing rather than a pipeline defect. I'll confirm this after the next approved load, which is on hold while the business completes UAT
- I also found and raised a few source data issues, such as duplicate rows in two files

The full details and reports are in PBI 3617936: [PBI link]

Happy to walk you through it if that's useful.

Thanks,
Sai
