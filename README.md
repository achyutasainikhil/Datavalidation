-- Examples of what a stricter rule would catch
SELECT 'RTMI T without death date' AS observation, COUNT(*) AS rows_
FROM mpi_bronze.rtmi_individual
WHERE EndDate >= '9999-01-01' AND DECEASED_INDICATOR = 'T'
  AND COALESCE(CAST(DATE_OF_DEATH AS VARCHAR(30)), '') = ''
UNION ALL
SELECT 'Iris unusual SSN start', COUNT(*) FROM mpi_bronze.iris_customer
WHERE LEFT(SSN_TOKEN, 1) IN ('1', '2', '5', '6')
UNION ALL
SELECT 'Iris blank ZIP', COUNT(*) FROM mpi_bronze.iris_customer
WHERE COALESCE(TRIM(ZIP_CODE), '') = '';

---RTMI deceased (T) with no death date, open rows only---  
SELECT TOP 100
       RTMI_MEMBER_NUMBER,
       DECEASED_INDICATOR,
       DATE_OF_DEATH,
       DATE_OF_BIRTH,
       StartDate,
       EndDate,
       File_Date
FROM mpi_bronze.rtmi_individual
WHERE EndDate >= '9999-01-01'
  AND DECEASED_INDICATOR = 'T'
  AND COALESCE(CAST(DATE_OF_DEATH AS VARCHAR(30)), '') = ''
ORDER BY RTMI_MEMBER_NUMBER;

--- spread over delivery dates---
SELECT CAST(File_Date AS DATE) AS file_date, COUNT(*) AS rows_
FROM mpi_bronze.rtmi_individual
WHERE EndDate >= '9999-01-01'
  AND DECEASED_INDICATOR = 'T'
  AND COALESCE(CAST(DATE_OF_DEATH AS VARCHAR(30)), '') = ''
GROUP BY CAST(File_Date AS DATE)
ORDER BY file_date;

---Iris rows with a blank ZIP---
SELECT TOP 100
       IRIS_ID,
       CITY,
       STATE,
       ZIP_CODE,
       StartDate,
       IngestedTime
FROM mpi_bronze.iris_customer
WHERE COALESCE(TRIM(ZIP_CODE), '') = ''
ORDER BY IRIS_ID;

---is the ZIP NULL, or an empty string---
SELECT CASE WHEN ZIP_CODE IS NULL THEN 'NULL'
            ELSE 'empty or spaces' END AS zip_kind,
       COUNT(*) AS rows_
FROM mpi_bronze.iris_customer
WHERE COALESCE(TRIM(ZIP_CODE), '') = ''
GROUP BY CASE WHEN ZIP_CODE IS NULL THEN 'NULL' ELSE 'empty or spaces' END;
