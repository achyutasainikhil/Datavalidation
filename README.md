SELECT CAST(File_Date AS DATE) AS file_date, COUNT(*) AS rows_,
       SUM(CASE WHEN EndDate IS NULL THEN 1 ELSE 0 END) AS null_enddate,
       SUM(CASE WHEN COALESCE(CAST(ADDRESS_VALIDATION_DATE AS VARCHAR(30)), '') <> '' THEN 1 ELSE 0 END) AS with_validation_date
FROM mpi_bronze.rtmi_individual
WHERE CAST(File_Date AS DATE) >= '2026-11-01'
GROUP BY CAST(File_Date AS DATE);

SELECT COUNT(*) AS rows_,
       SUM(CASE WHEN StartDate IS NULL THEN 1 ELSE 0 END) AS null_startdate,
       SUM(CASE WHEN EndDate IS NULL THEN 1 ELSE 0 END) AS null_enddate,
       SUM(CASE WHEN Event_id IS NULL THEN 1 ELSE 0 END) AS null_event_id,
       SUM(CASE WHEN Event_type IS NULL THEN 1 ELSE 0 END) AS null_event_type
FROM mpi_bronze.iris_customer;
