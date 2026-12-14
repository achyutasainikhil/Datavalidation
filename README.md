WITH g AS (
  SELECT IRIS_ID, IngestedTime, COUNT(*) AS n,
         SUM(CASE WHEN EndDate >= '9999-01-01' THEN 1 ELSE 0 END) AS open_rows
  FROM mpi_bronze.iris_customer
  GROUP BY IRIS_ID, IngestedTime
)
SELECT g.IRIS_ID, g.IngestedTime, g.n AS total_rows, g.open_rows,
       MAX(c.FIRST_NAME) AS first_name,
       MAX(c.LAST_NAME)  AS last_name
FROM g
JOIN mpi_bronze.iris_customer c
  ON c.IRIS_ID = g.IRIS_ID AND c.IngestedTime = g.IngestedTime
WHERE g.n > 2 OR g.open_rows = 0
GROUP BY g.IRIS_ID, g.IngestedTime, g.n, g.open_rows
ORDER BY g.n DESC, g.IRIS_ID;


WITH g AS (
  SELECT IRIS_ID, IngestedTime, COUNT(*) AS n,
         SUM(CASE WHEN EndDate >= '9999-01-01' THEN 1 ELSE 0 END) AS open_rows
  FROM mpi_bronze.iris_customer
  GROUP BY IRIS_ID, IngestedTime
)
SELECT c.IRIS_ID, g.n AS total_rows, g.open_rows,
       c.StartDate, c.EndDate, c.Event_type,
       c.FIRST_NAME, c.LAST_NAME,
       c.LINE1, c.LINE2, c.CITY, c.STATE, c.ZIP_CODE
FROM mpi_bronze.iris_customer c
JOIN g ON g.IRIS_ID = c.IRIS_ID AND g.IngestedTime = c.IngestedTime
WHERE g.n > 2 OR g.open_rows = 0
ORDER BY g.n DESC, c.IRIS_ID, c.StartDate;
