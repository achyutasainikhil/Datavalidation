WITH g AS (
  SELECT IRIS_ID, IngestedTime, COUNT(*) AS n,
         SUM(CASE WHEN EndDate >= '9999-01-01' THEN 1 ELSE 0 END) AS open_rows
  FROM mpi_bronze.iris_customer
  GROUP BY IRIS_ID, IngestedTime
)
SELECT n, open_rows, COUNT(*) AS groups
FROM g
WHERE n > 2 OR open_rows = 0
GROUP BY n, open_rows
ORDER BY n, open_rows;
