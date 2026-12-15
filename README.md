Meeting Summary: YOI B2B Data Ingestion and Validation

Participants:

Divyanshu Taluja
Sai Nikhil Achyuta

Main Objective: Understand the YOI B2B data ingestion process and plan source-to-target validation for SharePoint and Snowflake data before deployment.

1. Meeting Summary
A. Data Sources

The YOI project has two data sources:

SharePoint: Excel files containing business data.
Snowflake: Data ingested into the Lakehouse.

The immediate priority is SharePoint validation, followed by Snowflake validation.

B. SharePoint Data Ingestion

Divyanshu explained the following:

The team received 9 Excel files through SharePoint.
Each Excel file may contain multiple worksheets.
The team identified specific worksheets that need to be ingested.
Data from those selected worksheets is loaded into tables in the Microsoft Fabric Lakehouse.
A Fabric data pipeline was developed to automate ingestion.

Ingestion flow:

SharePoint Excel Files → Selected Worksheets → Fabric Pipeline → Bronze Lakehouse Tables

C. Pipeline Architecture

The ingestion pipeline uses:

Component	Purpose
Managed Identity	Authenticates the pipeline without relying on individual user identities
Fabric Notebook	Retrieves metadata required for ingestion
ForEach Activity	Iterates through ingestion configurations
Switch Activity	Handles different file ingestion scenarios
Lakehouse	Stores ingested data as tables

Important: The pipeline originally used individual identities but has now moved to a managed identity.

D. Target Lakehouse Details

Divyanshu mentioned the following configuration:

Property	Value
Environment	Development
Workspace	WSYY Bronze Dev (as transcribed, verify exact name)
Data Platform	Microsoft Fabric
Lakehouse	Existing Bronze Lakehouse
SharePoint Schema	B2B SharePoint
Snowflake Schema	B2B Sales
SharePoint Files	9 Excel files

Divyanshu confirmed that the table names and Lakehouse name remain unchanged from the earlier implementation, although the workspace and schema configuration were updated.

2. What Divyanshu Is Asking You To Do

The primary ask is to perform source-to-target data validation for the SharePoint ingestion.

Ask 1: Validate SharePoint Excel Data Against Lakehouse Tables

Owner: Sai Nikhil (You)

Target: Tomorrow, if possible, relative to the meeting date.

For each of the 9 Excel files:

Access the SharePoint source file.
Identify the worksheet configured for ingestion.
Locate its corresponding Bronze Lakehouse table.
Compare source and target data.
Identify mismatches or missing records.
Report the validation results.
Ask 2: Perform Source-to-Target Validation

The expected validation should cover:

Validation	What to Check
Row Count	Source worksheet records vs. target table records
Column Count	Source columns vs. target columns
Schema Validation	Column names and data types
Null Validation	Unexpected missing values
Data Accuracy	Source values vs. target values
Duplicate Validation	Unexpected duplicate records
Completeness	Missing or additional records
Transformation Validation	Whether configured ingestion rules were applied correctly

Note: These are recommended validation checks. Divyanshu did not explicitly specify every validation type during the meeting.

Ask 3: Review the Existing Fabric Pipeline

You should understand:

How the metadata notebook works.
How SharePoint files are mapped to Lakehouse tables.
How the ForEach activity processes files.
How Switch activities handle ingestion.
Whether the correct worksheets are loaded.

You do not necessarily need to modify the pipeline. Your immediate responsibility appears to be validating its output.

Ask 4: Snowflake Validation

Expected timing: Day after tomorrow, relative to the meeting date.

Once SharePoint validation is completed:

Connect with Divyanshu.
Understand Snowflake source tables.
Identify corresponding Lakehouse target tables.
Discuss the Snowflake source-to-target validation approach.
Begin Snowflake validation based on the agreed scope.
Ask 5: Security Discussion

Divyanshu mentioned an additional meeting focused primarily on security.

You requested to join that discussion.

Follow-up:

Nick may forward the meeting invitation.
Divyanshu will share relevant findings from the security discussion.
3. Action Items and Owners
#	Action Item	Owner	Timeline
1	Review the SharePoint ingestion pipeline	Sai Nikhil	Immediate
2	Identify all 9 source Excel files and selected worksheets	Sai Nikhil	Before validation
3	Identify corresponding Bronze Lakehouse tables	Sai Nikhil	Before validation
4	Perform SharePoint source-to-target validation	Sai Nikhil	Tomorrow, if feasible
5	Document mismatches and validation results	Sai Nikhil	After validation
6	Discuss Snowflake validation approach	Sai Nikhil + Divyanshu	Day after tomorrow
7	Share relevant workspace and schema details	Divyanshu	Mentioned as shared during meeting
8	Forward security meeting invitation	Nick	Not specified
9	Share relevant security findings	Divyanshu	After security discussion

Overall project timeline: The team is targeting deployment the following week, so early completion of validation is preferred.

4. Recommended Validation Approach

Since you are responsible for validation, I recommend preparing a simple tracker.

SharePoint Validation Tracker
File	Worksheet	Target Table	Row Count	Schema	Data Match	Status
Excel 1	To identify	To identify	Pending	Pending	Pending	Not Started
Excel 2	To identify	To identify	Pending	Pending	Pending	Not Started
Excel 3–9	To identify	To identify	Pending	Pending	Pending	Not Started

For each file, capture:

Source row count
Target row count
Source and target column names
Mismatched records
Missing records
Validation status (Pass/Fail)
Comments and defects

Important technical consideration: Excel formatting, blank rows, formulas, dates, and inferred data types can affect comparisons. Confirm the pipeline's ingestion rules before treating differences as defects.

5. Questions You Should Clarify With Divyanshu

Before starting validation, confirm these five items:

Source-to-target mapping: Can you share the mapping of all 9 Excel files, selected worksheets, and target Lakehouse tables?

Validation scope: Are we expected to perform only row-count and schema validation, or full record-level data comparison?

Transformations: Is the pipeline performing any data transformations, or is it loading the Excel data as-is?

Access: Do I have access to all SharePoint files and the Fabric Bronze Lakehouse?

Deliverable: Should the validation results be documented in an Excel tracker, or is a summary of findings sufficient?

6. Your Immediate Priorities
Priority 1: SharePoint Validation
Review all 9 Excel-to-Lakehouse mappings.
Validate the ingested tables.
Capture discrepancies.
Share the validation results with Divyanshu.
Priority 2: Snowflake Validation
Schedule the follow-up discussion.
Understand the Snowflake ingestion process.
Confirm the validation requirements.
Priority 3: Security
Attend the security discussion if invited.
Understand whether managed identity or access permissions introduce any validation dependencies.
7. Key Takeaway

Divyanshu's main expectation is that you validate the 9 SharePoint Excel file ingestions against their corresponding Microsoft Fabric Bronze Lakehouse tables, preferably by tomorrow, so the team can proceed with Snowflake validation and stay on track for deployment next week.

Your immediate task is data validation, not pipeline development.

The next practical step is to obtain the complete source-to-target mapping and begin validating the SharePoint tables.
